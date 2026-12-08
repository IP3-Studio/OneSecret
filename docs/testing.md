# Testing

## Crypto self-test

`src/crypto.cpp` carries a self-test that runs at backend start and from
`tests/crypto_selftest.cpp` on the host. It checks the RFC 5869 HKDF vector, the RFC 4231
HMAC vector, AES-GCM round trip and tamper detection, X25519 agreement, base64url at
every length, link encode and decode with CRC detection, and Argon2id determinism. The
backend refuses to run if any check fails.

## Two-party protocol test

`tests/two-party.mjs` launches two isolated instances of the module builder's standalone
host and drives both through the QML inspector from logos-qt-mcp. Each instance gets its
own user directory and HOME, so the delivery module's persistence and the module's own
state are separate. The release Basecamp binary has no inspector; the same `.lgx` runs
in both.

```bash
nix build .#ui-dev -o result-ui-dev
ONESECRET_RUN=$PWD/result-ui-dev/bin/run-logos-standalone-ui \
ONESECRET_QML=$PWD/src/qml \
ONESECRET_WORK=$PWD/.two-party/run1 \
node tests/two-party.mjs
```

Steps, all against the live `logos.dev` fleet:

| Step | Checks |
|---|---|
| 0 | Presets and custom expiry values reach the backend; an out-of-range value disables Create |
| 1 | Create on A, open on B, A shows Opened with B's device fingerprint |
| 2 | Opening the same link again on B is refused |
| 3 | A link with one character changed is rejected before any network traffic |
| 4 | Passphrase: wrong rejected, right opens |
| 5 | Burn on A, B is told it was burned |
| 6 | A offline when B claims, A restarts 47 s later, A recovers the claim from the store, releases, B opens |
| 7 | A offline for the claim, then B offline for the release, both halves recovered after each side's own restart |
| 8 | A secret for two readers: B and C (a third instance) both read it, A lists two receipts with distinct fingerprints |
| 9 | A single-reader secret: B reads it, C is told it is gone |
| 10 | Anonymous profile: B opens two secrets, A sees the same profile on both, bound and acknowledged, with different device fingerprints |
| 11 | B opens as `alice.test` with A's verification off: A shows the name as said, not verified |
| 12 | B opens as `nobody.test` with A's verification on DNS and no record: served at once, not verified |
| 13 | B opens as `alice.test` with a TXT record listing B's key on the local DNS responder: bound, then DNS-verified after the receipt |
| 14 | B opens as the Logos name `onesecret-test` with A's verification on Logos names and no names module on the dev host: served, not verified |
| 15 | Neither A nor B shows a send error after all of the above. Repeated claims, receipts and releases are byte-identical, and relays drop them as already seen; that counts as sent |

Results on 23 October 2026: all fifteen steps pass on macOS (Apple Silicon) and, through the
`linux-two-party` workflow, on Linux x86_64 and Linux ARM64 runners. The online open takes
about two seconds end to end. After a restart, the stored messages arrive in a burst within
a second of the node connecting.

The Linux workflow runs on every push to `main` and on request. It builds the dev host with
Nix on the runner, runs the test against the live fleet, and uploads the screenshots and
logs as artefacts.

Screenshots and both instance logs land in the work directory.

### Adopting a node another app created

`node tests/two-party.mjs --adopt` (same environment variables) runs four steps in which
the instance's delivery node is created before OneSecret's own `createNode`, through the
test hook `ONESECRET_TEST_FOREIGN_NODE` (`<preset>`, `<preset>,started`,
`<preset>,stopped`, or a whole `createNode` config beginning with `{`). OneSecret's
`createNode` is then refused with "already initialized" and it has to adopt the node.
OneSecret's own setup lines go to the file named by `ONESECRET_TEST_LOG`
(`<work>/A.onesecret.log`); the step checks count `DeliveryModuleImpl::start called` in
the host log of the current launch.

| Step | Checks |
|---|---|
| A1 | A node on a private kernel-only network (cluster 42) that was never started: the status line says the node another app set up is on a network OneSecret does not recognise and that it expects logos.dev, and OneSecret does not start the node. A `logos.test` node is not used here: creating one starts RLN membership provisioning against the testnet |
| A2 | A node on `logos.dev` whose start is still in flight: OneSecret waits for it without a second start (one start call in all), shows "node set up by another app", and a secret goes from A to B |
| A3 | A node on `logos.dev` that was created and never started: OneSecret waits about 3 minutes, never starts it, and then says the node is not running yet and another app may still be starting it |
| A4 | A node on `logos.dev` that was stopped: OneSecret saw the stop, so it starts the node itself (one start call), and a secret goes from A to B |

The hooks are read from the environment only; Basecamp never sets them.

### Opening your own link

`node tests/two-party.mjs --self` (same environment variables) runs one instance that
opens a link it created itself. A node never gets back a message it sent on the plain
path, and gets back one sent over mix only when the mix send succeeds. So when the same
Basecamp holds both sides of a secret, OneSecret hands each claim, key and read receipt
to the other side directly, and logs "claim (or release, ack) for this same Basecamp;
handing it over directly" to `<work>/A.onesecret.log`.

| Step | Checks |
|---|---|
| S1 | Mix only off (`anonymityLevel=Preferred` in the host log): create a one-read secret, open it on the same instance with no restart, the Sent list says Opened, the log has a handoff line for the claim, the key and the receipt, and 30 s later the list still says Opened and the reader shows no receipt error |
| S2 | The same after switching Mix only on and restarting the instance, which must create the node with `anonymityLevel=Required` |

`ONESECRET_SELF_OPEN_WAIT` (default 180000) sets how long to wait for the secret to open
and `ONESECRET_SELF_WAIT` (default 120000) how long to wait for the Sent list, both in
milliseconds.

## Not covered automatically

- Expiry (the minimum lifetime is one hour).
- A 64 KB body.
- The Basecamp Chat app owning the delivery node (the `--adopt` steps stand in for it).

## Lessons from the first runs

- Stopping the standalone host's parent process leaves its backend child alive for a
  moment, long enough to answer a claim. The driver kills the process group and waits
  for every child to exit.
- A child declared inside a design-system `LogosFrame` lands in its content layout. A
  click-swallowing MouseArea there covered the dialog's buttons.
- A claim beacon sent before the node has peers fails with a transient error. Beacons
  now wait for the connected state.
- With delivery_module 0.4, `start()` returns once dispatched and the node reports
  completion later, so OneSecret polls the node's `IsRunning` item before it counts the
  node as ready. A failed setup is retried every minute, and every minute any secret or
  request whose subscribe gave up is subscribed again.
- A second `start()` while another start is in flight fails, and delivery_module then
  stops the node under the app that started it. So OneSecret starts a node that is not
  running only when it saw a failed start or a stop (`nodeStarted` false, `nodeStopped`)
  and no start of its own is in flight; otherwise it waits up to 3 minutes and tries
  again a minute later. A node that is stopped while OneSecret uses it is started again
  within a minute, and every topic is subscribed again.
- Over mix, `messageSent` arrives when the message propagates, with no store check. The
  sender's list therefore says "release sent", never "stored".
- Test instances run with `ONESECRET_NO_KEYCHAIN=1`, so the at-rest key stays in a file and
  no Keychain dialog can appear in a headless run. The Keychain path is checked separately
  with `ONESECRET_ALLOW_KEYCHAIN=1 node tests/two-party.mjs --smoke`, which keeps the real
  home directory (macOS finds the login keychain through it) and reports `keyStore`.
- A machine that has opened and dropped many test nodes in a day can find the fleet's entry
  nodes refusing new connections for a while, with every dial failing at the connection
  step while existing connections stay up. Run the suite elsewhere (the Linux workflow)
  and come back later.
- QSettings on macOS goes through the system preferences service and ignores a per-instance
  home directory, so two instances shared one name and one preset, and test runs wrote into
  the real user's preferences. The module keeps its settings in its own data directory now.

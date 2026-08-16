# sdcore-amf — IMS-enabled

A fork of [omec-project/amf](https://github.com/omec-project/amf) at commit **`88ba081`**, hardened so
that a single bad message cannot take the AMF down while IMS traffic is running.

Branch `setu-ims-rel1` is the SETU IMS Release 1 line. The first commit on it is the unmodified
upstream tree, so `git diff <baseline>..HEAD` shows exactly what we changed and nothing else.

## Why

This branch contains **no IMS protocol logic at all**. The AMF needs none: IMS interworking lives in
the SMF and PCF. What the AMF needed was resilience.

Running IMS pushes the AMF through paths a data-only deployment rarely reaches — dedicated bearer
modifications, released UEs whose timers are still armed, per-UE goroutines being torn down while
messages are still in flight. In stock code a panic on any of those paths takes down the whole AMF,
and with it every subscriber on the network, not just the one whose message was malformed.

A signalling element should never die on input someone else controls.

## What changed

2 files modified — 2 hunks, +26 / −22.

| File | Change |
|---|---|
| `context/transaction.go` | the per-UE event loop body lifted into a closure, so a panic can be recovered **per iteration** and the goroutine survives; plus a recover on `SubmitMessage` for the send-on-closed-channel race |
| `context/timer.go` | a recover in the ticker goroutine, so a timer callback firing against a released UE cannot crash the process |

`go.mod` and `go.sum` are **byte-identical to upstream**, with zero `replace` directives.

## The changes in detail

**Per-iteration recovery.** Stock `EventChannel.Start` runs its `select` directly in the `for` loop, so
any panic in a NAS, NGAP, SBI or config handler unwinds the entire goroutine — and because that
goroutine *is* the UE's serialisation point, the UE becomes permanently unresponsive. Lifting the loop
body into a closure means a `recover()` returns control to the top of the loop with the goroutine
intact. The refactor and the guard are separate commits, in that order, because the refactor is a pure
restructuring with no behaviour change and is worth reviewing on its own.

**The shutdown race.** `SubmitMessage` sends on a channel that a concurrent teardown may already have
closed. That is a panic in the *sender's* goroutine, which is typically an HTTP handler, so it takes
out an unrelated request path. A recover contains it.

**Released-UE timers.** A ticker armed for a UE that has since been released will fire against freed
state. The callback is now guarded so it fails quietly rather than taking the process with it.

## A note on scope

Recovering from panics is not a substitute for fixing what panics. These guards keep a lab network
usable while the underlying cause is diagnosed, and every recovery is a signal that something upstream
deserves a proper fix. They are deliberately narrow — three specific goroutine boundaries, not a
blanket handler.

## Building

```bash
make docker-build
```

Standard upstream tooling against the pinned `go.mod`.

## Licence

Apache-2.0, as upstream. See `LICENSE` and `NOTICE`.

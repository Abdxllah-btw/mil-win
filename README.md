# Reverse Engineering the WG Crash Game (mil.win)

Technical report: protocol, seed derivation, crash formula, settlement-race analysis.

- **Target:** `mil.win`, game `5001` ("Crash"), WG engine `v7.3.4`
- **Date:** 2026-12
- **Scope:** client-side only. No server access, no MITM, no account privileges.
- **Status:** complete characterisation. Not beatable on the client.

> Build hashes rotate on every deployment. Module names (`chunks:///_virtual/WG2.ts`) are stable; JS filenames are not. File-based recon steps must be redone per build.

## TL;DR

The crash multiplier is `f(SHA-256(seed))` and the formula was recovered exactly. The seed is delivered in the same protocol burst as the crash notification, so the crash is knowable only after it is already payable. With measured client RTT of 78 ms the cash-out cannot beat settlement. Seed prediction is also infeasible: 69 samples, zero duplicates, lag-1 correlation −0.050, LCG fit 2/69.

## 1. Target and stack

Cocos Creator 3.8.3, WebGL canvas, no DOM text. Game runs in a cross-origin iframe at `d1bg3h75551782.cloudfront.net/clientv3/index.html`. Engine reachable via `System.import('chunks:///_virtual/WG2.ts')`, exposing `WG.network`, `WG.gameControl.model`, `WG.user.blockchainInfo`.

Alternate hosts, ping-selected at boot: `x03k89o0jg.wgbos.com`, `d9qj2d9ngy.vuprppwldvo.com`, `140.150.33.90`. Switching is capped by `MAX_SWITCH_COUNT = 2`; appending `sw_count=2` freezes it.

**All instrumentation must run in the iframe console context.** The top window reaches a different `System` and fails.

## 2. Methodology

1. `WebSocket.prototype.send` patch — captures all outbound frames regardless of wrapper.
2. `MessageEvent.prototype.data` getter hook — captures inbound at the earliest point, before the game handler.
3. Protobuf `Type.decode` wrapping — observes plaintext and triggers on specific messages.

Overlays need teardown (clear interval, restore descriptor, remove node). Repeated installation without teardown builds getter chains and kills the tab.

## 3. Frame format
[1 byte total length][1 byte type][payload]

`type` is `0x00` throughout. Payload is base64. **The payload is plaintext protobuf, not encrypted.** It was initially misclassified as ciphertext: base64-decoded protobuf carrying a 32-byte hash is ~50% entropy and looks random. Single-byte XOR brute force over 255 keys produced no consistent key, which was misread as evidence of a block cipher. The correct conclusion came from wrapping `Type.decode` and reading its argument.

## 4. Envelope

`send(headerObject, bodyObject)`, not `(cmd, data)`:

```js
{cmd: 12019, route: "com_protocol.RocketCrashGetWinReq"}, {betAreaId: 1}
A bare integer as the first argument produces a packet the server silently drops. This cost several rounds before it was identified.

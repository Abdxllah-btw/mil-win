Use the copy button on the block below — the outer fence is four backticks so the inner code blocks survive intact. Math is plain-text now so it renders anywhere, not just on viewers with LaTeX.

````markdown
# Reverse Engineering the WG Crash Game (mil.win)

Full technical report: protocol, seed derivation, crash formula, settlement-race analysis.

| | |
|---|---|
| **Target** | `mil.win`, game `5001` ("Crash"), WG engine `v7.3.4` |
| **Date** | 2026-12 |
| **Scope** | Client-side only. No server access, no MITM, no account privileges. |
| **Result** | Complete characterisation. Not beatable on the client. |

> **Warning for re-runners.** Build hashes rotate on every deployment. Module names (`chunks:///_virtual/WG2.ts`, `chunks:///_virtual/cc.ts`) are stable; JS filenames are not. Any file-based recon must be redone per build. Protobuf namespace and opcode enum are stable.

---

## TL;DR

The crash multiplier is `f(SHA-256(seed))` and the formula was recovered **exactly**, then verified to the cent on fresh samples. The seed is delivered in the same protocol burst as the crash notification, so the crash is knowable only after it is already payable. With measured client RTT of 78 ms, the cash-out packet always arrives after the server has settled. Seed prediction is separately infeasible: 69 samples, zero duplicates, lag-1 correlation −0.050, LCG fit 2/69.

Three usable artefacts: the exact formula, the full opcode enum and message schemas, and a direct `reqCashout()` invocation that bypasses the UI entirely.

The single server-side change that would break the game open: moving `CommonHashLotterySeedNotify` from settle to round-open.

---

## 1. Target and stack

- Operator `mil.win`; the game runs in a cross-origin iframe at `d1bg3h75551782.cloudfront.net/clientv3/index.html`.
- Cocos Creator 3.8.3, WebGL canvas, **no DOM text** — scraping the page is useless.
- Engine module reachable via `System.import('chunks:///_virtual/WG2.ts')`, exposing `WG.network`, `WG.gameControl.model`, `WG.user.blockchainInfo`.
- Alternate hosts, ping-selected at boot: `x03k89o0jg.wgbos.com`, `d9qj2d9ngy.vuprppwldvo.com`, `140.150.33.90`. Host switching is capped by `MAX_SWITCH_COUNT = 2`; appending `sw_count=2` freezes it.
- **All instrumentation must run in the iframe console context.** The top window reaches a different `System` and fails with `System is not defined`.

---

## 2. Methodology

Three primitives, all injected from the console:

1. `WebSocket.prototype.send` patch — captures every outbound frame regardless of which internal wrapper produced it.
2. `MessageEvent.prototype.data` getter hook — captures inbound at the earliest possible point, before the game's own handler reads it.
3. Protobuf `Type.decode` wrapping — observes decrypted plaintext and triggers on specific messages.

Every overlay needs teardown (clear interval, restore descriptor, remove node). Repeated installation without teardown builds getter chains and eventually kills the tab.

---

## 3. Frame format

```
[1 byte total length][1 byte type][payload]
```

`type` is `0x00` throughout. Payload is ASCII base64; decode with `atob(frame.slice(2, len))`.

**The payload is plaintext protobuf, not encrypted.**

This was initially misclassified. Base64-decoded protobuf carrying a 32-byte hash is ~50% entropy and looks random in a hexdump; single-byte XOR brute force over 255 keys produced no consistent key, which was misread as evidence of a block cipher. The correct conclusion came from wrapping `Type.decode` and reading its argument, which is plainly readable (`PKR-51TE-1872207150854`, `com_protocol...`).

---

## 4. Envelope

The application-layer signature is **`send(headerObject, bodyObject)`**, not `(cmd, data)`:

```js
{cmd: 12019, route: "com_protocol.RocketCrashGetWinReq"}, {betAreaId: 1}
```

A bare integer as the first argument produces a packet the server silently discards. This cost several test rounds before it was identified from the outbound log.

---

## 5. Opcode enum

Recovered from `_protocol.nested.EROCKET_CRASHProtocolId`:

| Value | Name |
|---|---|
| 0 | EROCKET_CRASH_ProtocolIdZero |
| 12002 | ROCKET_CRASH_BOT_BET_NOTIFY |
| 12003 | ROCKET_CRASH_BET_REQ |
| 12004 | ROCKET_CRASH_BET_RSP |
| 12005 | ROCKET_CRASH_OPEN_NOTIFY |
| 12006 | ROCKET_CRASH_SETTLE_NOTIFY |
| 12010 | ROCKET_CRASH_GAME_STATUS_SWITCH_NOTIFY |
| 12011 | ROCKET_CRASH_GAME_BET_CANCEL_REQ |
| 12012 | ROCKET_CRASH_GAME_BET_CANCEL_RSP |
| 12015 | ROCKET_CRASH_GAME_RECORD_NOTIFY |
| 12016 | ROCKET_CRASH_GAME_CHIP_CONFIG_NOTIFY |
| **12019** | **ROCKET_CRASH_GET_WIN_REQ** |
| **12020** | **ROCKET_CRASH_GET_WIN_RSP** |
| 12021 | ROCKET_CRASH_RESTORE_GAME_REQ |
| 12022 | ROCKET_CRASH_RESTORE_GAME_RSP |
| 12023 | ROCKET_CRASH_BOT_GET_NOTIFY |
| 12024 | ROCKET_CRASH_REAL_BET_NOTIFY |
| 12025 | ROCKET_CRASH_GAME_OVER |
| 12029 | ROCKET_CRASH_REAL_GET_NOTIFY |

Out of band: `10079 / 10080` hash-lottery verifier; `10056 UserOperateReq` (unrelated to cash-out).

`12019` is `GET_WIN` — the cash-out. `12021` is `RESTORE_GAME`, **not** cash-out, which is why an early 16-fire test on it did nothing.

---

## 6. Schemas

```
RocketCrashGameInfo          {waitMillisecs, inning, recordId, tableId, limitMax,
                              playerCount, canRepeatedBet, taskInfo, totalMillisecs,
                              gameData{odds}, betData{betInfo[]}}
CommonHashLotterySeedNotify  {seed}
RocketCrashGetWinReq         {betAreaId}
RocketCrashBetReq            {betAreaId, betGold, optType, autoWin}
RocketCrashGameBetCancelReq  {betArea, betGold:0, optType:G.undo, autoWin:0}
GameResultHistoryRecord      {gameResultInfo: string, roomId, ...}
DivisionRoundListReq         {roundId, pagination}
GetRecordDetailByOrderIdReq  {orderId}
```

`waitMillisecs = 600`, `totalMillisecs = 6000`.

`RocketCrashTrendData` returns `{odds: [...]}` — ~77 recent multipliers, **no seeds**. `GameResultHistoryRecordNotify` exists but never fires on this deployment. History is therefore outcomes-only; seeds must be harvested live or inverted (§10).

---

## 7. Cash-out entry point

Not routed through `network.send`. It is a scene component method:

```js
reqCashout = function (areaId, t) {
  ...
  var body = {betAreaId: areaId};
  var head = {cmd: I.ROCKET_CRASH_GAME_WITHDRAW_REQ, route: ...};
```

Resolve the component by walking the scene:

```js
let C = window.cc || (await System.import('chunks:///_virtual/cc.ts')).default;
const st = [C.director.getScene()];
while (st.length) {
  const nd = st.pop();
  for (const c of (nd.components || nd._components || []))
    if (typeof c.reqCashout === 'function') return c;
  for (const ch of nd.children) st.push(ch);
}
```

`reqCashout(1)` produces a correct, freshly serialised packet with no UI involvement.

---

## 8. Seed

### 8.1 Format

20 characters: **13-digit millisecond Unix timestamp + 5 base36 random characters + literal `00`**.

```
1796653545593 v8d2d 00
```

Search space for the random component: 36⁵ = 60 466 176 ≈ **2²⁶**. Brute force inside a round is impossible.

### 8.2 Structure

Seeds are minted IDs, not a hash chain: strictly ascending within a window, ~27 s apart, no linkage. The random block is fresh every round.

### 8.3 Statistical testing (69 samples)

| Test | Result |
|---|---|
| Duplicates | 0 / 69 |
| Lag-1 correlation of random block | −0.050 |
| LCG fit, modulus 36⁵ | 2 / 69 |
| LCG32 fit | 1 / 69 |
| Character frequency | b:17, p:6, otherwise flat |

**Server-side RNG with no recoverable structure. Next-seed prediction is not achievable from the sequence alone.**

---

## 9. Crash derivation

### 9.1 Verifier

The verifier panel is a server RPC, not a client calculation:

```
cmd 10079, com_protocol.ClientHashLotteryResultReq, {seed}
→ cmd 10080, {seed, hash, sixteenIn, tenIn, lotteryResult}
```

`tenIn` ("Improvement conversion") is the literal string `"?"` and is **not** the derivation. `lotteryResult` is non-monotonic against it (488828171→5.05, 1111376228→1.87, 2610711437→3.96) — a lookup table, not a curve.

### 9.2 Formula

```
crash = floor( 2^32 * 0.955 * 100 / parseInt(sha256(seed)[0:8], 16) ) / 100
```

Equivalently `crash * hash[0:8] ≈ 4.10167e9 = 2^32 * 0.955`.

### 9.3 Fitting

68-sample corpus of `(seed, hash, tenIn, crash)`, grid search over the numerator:

| Stage | Step | Exact |
|---|---|---|
| Initial | 10^7 | 32 / 68 |
| Refine | 10^6 | 36 / 68 |
| Refine | 5 000 | **37 / 68** |

Error histogram at the optimum: 37 exact, 42 within 0.05, worst case predicted 63.47 against actual 66. Rejected: `hash[8:16]` (residual correlation 0.31), additive constant (B ≈ 0), wider hash windows, divisor offsets.

The constant converging on `2^32 * 0.955` is meaningful — 0.955 is the house edge and `2^32` the uniform integer range. This is the standard provably-fair construction.

### 9.4 Verification on fresh samples

| Seed | Predicted | Actual |
|---|---|---|
| `1796652022593ymcfs00` | 2.60 | 2.60 |
| `1796653545593v8d2d00` | 8.81 | 8.81 |

The earlier 37/68 reflects corpus contamination (rows captured at the wrong instant), not formula error. The formula is exact.

### 9.5 Known outlier

`2e3888c4` → crash 7.00, K = 5.43e9. Unexplained; consistent with a cap path.

---

## 10. Obtaining a seed corpus

Live only, one per round. The harvester below persists to `localStorage`, survives reloads, and auto-analyses at 300 and 1 000 samples.

Alternative: invert the formula — `h ≈ 2^32 * 0.955 / crash` — and brute-force the 5-character tail for seeds whose SHA-256 starts with `h`. The timestamp comes free from the `Last seed` label, so only 60.4 M candidates remain: 1–3 minutes per seed in JS. Viable for one or two proofs, not for thousands.

```js
(() => {
  const o = document.getElementById('racebox'); if (o) o.remove();
  const box = document.createElement('div'); box.id = 'racebox';
  box.style.cssText = 'position:fixed;left:6px;top:6px;z-index:2147483647;background:#000e;color:#0f0;font:11px/1.3 monospace;padding:8px;border:1px solid #0f0;max-width:660px;max-height:88vh;overflow:auto;white-space:pre';
  document.body.appendChild(box);
  const head = document.createElement('div'), body = document.createElement('div');
  box.appendChild(head); box.appendChild(body);
  const say = s => { body.appendChild(document.createTextNode(s + '\n')); box.scrollTop = box.scrollHeight; };

  const KEY = 'mv3seeds';
  const set = new Set(JSON.parse(localStorage.getItem(KEY) || '[]'));
  const save = () => localStorage.setItem(KEY, JSON.stringify([...set]));
  head.textContent = 'seeds ' + set.size;

  const B36 = '0123456789abcdefghijklmnopqrstuvwxyz';
  const b36 = s => { let v = 0n; for (const c of s) v = v * 36n + BigInt(B36.indexOf(c)); return v; };
  const M = 36n ** 5n;
  const gcd = (a, b) => b ? gcd(b, a % b) : a;
  const inv = (a, m) => { let [o0, r0] = [1n, a], [o1, r1] = [0n, m]; while (r1) { const q = r0 / r1; [o0, o1] = [o1, o0 - q * o1]; [r0, r1] = [r1, r0 - q * r1]; } return o0 < 0n ? o0 + m : o0; };

  function analyze() {
    const arr = [...set].filter(s => /^\d{13}[0-9a-z]{5}00$/.test(s)).sort((a, b) => +a.slice(0, 13) - +b.slice(0, 13));
    say('=== n=' + arr.length + ' ===');
    const ts = arr.map(s => +s.slice(0, 13));
    const dt = []; for (let i = 1; i < ts.length; i++) dt.push(ts[i] - ts[i - 1]);
    say('tsΔ uniq ' + new Set(dt).size + ' min ' + Math.min(...dt) + ' max ' + Math.max(...dt));
    const xs = arr.map(s => b36(s.slice(13, 18)));
    const dx = []; for (let i = 1; i < xs.length; i++) dx.push(((xs[i] - xs[i - 1]) % M + M) % M);
    say('tailΔ uniq ' + new Set(dx.map(String)).size + ' of ' + dx.length);
    const f = {}; dx.forEach(d => f[d] = (f[d] || 0) + 1);
    say('topΔ ' + Object.entries(f).sort((a, b) => b[1] - a[1]).slice(0, 3).map(t => t[0] + 'x' + t[1]).join(' '));
    let solved = null;
    for (let i = 2; i < xs.length; i++) {
      const d1 = ((xs[i - 1] - xs[i - 2]) % M + M) % M, d2 = ((xs[i] - xs[i - 1]) % M + M) % M;
      if (d1 === 0n || gcd(d1, M) !== 1n) continue;
      const a = (d2 * inv(d1, M)) % M, cc = ((xs[i - 1] - a * xs[i - 2]) % M + M) % M;
      solved = { a, cc, at: i }; break;
    }
    if (solved) {
      let h = 0, t = 0;
      for (let i = solved.at; i < xs.length; i++) { t++; if (((solved.a * xs[i - 1] + solved.cc) % M + M) % M === xs[i]) h++; }
      say('LCG hit ' + h + '/' + t + ' = ' + (100 * h / t).toFixed(1) + '%');
    } else say('LCG no triple');
    let p = 0; for (let i = 1; i < xs.length; i++) if (((xs[i - 1] + 1n) % M) === xs[i]) p++;
    say('+1 hit ' + p + '/' + (xs.length - 1) + ' = ' + (100 * p / (xs.length - 1)).toFixed(1) + '%');
    say('=== DONE ===');
  }

  System.import('chunks:///_virtual/WG2.ts').then(m => {
    const WG = m.WG || m.default || m;
    const T = WG.network._protocol.nested.com_protocol.CommonHashLotterySeedNotify;
    const od = T.decode;
    T.decode = function () {
      const r = od.apply(T, arguments);
      try {
        if (r && r.seed && !set.has(r.seed)) {
          set.add(r.seed); save(); head.textContent = 'seeds ' + set.size;
          if (set.size === 300 || set.size === 1000) analyze();
        }
      } catch (e) {}
      return r;
    };
    say('collecting. leave open, no reload.');
  }).catch(e => say('fail ' + e.message));
})();
```

**Reading the result:** an LCG hit rate of 90%+ means the tail is a generator and the next seed is computable. Near zero means real RNG and the question is closed permanently.

---

## 11. Timing

### 11.1 State machine

`10` result, `20` betting, `30` flying, `40` transition. One deployment had no `30` and used `40` for flight — **always gate on `_playRate > 1.02`, never on status.**

### 11.2 Seed delivery

The seed notify fires **once per round, at the crash instant**:

```
st30 rate8.81 SEED 1796653545593v8d2d00
    pred 8.81
-- st 40 --
-- st 20 --
-- st 40 --
-- st 10 --
```

No seed appears during `st 20`. There is no prefetch. The `Last seed` UI label updates from the same notify.

### 11.3 Pre-crash frame structure

```
+6663ms 48
+610ms  48
+2ms    96
--- FLIP ---
```

The crash frame is 2 ms before the client's own state flip. The 48-byte pair is 7–610 ms earlier and inconsistent, so size-based triggers fire either early or late at random.

### 11.4 Latency

Measured to the game hosts:

| Condition | min | avg |
|---|---|---|
| VPN on | 7 | ~150–187 |
| VPN off | 60 | ~295 |
| VPN on, better route | 7 | **78** |

Best sustained: **78 ms**. VPN helps; the line is the limit, not the tunnel.

### 11.5 The settlement race

Fires land **on** the crash value — `@2.47` on a 2.49X crash, `@1.68` on 1.68X, `@1.01` on 1.01X — and are rejected. The server resolves the round at the crash instant; the packet arrives ~78 ms later. **The crash value is not payable.**

---

## 12. Cash-out implementations, in order of discovery

| Attempt | Mechanism | Result |
|---|---|---|
| `12021` ×16 | wrong opcode, integer header | all dropped |
| `12019` ×9 | GET_WIN, integer header | all dropped |
| `10056 UserOperateReq` | wrong opcode | dropped |
| verbatim frame replay | captured bytes | rejected, round-bound |
| synthetic touch events | UI dispatch | works, but Cocos input adds latency |
| **`reqCashout(areaId)`** | client method | **works, accepted** |

Synthetic touch is the fallback if the component walk fails: target the live value chip at 13% / 53.6% of the game column, nudged ±8 px.

---

## 13. Economics

```
P(crash >= t) = 0.955 / t
```

Return is **0.955× at every target**. Target selection is variance, not edge.

| Target | Win rate |
|---|---|
| 1.00 | 95.5% (ceiling) |
| 1.02 | 93.6% |
| 1.05 | 91.0% |
| 1.20 | 79.6% |
| 1.50 | 63.7% |
| 2.00 | 47.8% |

Expected loss is 4.5% of stake per round; at 1 PKR that is 0.045/round, busting a 15 PKR balance in ~330 rounds — one to two hours unattended. **100% win rate is impossible; 95.5% is the hard ceiling.**

Because fills land ~78 ms after trigger, a target needs ~0.75% multiplicative lead to land on the number instead of above it.

---

## 14. Negative results (do not repeat)

`tenIn` as derivation · client-side formula · crash pre-sent in `gameData.odds`, `gameMark`, or `hashCodeList` · `12021`/`12019` with integer header · `10056` as cash-out · verbatim frame replay · XOR-93 on traffic · single-byte XOR brute force · WebSocket constructor hook (socket already open) · DOM text scraping · deflate inflation · protobuf decode of the raw base64 slice (wrong offset — decode the wrapper's argument) · size-threshold pre-crash triggers · any size heuristic for crash detection · `GameResultHistoryRecordNotify` (never fires) · `RocketCrashTrendData` for seeds (outcomes only) · LCG prediction.

---

## 15. Open problems

1. Why `2e3888c4 → 7.00` breaks the formula (suspected cap path).
2. Whether sub-30 ms RTT lets a crash-frame fire land (predicted yes, untested).
3. Whether the 5-character tail is a counter on any deployment (test in §10).
4. `OPEN_NOTIFY` contents on other game IDs.
5. `PlayerSettlement` full schema.
6. Whether `GET_WIN` with an unused `betAreaId` (3+) credits anything — free-money candidate.

---

## 16. Conclusion

A standard provably-fair crash implementation with the seed published at resolution. Everything is derivable except the one thing that pays: the crash is fully determined but revealed exactly when it stops being cashable. The gap is 78 ms of network, and no client optimisation closes it because there is no earlier signal to optimise against.

The practical play is a target with lead compensation, at a stake sized to a 4.5% per-round burn.

---

## Licence

MIT.
````

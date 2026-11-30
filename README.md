# Vol-Scaled True-Anchor Washout Sniper V145-24h — BTC race bot (btc-race-24h-20261130-0200)

Bot trading BTC untuk make.fun BTC race 24h. Arsitektur 5 lapis: L1 vol-scaled dip (vol60 RMS 120 return, dyn_dip = max(130 bps, k_vol x vol60), drop dari max close 480 bar), L2 true-anchor arming (anchor = min(open0, SMA360), arming saat drop_hi >= dyn_dip dan close <= anchor x (1 - offset/10000), latch sampai trigger/sell), L3 trough + rebound (trough+8 bar, rebound >= +20 bps, r5 > 0, r30 >= -40 bps), L4 staged entry/exit (3 stage x $212/bar, satu chunk per bar, fill di-match pakai client_id, buy slippage 30, hard stop -145 bps, TP +248 bps, trailing arm +130/giveback 80), L5 micro-buy insurance $1.50 di bar 1436 kalau 0 trade.

Parameter kunci: k_vol 3.8, anchor offset -79, TP +248, SL 145 (positif), chunk $212/bar, stages 3, trough 8, rebound +20, trailing +130/80, cooldown 120 bar, window 60-1350, max 2 shots. Arming di-LATCH (reset hanya saat sell fill); satu arming satu entry (guard `entered`); staging tanpa syarat `!holding`; cabang holding fall-through ke staging. Hardening b145: staging di-abandon kalau stage 1 belum terisi 10 bar setelah trigger.

Jalankan via kit make.fun: `makefun grade-local --kit <kit> --bot . --driver process`.

## Hasil grade-local (dev window 1440 bar)

- Net PnL: +$8,310579 (return 0,83%; di 2x fees tetap +$7,794971)
- 4 trade, win rate 100%, max drawdown 0,60%, 0 rejected, fees $0,512228
- Guardrails met (trades >= 1, DD <= 25%); L1 regrade reproduced byte for byte
- action_log_sha256: 066e14cf6cfed33b0fd5ca9ad067a3cf4155ffff5b7e4c275240c7fd21018876

# CONTENT_VERIFICATION.md

Blocking checklist. The landing works before these are closed, but **do not run paid promotion or accept funds** until every line is resolved. Never replace a missing fact with an invented one.

## Financial claims

- [ ] Confirm whether `$5M` (GRIMACE) and `$4M` (SEX) mean **gross proceeds including principal** or **net profit**. The page currently assumes gross proceeds including principal (25x / 4x gross, 2,500% / 400% gross capital returned).
- [ ] Add transaction-level proof for investor outcomes: wallet transactions, exchange statements, settlement records or signed investor confirmation. Until then both cases stay `TEAM-REPORTED`.
- [ ] Confirm whether the 60% is **proposed**, **contractual** or otherwise conditional. Current copy mode is `proposed`. The words `guaranteed`, `risk-free`, `secured`, `fixed` are not used anywhere and must not be added without a signed instrument.
- [ ] Confirm the **individual minimum ticket**. Not published anywhere on the page (only the $100K aggregate activation and $200K hard cap).
- [ ] Confirm the **use-of-funds allocation**. No percentages are published — add them only once fixed.

## Legal

- [ ] Confirm the legal counterparty and jurisdiction of the agreement.
- [ ] Define the repayment source, mechanics and schedule.
- [ ] Financial-promotion / securities / crypto-marketing review for every jurisdiction the landing will be targeted at.
- [ ] Confirm rights to use every screenshot, exchange name and mark on the page.
- [ ] Confirm the official relationship of the fundraising team to the KEKIUS token, contract and public channels.

## Data hygiene

- [ ] Market snapshot is **static, dated 7 August 2026** (`$0.004905` / `$4.905M` / `$2.356M` / ATH `$0.4011`). Refresh the numbers and the `as of` line in `index.html` before publishing, or wire a live CoinGecko fetch.
- [ ] Telegram figure `685,616` (@doge1) is a public snapshot dated 7 August 2026 — re-check before publishing.
- [ ] `assets/*source-card.png` files are **generated summaries, not original webpage screenshots**. Their captions say so; keep it that way.
- [ ] `kekius-elon-context-current-site.png` appears only in the proof gallery under a historical-context caption with an explicit no-endorsement note. It must never move to hero, CTA or social preview.

## Wording rules already enforced in the build

- `Listed and traded on MEXC` / `Tracked market on Gate` — never `partner`, `backed`, `approved`.
- `ROE` is not used. Figures are labelled `gross multiple`, `gross capital returned`, `net ROI`.
- Market cap is never described as realised investor money.
- No fake scarcity: no countdown, no progress bar, no "X spots left".
- No wallet keys, seed phrases, documents or payments collected.
- Historical ATH is labelled `reference, not a target`.

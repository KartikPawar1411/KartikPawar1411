### Hi, I'm Kartik 👋

I'm a computer science undergraduate at **SVKM's Dwarkadas J. Sanghvi College of Engineering**, Mumbai (B.Tech, 2024–2028), and I'm working towards **investment banking**.

I build deal analyses the way a banking team would: models start from **primary filings**, every Excel output is a **live formula**, and the numbers are re-checked by an **independent Python calculation with tests that run on every push**. Each project also ships a one-page tearsheet, and most come with a deck.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pawarkartik-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pawarkartik)

## Featured work

| | Project | Result |
|---|---|---|
| **M&A** | [**Torrent Pharma / JB Chemicals: merger model**](https://github.com/KartikPawar1411/Torrent-JB-Merger-Model) | Accretion/dilution analysis of a ₹26,678 cr cash-and-stock deal. It is 19.8% dilutive to FY27E EPS, and reported EPS breaks even only at ₹748 cr of synergies, against management's ₹450 cr target. Torrent bought control at a 7.7% discount to JB's pre-announcement price, and full open-offer acceptance would deepen FY28E dilution from 6.3% to 12.2% |
| **ECM** | [**Anthropic IPO: pricing case study**](https://github.com/KartikPawar1411/Anthropic-IPO-Case) | Reconstructs a $119.5bn Nasdaq IPO from SEC filings. At $83 the stock was 34.7x LTM revenue against a 7.2x peer median, which implies $170bn of revenue at peer multiples. My view: $83 was about right, as the stock was back at $82.79 within a week |
| **ECM** | [**flynas IPO: pricing case study**](https://github.com/KartikPawar1411/Flynas-IPO-Case) | Rebuilds the SAR 4.1bn Saudi Exchange IPO, the first airline listed there. At SAR 80 it was 31.5x FY2024 earnings, a 195% premium to Air Arabia. It closed day one at -3.4%, and pricing at SAR 76 would have cost issuer and sellers SAR 205m |
| **Financing** | [**CEAT: expansion financing and valuation**](https://github.com/KartikPawar1411/CEAT-Investment-Banking-Project) | A quarterly three-statement model shows ₹0 cr of a ₹300 cr tranche can be self-funded and a ₹551 cr peak bridge is needed, so the recommendation is to defer and resize. Includes NCD pricing, a DCF and comps |
| **PE / LBO** | [**LeverEdge: LBO modeling platform**](https://github.com/KartikPawar1411/leveredge) | A Python LBO engine with a Streamlit dashboard, a 13-sheet Excel model and an IC memo. The demo deal makes 18.1% IRR and 2.30x MOIC against a 20% hurdle, and clears it at 9.62x entry |
| **Automation** | [**FinAutomate: Excel/VBA valuation platform**](https://github.com/KartikPawar1411/FinAutomate) | Takes raw extracts through validated, source-traced comps, a football field and a DCF. All 340 ratio outputs match an independent check (synthetic data) |
| **ECM** | [**Dhoot Transmission IPO: pricing case study**](https://github.com/KartikPawar1411/Dhoot-Transmission-IPO-Case) | A ₹3,067 cr NSE IPO priced at 44.9x post-issue P/E, 16% below its RHP peers. It was 74.2x subscribed and left ₹1,113 cr on the table on day one, with my own ₹860–910 band |

<table>
<tr>
<td width="25%"><a href="https://github.com/KartikPawar1411/Torrent-JB-Merger-Model"><img src="https://raw.githubusercontent.com/KartikPawar1411/Torrent-JB-Merger-Model/main/docs/img/tearsheet.png" alt="Torrent / JB merger tearsheet"></a><br><sub><b>Torrent / JB</b>: merger tearsheet</sub></td>
<td width="25%"><a href="https://github.com/KartikPawar1411/Flynas-IPO-Case"><img src="https://raw.githubusercontent.com/KartikPawar1411/Flynas-IPO-Case/main/docs/img/tearsheet.png" alt="flynas IPO tearsheet"></a><br><sub><b>flynas IPO</b>: deal tearsheet</sub></td>
<td width="25%"><a href="https://github.com/KartikPawar1411/Anthropic-IPO-Case"><img src="https://raw.githubusercontent.com/KartikPawar1411/Anthropic-IPO-Case/main/docs/img/tearsheet.png" alt="Anthropic IPO tearsheet"></a><br><sub><b>Anthropic IPO</b>: deal tearsheet</sub></td>
<td width="25%"><a href="https://github.com/KartikPawar1411/CEAT-Investment-Banking-Project"><img src="https://raw.githubusercontent.com/KartikPawar1411/CEAT-Investment-Banking-Project/main/docs/img/tearsheet.png" alt="CEAT tearsheet"></a><br><sub><b>CEAT</b>: financing tearsheet</sub></td>
</tr>
<tr>
<td width="25%"><a href="https://github.com/KartikPawar1411/leveredge"><img src="https://raw.githubusercontent.com/KartikPawar1411/leveredge/main/docs/img/hero.png" alt="LeverEdge dashboard"></a><br><sub><b>LeverEdge</b>: LBO dashboard</sub></td>
<td width="25%"><a href="https://github.com/KartikPawar1411/FinAutomate"><img src="https://raw.githubusercontent.com/KartikPawar1411/FinAutomate/main/docs/img/valuation-case.png" alt="FinAutomate valuation summary"></a><br><sub><b>FinAutomate</b>: valuation summary</sub></td>
<td width="25%"><a href="https://github.com/KartikPawar1411/Dhoot-Transmission-IPO-Case"><img src="https://raw.githubusercontent.com/KartikPawar1411/Dhoot-Transmission-IPO-Case/main/docs/img/tearsheet.png" alt="Dhoot IPO tearsheet"></a><br><sub><b>Dhoot IPO</b>: deal tearsheet</sub></td>
</tr>
</table>

## How I work

- **Primary sources:** SEC filings (S-1, 424B4, 10-Q), SEBI and NSE documents (RHP, prospectus, basis of allotment) and company filings. Every figure is recorded with its URL, page and date.
- **Formula-driven Excel:** no hard-coded outputs. Integrity checks sit on a Checks sheet, and the Excel results are matched cell by cell against Python.
- **Tested:** pytest suites run in GitHub Actions on every push.
- **Packaged like a deal team:** one-page tearsheets, pitch decks, IC memos and write-ups that answer the questions an interviewer would ask.

**Finance:** financial modeling · M&A accretion/dilution · purchase price allocation · LBO · DCF and WACC · trading comps · precedent transactions · ECM and IPO pricing · NCD pricing · three-statement models · pitch books

**Tools:** Excel (VBA, data tables) · PowerPoint · Python (pandas, NumPy, openpyxl) · SQL · Git

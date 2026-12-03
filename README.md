# Princeton postdoc starting salaries

What a new postdoc at Princeton is paid, how that has changed since 2016, what Princeton and the postdoc union (PUPS-UAW) have each offered in bargaining, and how those offers compare with other institutions. Data as of November 14, 2026; bargaining proposals as of December 3, 2026.

Everything here is about the **starting** salary: the minimum for a postdoc with no prior postdoc experience. It doesn't cover associate research scholars, experience steps, or raises for people already employed. Inflation-adjusted figures are in October 2026 dollars, using the Bureau of Labor Statistics consumer price index for the Northeast.

- **Before 2023, Princeton paid the NIH minimum.** The floor rose only when NIH raised its stipend, from $47,484 in late 2016 to $54,840 in 2022.
- **A postdoc petition moved it.** Eight days after a January 19, 2023 letter from postdocs asking for $68,500, Princeton raised the minimum to $65,000 (an 18.5% raise), effective March 1, 2023.
- **Inflation has since erased that raise.** Northeast prices are up 13.5% since March 2023. Today's $65,000 buys about what the 2016 minimum did ($65,399 in October 2026 dollars).
- **Princeton's margin over NIH has mostly disappeared.** In March 2023, $65,000 was 15.1% above the NIH minimum of $56,484. Today NIH pays $63,480, and Princeton's floor is only 2.4% higher.
- **Princeton's 2028 offer would be worth less than the 2023 raise.** Its July 2028 rate of $74,000 would be worth about $70,300 in today's dollars, assuming 3% yearly inflation. The March 2023 raise to $65,000 was worth $73,756 in today's dollars when it took effect.
- **Princeton's offer trails nearby peers.** Unionized postdocs at Columbia, Weill Cornell and Mount Sinai start at $74,000–$75,812. HHMI's minimum is $70,000.

## Princeton's starting salary since 2016

![Princeton starting postdoc salary, nominal](figures/starting_salary_nominal.png)

## Adjusted for inflation

![Princeton starting postdoc salary, inflation-adjusted](figures/starting_salary_inflation_adjusted.png)

The shaded area assumes 3% yearly inflation after October 2026.

## How each side's offer has moved

![Starting salary offered by each side](figures/proposal_movement.png)

## Compared with other institutions

| Institution | Starting salary | Status |
|---|---|---|
| Penn (union proposal) | $85,000, then CPI or 3% a year | Proposal, March 2026; Penn hasn't countered |
| Weill Cornell | $75,812 from July 2026; $76,949 from July 2027 | Ratified contract, through June 2028 |
| Mount Sinai | $74,692 | Contract expired June 2026; status quo continues while a new one is bargained. Latest offers: Mount Sinai $75,000 (Nov 9, 2026), union $85,000 (Nov 20, 2026) |
| Columbia | $74,000 from ratification (Oct 2026); $75,000 by July 2028 | Ratified contract, 2026–2029 |
| HHMI | $70,000 | Minimum since April 2023; status quo continues |
| Princeton (University offer) | $70,000 from ratification; $74,000 by July 2028 | Latest counter, November 9, 2026 |
| Princeton (current) | $65,000 | Since March 2023 |
| NIH NRSA, level 0 | $63,480 | FY2026; status quo continues |

## How the numbers were made

The [notebook](princeton_postdoc_salaries.ipynb) has every number in a plain table, with its source linked where it first appears. All processing is in short, commented cells: monthly step series, adjustment with the regional consumer price index, and the charts. Running it regenerates the charts in `figures/` and the data tables in `data/`.

### Re-running

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace princeton_postdoc_salaries.ipynb
```

## Sources

**Princeton bargaining**
- [PUPS-UAW bargaining tracker](https://docs.google.com/spreadsheets/d/1k0nFDDDpAc_iJQmqIWCN6yXYZkpQiyNDBLROkRD7ufA/edit): every compensation proposal and counter. Links to each document are in section 3 of the notebook.
- [Princeton Dean of the Faculty: postdoc and associate research scholar unionization](https://faculty.princeton.edu/academic-professionals/information-about-postdoc-and-associate-research-scholar-unionization)

**Princeton history**
- [Princeton announcement of the $65,000 minimum](https://www.princeton.edu/news/2023/01/27/postdoctoral-scholars-princeton-receive-minimum-annual-salary-65000) (Jan 27, 2023)
- Daily Princetonian:
  - [postdoc op-ed on salaries](https://www.dailyprincetonian.com/article/2022/04/princeton-postdoc-pay-not-enough-salary-housing) (Apr 2022)
  - [the petition and raise](https://www.dailyprincetonian.com/article/2023/02/postdoctoral-researcher-letter-petition-university-increased-salary-demands-nassau-hall-princeton) (Jan 31, 2023)
  - [card campaign launch](https://www.dailyprincetonian.com/article/2023/12/princeton-news-stlife-postdoc-unionization-first-rally-card-campaign) (Dec 6, 2023)
  - [union vote](https://www.dailyprincetonian.com/article/2024/05/princeton-news-adpol-postdocs-affirmative-unionization-vote) (May 10, 2024)
  - [first bargaining session](https://www.dailyprincetonian.com/article/2024/10/princeton-news-adpol-postdoc-union-first-bargaining-session-salaries-housing) (Oct 30, 2024)
  - [rally at the March 9 session](https://www.dailyprincetonian.com/article/2026/03/princeton-news-broadfocus-postdocs-demonstrate-bargaining-session-demanding-increase-salaries-accommodations) (Mar 24, 2026)
  - [union members' op-ed on salaries](https://www.dailyprincetonian.com/article/2026/05/princeton-opinion-opguest-postdoc-bargaining-benefits-salaries-austerity) (May 2026)
  - [union members' op-ed on the strike authorization vote](https://www.dailyprincetonian.com/article/2026/11/princeton-opinion-opguest-postdocs-title-ix-sexual-harassment-negotiation-strike) (Nov 2026)

**Peer institutions**
- Columbia:
  - [2026–2029 contract](https://humanresources.columbia.edu/sites/humanresources.columbia.edu/files/content/Documents/Postdoctoral%20Workers%20CBA%20-%20UAW%20Local%204100%20-%202026%20-%202029.pdf) (minimums on page 8)
  - [2023–2026 contract](https://columbiapostdocunion.org/wp-content/uploads/2023/11/Postdoctoral-Workers-CBA-UAW-Local-4100-2023-2026-BOOKMARKS.pdf) (page 8)
  - [ratification vote result](https://columbiapostdocunion.org/cpw-contract-ratification-vote-results/)
  - [union site](https://columbiapostdocunion.org/)
- Weill Cornell: [WCMPU-UAW contract highlights](https://wcmpostdocunion.org/ta-highlights/)
- Mount Sinai:
  - [SPOC-UAW contract page](https://sinaipostdocunion.org/tentative-agreement/)
  - [SPOC-UAW Local 4100 proposal tracker](https://docs.google.com/spreadsheets/d/1rkTLoHwar12iohvn6N9Ubz57r75UGJXYxjLYk6oAxoE): [Mount Sinai proposal](https://drive.google.com/file/d/11JtbXX3Zwl8CzDodPF0JpXppGYH2OXTT/view) (Nov 9, 2026), [union counterproposal](https://drive.google.com/file/d/1WhYYO7CCMXBVDhoieZTZ5Emr24659tK5/view) (Nov 20, 2026)
- Penn:
  - [RAPUP-UAW bargaining portal](https://pennpostdocunion.org/bargaining-portal/)
  - [Compensation Proposal 1](https://drive.google.com/file/d/1LXaI8mGcRjGfGodnTKRf9f9otiJd1dyd/view) (Mar 12, 2026)
  - [Penn FY2027 minimum](https://almanac.upenn.edu/articles/fiscal-year-2027-minimum-stipend-levels-for-postdoctoral-researchers)
- HHMI: [postdoctoral associate scale](https://www.hhmi.org/sites/default/files/hhmi-postdoctoral-associate-scale.pdf)
- NIH Kirschstein NRSA stipend notices (Princeton's minimum before 2023, and NIH today): [FY2017](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-17-003.html), [FY2018](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-18-175.html), [FY2019](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-19-036.html), [FY2020](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-20-070.html), [FY2021](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-21-049.html), [FY2022](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-22-132.html), [FY2023](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-23-076.html), [FY2024](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-24-104.html), [FY2025](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-25-105.html), [FY2026](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-26-044.html)

**Inflation**
- [BLS consumer price index for the Northeast](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexhistorical_northeast_table.htm)

## About

Made by Adrian Bondy in a personal capacity. This is not an official PUPS-UAW product and is not endorsed by PUPS-UAW. Claude Opus 5.5 was used to help gather the data and write the code.

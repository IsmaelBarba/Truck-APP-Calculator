# Load Check – Truck Load Calculator

A phone web app to decide fast whether a load offer is worth taking.

**Inputs:** rate, loaded miles, deadhead miles, tolls, days on load (optional), fuel price, MPG, driver pay (per mile **or** % of revenue), and your minimum.

**Shows:** net profit, profit per day, profit per mile, rate per mile (loaded only and with deadhead), break-even rate per mile, and a **green "Worth it" / red "Under your minimum"** flag. When a load is red it tells you the rate to counter at.

## How it figures

| Item | Formula |
|---|---|
| Total miles | loaded + deadhead |
| Fuel | total miles ÷ MPG × fuel price |
| Driver pay (per mile) | pay/mi × total miles (or loaded only, if "pay on deadhead" is off) |
| Driver pay (% of revenue) | rate × % |
| Net profit | rate − fuel − driver pay − tolls |
| Profit / mile | net profit ÷ total miles |
| Rate / mile, loaded only | rate ÷ loaded miles |
| Rate / mile, with deadhead | rate ÷ total miles |
| Break-even / mile | lowest rate with $0 profit ÷ total miles (with % pay: (fuel + tolls) ÷ (1 − %) ÷ total miles) |
| Profit / day | net profit ÷ days. If days is left blank, days = total miles ÷ your miles per day (default 500), rounded up to the half day |

Your minimum can be a profit per mile, a rate per mile, a net profit amount, or a profit per day.
Fuel price, MPG, driver pay, miles per day and minimum are saved on the phone, so each new load only needs rate, miles and tolls.

Fixed costs (truck payment, insurance, maintenance) are not included. Set your minimum high enough to cover them.

## Use it on your phone

1. In the GitHub repo, go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
2. Open `https://ismaelbarba.github.io/Truck-APP-Calculator/` on your phone.
3. Add to home screen (iPhone: Share → Add to Home Screen; Android: ⋮ → Install app). It works offline after the first visit.

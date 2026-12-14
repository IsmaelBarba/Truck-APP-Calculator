# Load Check – Truck Load Calculator

A phone web app to decide fast whether a load offer is worth taking.

**Inputs:** rate, loaded miles, deadhead miles, tolls, fuel price, MPG, driver pay per mile, and your minimum.
**Shows:** profit, profit per mile, rate per loaded mile, rate per total mile, and a **green "Worth it" / red "Under your minimum"** flag. When a load is red it tells you the rate to counter at.

## How it figures

| Item | Formula |
|---|---|
| Total miles | loaded + deadhead |
| Fuel | total miles ÷ MPG × fuel price |
| Driver pay | pay/mi × total miles (or loaded only, if "pay on deadhead" is off) |
| Profit | rate − fuel − driver pay − tolls |
| Profit / mile | profit ÷ total miles |
| Rate / loaded mi | rate ÷ loaded miles |
| Rate / total mi | rate ÷ total miles |

Your minimum can be a profit per mile, a rate per total mile, or a total profit amount.
Fuel price, MPG, driver pay and minimum are saved on the phone, so each new load only needs rate, miles and tolls.

Fixed costs (truck payment, insurance, maintenance) are not included. Set your minimum high enough to cover them.

## Use it on your phone

1. In the GitHub repo, go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
2. Open `https://ismaelbarba.github.io/Truck-APP-Calculator/` on your phone.
3. Add to home screen (iPhone: Share → Add to Home Screen; Android: ⋮ → Install app). It works offline after the first visit.

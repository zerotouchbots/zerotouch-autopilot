# ZeroTouch Autopilot

**Automated options and stock trading rules for your Interactive Brokers account. No coding.**

ZeroTouch Autopilot is Windows software that executes the trading rules you build in a step-by-step wizard on your own Interactive Brokers (IBKR) account. It enters, manages, rolls and exits trades by your rules, every day, without skipping a day.

- Website: https://zerotouchbots.com/en
- En español: https://zerotouchbots.com
- Live results of a real IBKR account run by Autopilot: https://zerotouchbots.com/en/live
- Guide: https://zerotouchbots.com/en/autopilot-guide

> This repository holds documentation only. Autopilot is distributed as a signed Windows installer from zerotouchbots.com.

---

## What it automates

**Options**
- Vertical spreads (debit and credit), iron condors, PMCC / diagonals, the wheel (cash-secured put + covered call), long calls or puts.
- 0DTE to LEAPS, or your own structure with up to 4 legs (strike by delta, % of price, width or fixed).
- Multi-leg positions are sent as a single combo order.
- US stocks and ETFs, and the SPX, NDX and XSP indexes.

**Stocks (long)**
- Buys when the rule's signal is met and places take profit, stop loss and trailing stop at IBKR as GTC orders, which keep working with the PC off.
- Stock rules are included in every plan, with the same number of rules as options.

**Entry signals**
RSI, moving-average crosses, price vs moving average, opening range, opening gap, day change, change since the open, VWAP, VIX, price, distance to the day's high/low, pullbacks, another ticker's day change.

**Exits**
Take profit, stop loss, trailing stop, days to expiration, rolls, timed close.

## How it works

1. Install Autopilot on your Windows PC, next to IB Gateway or TWS.
2. Build a rule with the wizard: a pre-built strategy or your own. Review the rule in plain words and the preview with today's real option chain.
3. Activate it. Autopilot checks every rule every second while the market is open, each rule with its own capital, and only touches the positions it opened.

Also included:
- Optional account-level loss limit (daily and/or total, in US$ or %): stops opening or closes everything.
- Adopts an existing position so a rule manages it.
- Resumes after power or internet outages.
- Emails every trade.

## What it does not do

- It does not pick strategies or promise results: it executes your rules. It is not investment advice.
- It never holds client funds: ZeroTouch cannot withdraw money.
- It works only with Interactive Brokers and requires IBKR market data. Your PC must be on with IB Gateway or TWS open.

## Pricing and free trial

Plans by number of active rules (1, up to 5, unlimited), monthly or yearly: https://zerotouchbots.com/en#planes

Free trial on an IBKR paper account: https://zerotouchbots.com/en/trial

## Related

**ZeroTouch Guard**: free risk limits for letting any AI trade your IBKR or Robinhood account through MCP, with the optional ZeroTouch Agent. https://github.com/zerotouchbots/zerotouch-guard

## Language

English and Spanish.

## Contact

contact@zerotouchbots.com · chat on https://zerotouchbots.com

ZEROTOUCH LLC (Florida, USA).

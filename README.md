# WardN method

Nasdaq 100 · Quant algo bot · Intraday

This repository documents, in plain words, how the WardN trading bot works.
It contains documentation only. It does not contain the bot's code, its
settings or any signal you can trade.

- Website: https://wardntrading.com/
- Method: https://wardntrading.com/method/
- Risks: https://wardntrading.com/risks/
- Verified account: https://wardntrading.com/verified/

## What WardN is

WardN is a quant trading bot that trades the Nasdaq 100 intraday through a
CFD (US100Cash) on a real XM account. The account can be copied on XM
(copy trading), and its full trade history is verified independently on
Myfxbook.

## The four steps

The bot repeats four steps, every second.

### 1. Read
Every quote of the Nasdaq 100 is read each second: price, bid-ask spread
and how active the market is.

### 2. Project
Every minute, the system simulates many possible paths for the next five
minutes. Together they describe an estimated dispersion of the price, not
a certain prediction.

- **Reference path:** a summary of all the paths.
- **5/10 band:** the zone where half of the paths stay.
- **9/10 band:** the zone where nine paths out of ten stay.

### 3. Validate
A movement is confirmed only if most of the following one-minute closes stay
on the expected side. A confirmed movement is not a winning trade: it is a
movement that held under the bot's rule.

### 4. Execute
An order is sent only when every condition is met. Positions are intraday
and last from a few minutes to a few hours, longer than the five-minute
projection that triggers them. They are closed before the night.

## What is evaluated

- The real coverage of the bands: how often the price actually stays inside.
- The stability of the projections over time.
- The projection errors.
- The market conditions where the model works less well, such as major
  announcements or very wide spreads.

## What is public

- The principle and the four steps above.
- The rules described in this repository and on the website.
- The full trade history, on the verified account page.

## What stays proprietary

- The settings of the bot.
- The exact code of the bot and of the projection model.
- Pull requests that ask for them will be closed.

## Limits

- A projection is a dispersion estimate, not a forecast of the next price.
- Bands can fail: a 9/10 band is expected to be left about one time in ten,
  and more often around announcements.
- Spread, swap, slippage and execution delay reduce or reverse any edge.
- A copier's account can differ from the master account (size, timing,
  broker conditions).

## Disclosure

WardN is paid by XM when an account is opened through its partner links.
The author is also the trader whose account is copied.

## Risk notice

CFDs carry a high risk of capital loss. Copying a strategy does not remove
risk: you can lose all the capital allocated to copying. Past trades do not
indicate future results. Nothing in this repository is investment advice.

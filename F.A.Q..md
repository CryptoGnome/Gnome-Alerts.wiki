1. ## General Questions:

Q: **Why is nothing showing up on the exchange after my alerts fire?**

A: There could be likes of things causing this, so you will need to provide more information. You will want to check your error log as all your answers are in there. https://use.autoview.with.pink/hc/en-us/articles/115001869928-How-do-I-check-for-errors-

Q: **Why does my subscription not show active after I paid?**

A: Most of the time, this is corrected by simply revoking Google Payments by navigating to your permissions page, scrolling to the bottom and clicking the "Revoke" button to the right of Google payments. If this does not fix it however, ensure you are logged into Chrome using the same email address you were logged in with when Subscribing.

Q: **Do I need to leave the exchange and Tradingview open all the time?**

A: No. You can go as far as even closing Chrome, Autoview has built-in listeners to ensure it catches your alerts as long as your computer is on.

Q: **Why am I getting duplicate, sometimes even more trades happening per alert?**

A: Multiple orders per alert are typically caused by having more than 1 Tradingview tabs open, or more than 1 Chrome running Autoview. Most people run Autoview on a VPS to ensure 24/7 uptime and no duplicates.

Q: **Does Autoview work on Raspberry pi's? Linux?**

A: Yes. Anywhere you can get Chrome, you can run the extension.

Q: **Does my syntax look good? Will it work?**

A: Best way to know is to use the disabled parameter and watch your console to ensure the order will be placed as you'd expect it to.

e=bitmex s=xbtusd b=long p=-10% l=50 d=1

**2. ## Tradingview Specific Questions:**

**Q: What is repainting?**

A:: Repainting is the reason forward testing with live alerts is so important. It is all explained here: https://backtest-rookies.com/2017/11/29/tradingview-indicator-repainting/ .

**Q: What is forward testing?**

A: Definitions can vary, but in this case it is testing a strategy with live alerts without closing the chart. Let it run for a bunch of alerts and then compare that each alert fired where there is a trigger in your strategy. Now open that chart in a new tab so it gets a refresh, and again, ensure that nothings changed. All the plots on your chart should still match the alerts in the log. Forward testing also allows you to compare fees and slippage from real trades versus your backtest.

**Q: What should I not use Heiken Ashi, Renko or other calculated candles?**

 A: These candle types don't plot using the actual open/close of the market. Therefore your entries/exits when backtesting are false and inaccurate. This makes any backtest look a lot better than it should. They also result in false alerts and repainting.**

3. **## Exchange Specific Questions:**

**### Binance**

Q: **I'm getting a 400 error and nothing works.**

A: You need to sync your computers clock, your time is not syncing with the Binance API. Here is the most used way to sync your clock -> timesynctool.com

Q: **Why does it not always place more order? Min_Notional error, insufficient funds etc.**

A: Binance, even when trading manually, does not allow dust trades. Therefore, using q=100% will rarely work, especially on the sell side. You need to test the market you're on manually to see what their allowance is. Most of the time they truncate after 2 decimals. Is you had 0.02121212, Binance would only accept a trade for 0.02. You would need closer to q=95% in order to get that right.

Workaround Syntax : The third command will typically fail as you have used as much of your balance as you can. b=sell q=90% | delay=1 b=sell q=90% | delay=1 b=sell q=90%

**### Bittrex**

Q: **Why does using t=market give me a "MARKET_ORDERS_DISABLED" error?**

A: Bittrex disabled market orders via their api a long time ago, so you need to make use of the p= syntax here if you want to buy/sell at market.

**4. ## Other Resources**

 * If you want more buys make the candle shorter, if you want less buys make the candle longer.

 * If you can not find a candle length you like you can make custom ones in TV using the method below

**ProfitTrailer Settings**

Put you PT bot in SOM (sell only mode)
Disable DCA (use code in the pinned private discord message)


****Alerts Syntax****

******Alerts Syntax Code (Message)******

e=binance s=ONTBTC b=buy u=currency q=0.00175 t=limit p=0.75%

e=binance s=ONTBTC b=buy delay=40 c=order

**What each code means:**

https://autoview.with.pink/#syntax

**Helpful Syntax Maker**

https://docs.google.com/spreadsheets/d/16VI_OLHW2Hz06ffPM86d9OZFH4j1X60Bs3IM5yz0OVY/edit?usp=sharing

https://gyazo.com/58fff450668a6eba6dbc040a9e4dfb66
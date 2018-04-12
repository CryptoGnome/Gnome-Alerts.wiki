**## How to Set Up Alerts**

[![Screenshot from Gyazo](https://gyazo.com/834782c0db173acacf91f1a0fa4a3d4b/raw)](https://gyazo.com/834782c0db173acacf91f1a0fa4a3d4b)

[![Screenshot from Gyazo](https://gyazo.com/0361355a67d22e017a9b9f10666e7a0c/raw)](https://gyazo.com/0361355a67d22e017a9b9f10666e7a0c)

[![Screenshot from Gyazo](https://gyazo.com/21f73fb2146da2e41f121b1bdad4ca99/raw)](https://gyazo.com/21f73fb2146da2e41f121b1bdad4ca99)

[![Screenshot from Gyazo](https://gyazo.com/f6cbed79ec634aff5f6631322dd30602/raw)](https://gyazo.com/f6cbed79ec634aff5f6631322dd30602)

There are a few things you want to keep in mind when setting up alerts. Think as a PAIR in Profit Trailer as the signal WILL buy that pair more than once In most cases. You want to make sure you are not running to many pairs at once or you will use up your balance to quickly and not be able to make enough buys if there is a large market change.

Here is a good starting point to get a rough idea of how many signals you may want to run at a time depending on your balance:

https://cdn.discordapp.com/attachments/427148984293785611/427866672200941581/signalsdcacalc.xlsx

**##Setting up an Alert in TradingView:**

1. Log into your tradingview account

2. Identify the coinpair you want to trade (i.e. ETHBTC) and type that in the search box.
 (double check the correct exchange is displayed)

3. Choose your candle length (options next to search box)

4. Click the + sign to add an alert

5. You will then be prompted with a configuration box for the alerts

6. Enter the syntax below into the messages box, ensure that the dropdowns are reflective of what you see in the picture above (first box may be different depending on what signal you are using).

a=APINAME HERE e=binance s=NCASHETH b=buy u=currency q=0.02 t=limit p=0.75%

a=APINAME HERE e=binance s=NCASHETH b=buy delay=40 c=order


****Autoview (AV) commands in the above examples work as follows:****

* a= tells AV what API to send the commands that will follow

* e=binance tells AV to send the commands to Binance exchange

* s=NCASHETH tells AV to send a buy order for the pair NCASHETH

* b=buy tells AV to...well, buy :)

* u=currency defines if it’s an order for contracts or currency

* q=0.02 defines the amount of the base currency to buy (make sure to change this for your pair based on the exchange minimum)

* t=limit defines the type of order to send to the exchange. Options for most exchanges are market and limit. We will be using limit, as market orders sometimes result in sub-optimal buys

* p=0.75% defines how much to overcut/undercut the triggered buy order from Gnome-alerts. This is necessary to ensure that our buy order is filled more often than not, by adding an extra 0.75% to the original buy price

* delay=40 tells AV to wait 40 seconds after sending the next command in the line

* c=order tells AV to cancel the buy order if it’s not filled (after the previous 40 second delay).






***
[![](http://img.youtube.com/vi/YtTIuSah3s4/0.jpg)](http://www.youtube.com/watch?v=YtTIuSah3s4 "")

***





# Basic Gnome Alerts
Below are the current Alerts that are available to the Founder's & Tier One Gnome Alerts Subscribers.


### _To gain access to alerts please refer to the Sticky Post in the private Discord channels._

Please watch the video below for a full guide on setting up the alerts.




***

[![](http://img.youtube.com/vi/ZaWqO4usNVo/0.jpg)](http://www.youtube.com/watch?v=ZaWqO4usNVo "")


***

# Gnome Alert #1 
https://www.tradingview.com/script/OG96psKm-Gnome-Signal-1-V2/


_**This Alert is based off the following techniques: **_


### LOWBB:

This is our main indicator to predict when the market is oversold.



### RSI:

This is our confirming indicator looks for levels below your set Lower RSI.


### Our SECRET SAUCE For Slowdown & Reversal Prediction

If all off these condition are met then it will make a buy!

# Gnome Alert v3.0
https://www.tradingview.com/script/xa4DqimS-v3-0-Gnome-Alerts/  



_**This Alert is based off the following techniques: **_


### LOWBB:

This is our main indicator to predict when the market is oversold.



### RSI:

This is our confirming indicator looks for levels below your set Lower RSI.


### Our SECRET SAUCE For Slowdown & Reversal Prediction

If all off these condition are met then it will make a buy!


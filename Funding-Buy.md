https://www.tradingview.com/script/89taZYlt-Funding-Buy-Script/

https://youtu.be/L5KYer_IF_M

```
-------------------------------------------------------------
-------------------------------------------------------------
DERIBIT LONG SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=trend e=deribit s=btc-perpetual c=order
a=trend e=deribit s=btc-perpetual b=short c=position t=market
delay=1
a=trend e=deribit s=btc-perpetual b=long q=10 t=post
a=trend e=deribit s=btc-perpetual b=long c=position ps=position p=50

-------------------------------------------------------------
-------------------------------------------------------------
DERIBIT SHORT SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=trend e=deribit s=btc-perpetual c=order
a=trend e=deribit s=btc-perpetual b=long c=position t=market
delay=1
a=trend e=deribit s=btc-perpetual b=short q=10 t=post
a=trend e=deribit s=btc-perpetual b=short c=position ps=position p=-50

-------------------------------------------------------------
-------------------------------------------------------------
BITMEX LONG SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=trend e=bitmex s=xbtusd c=order
a=trend e=bitmex s=xbtusd b=short c=position t=market
delay=1
a=trend e=bitmex s=xbtusd b=long q=100 t=post
a=trend e=bitmex s=xbtusd b=long tp=-800 c=position p=50

-------------------------------------------------------------
-------------------------------------------------------------
BITMEX SHORT SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=trend e=bitmex s=xbtusd c=order
a=trend e=bitmex s=xbtusd b=long c=position t=market
delay=1
a=trend e=bitmex s=xbtusd b=short q=100 t=post
a=trend e=bitmex s=xbtusd b=short tp=800 c=position p=-50


Important things to note:
--------------------------
* a = account name of your API key
* e = exchange
* s = trading pair
* b = direction of trade
* c = close/cancel a position or order
* t = type of order being used
* delay = amount of time to wait before moving to next function
* q = amount of contracts
* p = price from avg entry to take profit
* tp = trigger price ( we use a trigger price FAR AWAY to instantly trigger the take profit as a limit order)
* ps= Special function for Deribit only so you can set a limit order based of the avg entry price.
```


![](https://i.gyazo.com/e476b235e306c7339acc415735f25cc4.png)
https://www.tradingview.com/script/phLPVZ2z-Pivot-Point-Bot/

```
-------------------------------------------------------------
-------------------------------------------------------------
DERIBIT LONG SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=mvng e=deribit s=btc-perpetual c=order
delay=1
a=mvng e=deribit s=btc-perpetual b=short c=position t=market
delay=1
a=mvng e=deribit s=btc-perpetual b=long q=20 t=market

-------------------------------------------------------------
-------------------------------------------------------------
DERIBIT SHORT SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=mvng e=deribit s=btc-perpetual c=order
delay=1
a=mvng e=deribit s=btc-perpetual b=long c=position t=market
delay=1
a=mvng e=deribit s=btc-perpetual b=short q=20 t=market

-------------------------------------------------------------
-------------------------------------------------------------
BITMEX LONG SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=ether e=bitmex s=xbtusd c=order
delay=1
a=ether e=bitmex s=xbtusd b=sell c=position t=market
delay=1
a=ether e=bitmex s=xbtusd b=buy q=2000 t=market
delay=1
a=ether e=bitmex s=xbtusd b=buy c=position sl=-1% t=market

-------------------------------------------------------------
-------------------------------------------------------------
BITMEX SHORT SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=ether e=bitmex s=xbtusd c=order
delay=1
a=ether e=bitmex s=xbtusd b=buy c=position t=market
delay=1
a=ether e=bitmex s=xbtusd b=sell q=2000 t=market
delay=1
a=ether e=bitmex s=xbtusd b=sell c=position sl=1% t=market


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

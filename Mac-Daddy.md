https://www.tradingview.com/script/kcjm3dtD-MAC-DADDY-GNOME-PRO/

```
-------------------------------------------------------------
-------------------------------------------------------------
DERIBIT LONG SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=dbit e=deribit s=btc-perpetual b=short c=position t=market
delay=1
a=dbit e=deribit s=btc-perpetual b=long q=1000 t=market

-------------------------------------------------------------
-------------------------------------------------------------
DERIBIT SHORT SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=dbit e=deribit s=btc-perpetual b=long c=position t=market
delay=1
a=dbit e=deribit s=btc-perpetual b=short q=1000 t=market

-------------------------------------------------------------
-------------------------------------------------------------
BITMEX LONG SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=trend e=bitmex s=xbtusd b=short c=position t=market
delay=1
a=trend e=bitmex s=xbtusd b=long q=2000 t=market

-------------------------------------------------------------
-------------------------------------------------------------
BITMEX SHORT SYNTAX
-------------------------------------------------------------
-------------------------------------------------------------
a=trend e=bitmex s=xbtusd b=long c=position t=market
delay=1
a=trend e=bitmex s=xbtusd b=short q=2000 t=market





Important things to note:
--------------------------
a = account name of your API key
e = exchange
s = trading pair
b = direction of trade
c = close/cancel a position or order
t = type of order being used
delay = amount of time to wait before moving to next function
q = amount of contracts
p = price from avg entry to take profit
tp = trigger price ( we use a trigger price FAR AWAY to instantly trigger the take profit as a limit order)
ps= Special function for Deribit only so you can set a limit order based of the avg entry price.
You can use Autoview to send buy signals. It works as follows:

Assuming bots for ETH or BTC

1. Create the API key for your account you want Autoview to connect to. You must end up with 2 keys: one default and one private; one for either ETH or BTC.

2. Go to Autoview configuration, API settings and:

2.Use "*" for the API name, Copy paste the Default and Private key for ETH or BTC created in step 1. Save and test connection.

3. You then need to change your signal alerts and add the "a=" command. In the command part of each signal you want to create, you now need to do:

A=* e=binance s=ETHBTC b=buy u=currency q=0.00155 t=limit p=0.35%

a=* e=binance s=ETHBTC b=buy delay=240 c=order
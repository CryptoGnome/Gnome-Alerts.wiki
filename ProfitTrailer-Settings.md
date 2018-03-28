## DCA.properties
https://cdn.discordapp.com/attachments/426786278818709517/427907887759753227/DCA.properties

## PAIRS.properties
https://cdn.discordapp.com/attachments/426786278818709517/428382517708718080/PAIRS.properties

## DCA.properties

```max_cost = 0.01
max_buy_times = 10

buy_strategy = LOWBB
buy_value = 0
buy_trigger = -5
trailing_buy = 0.1

sell_strategy = GAIN
sell_value = 1
sell_trigger = 1
trailing_profit = 0.5
stop_loss_trigger = 0

buy_available_volume_trigger = 125
ignore_sell_only_mode = false
max_buy_spread = 0
min_buy_balance = 0

pending_order_wait_time = 0
```

## PAIRS.properties

```MARKET = BTC

#If you turn on trading the bot will try to sell ANY coin you already own
ALL_trading_enabled = true
ALL_enabled_pairs = ALL

ALL_max_cost = 0.0012
ALL_min_buy_balance = 0
ALL_min_buy_volume = 500
ALL_min_buy_price = 0
ALL_max_trading_pairs = 50
ALL_max_buy_spread = 1

ALL_buy_strategy = LOWBB
ALL_buy_value = 5
ALL_trailing_buy = 0.1

ALL_sell_strategy = GAIN
ALL_sell_value = 1
ALL_trailing_profit = 0.5

All_stop_loss_trigger = 0
ALL_stop_loss_timeout = 0
ALL_panic_sell_enabled = false

ALL_DCA_enabled = true

ALL_sell_only_mode = true

ALL_btc_price_drop_trigger = 0
ALL_btc_price_drop_recover_trigger = 0

ALL_btc_price_rise_trigger = 0
ALL_btc_price_rise_recover_trigger = 0

#Does not work on binance
ALL_consecutive_buy_trigger = 0

#Does not work on binance
ALL_consecutive_sell_trigger = 0

ALL_pending_order_wait_time = 0
ALL_combined_cancel_pending_trigger = 0
```
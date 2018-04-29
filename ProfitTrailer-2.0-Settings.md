**_!!!THESE ARE PROFIT TRAILER 2.0 SETTINGS BE ADVISED!!!_**

# Pairs
```
#-------------------------------
#CryptoGnome v2.0 Settings
#-------------------------------
start_balance = 0

market = BTC
enabled_pairs = ALL
hidden_pairs = ALL
keep_balance = 0

#-------------------------------
#Options (:P)
#-------------------------------
DEFAULT_buy_max_change_percentage = 8
#DEFAULT_buy_min_change_percentage = -10

DEFAULT_trading_enabled = true
max_trading_pairs = 5
pair_min_listed_days = 14
DEFAULT_DCA_enabled = true

DEFAULT_initial_cost = 0.0015
DEFAULT_initial_cost_percentage = 0
DEFAULT_min_buy_volume = 200
DEFAULT_min_buy_price = 0
DEFAULT_max_buy_spread = 1
DEFAULT_min_orderbook_volume_percentage = 100

#-------------------------------
#v2.0 Multiple Buy Strategies
#-------------------------------
DEFAULT_A_buy_strategy = LOWBB
DEFAULT_A_buy_value = 5
DEFAULT_A_buy_value_limit = -2.5

DEFAULT_B_buy_strategy = RSI
DEFAULT_B_buy_value = 33
DEFAULT_B_buy_value_limit = 0

DEFAULT_trailing_buy = 0


#v2.0 Multiple SELL Strategies
#---------------------------
DEFAULT_A_sell_strategy = GAIN
DEFAULT_A_sell_value = 1

DEFAULT_B_sell_strategy = RSI
DEFAULT_B_sell_value = 40

DEFAULT_trailing_profit = 0.16

#---------------------------
#Hidden Pairs
#---------------------------
BNB_trading_enabled = false

#---------------------------
#Panic Buttons
#---------------------------
#PPT_panic_sell_enabled = true

DEFAULT_panic_sell_enabled = false
DEFAULT_sell_only_mode_enabled = true
DEFAULT_rebuy_timeout = 2

#---------------------------
#Triggers
#---------------------------
price_trigger_market = BTC
price_rise_trigger = 0
price_rise_trigger_recover = 0
price_drop_trigger = 0
price_drop_recover_trigger = 0

#---------------------------
#BTC BLACKLIST
#---------------------------
TRX_trading_enabled = false
```

**_!!!THESE ARE PROFIT TRAILER 2.0 SETTINGS BE ADVISED!!!_**


# DCA
```
#-----------------------------------
#CryptoGnome v2.0 BETA Settings#
#########-FEED ME DCA-##########
#-----------------------------------

DCA_keep_balance = 0
DCA_keep_balance_percentage = 0
DEFAULT_DCA_max_cost = 10


#-----------------------------------
#v2.0 Multiple DCA Buy Strategies
#-----------------------------------
DEFAULT_DCA_A_buy_strategy = LOWBB
DEFAULT_DCA_A_buy_value = 5
DEFAULT_DCA_A_buy_value_limit = -2.5

DEFAULT_DCA_B_buy_strategy = RSI
DEFAULT_DCA_B_buy_value = 33
DEFAULT_DCA_B_buy_value_limit = 5

DEFAULT_DCA_trailing_buy = 0


#-----------------------------------
#DCA ME
#-----------------------------------
DEFAULT_DCA_max_buy_times = 20

DEFAULT_DCA_buy_percentage_1 = 50
DEFAULT_DCA_buy_trigger = -5.0
DEFAULT_DCA_buy_percentage_2 = 50
DEFAULT_DCA_buy_percentage_3 = 50
DEFAULT_DCA_buy_percentage_4 = 50
DEFAULT_DCA_buy_percentage_5 = 50
DEFAULT_DCA_buy_percentage_6 = 50
DEFAULT_DCA_buy_percentage_7 = 50
DEFAULT_DCA_buy_percentage_8 = 50
DEFAULT_DCA_buy_percentage_9 = 50
DEFAULT_DCA_buy_percentage_10 = 50
DEFAULT_DCA_buy_percentage_11 = 50
DEFAULT_DCA_buy_percentage_12 = 50
DEFAULT_DCA_buy_percentage_13 = 50
DEFAULT_DCA_buy_percentage_14 = 50
DEFAULT_DCA_buy_percentage_15 = 50
DEFAULT_DCA_buy_percentage_16 = 50
DEFAULT_DCA_buy_percentage_17 = 50
DEFAULT_DCA_buy_percentage_18 = 50
DEFAULT_DCA_buy_percentage_19 = 50
DEFAULT_DCA_buy_percentage_20 = 50

#DCA a coin if RSI is under 30, EMAGAIN is between
#0.05% and 1.5% and the difference between my average price and the 
#lowest sell order on the exchange is at least the buy_trigger %. 
#Also the price must have trailed up buy 0.3% from the #lowest point
#after both strategies were true. Mind that 
#DEFAULT_DCA_A_buy_value_limit = 0 does not set a limit at “0” 
#but disables the limit. In this usecase (RSI) “no limit” has 
#the same effect as a limit of 0 would have.

#Depending how many times DCA has occurred the buy trigger is modified.

DEFAULT_DCA_A_sell_strategy = GAIN
DEFAULT_DCA_A_sell_value = 0.9
#Attempt to sell a coin if we have at least 0.9% profit.

DEFAULT_DCA_A_sell_strategy = GAIN
DEFAULT_DCA_A_sell_value_1 = 0.9
DEFAULT_DCA_A_sell_value_2 = 0.8
DEFAULT_DCA_A_sell_value_3 = 0.75
 
DEFAULT_DCA_B_sell_strategy = HIGHBB
DEFAULT_DCA_B_sell_value = 50

DEFAULT_DCA_trailing_profit = 0.162

#-----------------------------------
# Options
#-----------------------------------
DEFAULT_DCA_min_orderbook_volume_percentage = 100

DEFAULT_DCA_ignore_sell_only_mode = false

DEFAULT_DCA_max_buy_spread = 1.5
DEFAULT_DCA_rebuy_timeout = 10

#-----------------------------------
# Extra Triggers
#-----------------------------------
DEFAULT_DCA_stop_loss_trigger = 0
DEFAULT_DCA_stop_loss_timeout = 0
DEFAULT_DCA_pending_order_wait_time = 0
```

**_!!!THESE ARE PROFIT TRAILER 2.0 SETTINGS BE ADVISED!!!_**

# Indicators 
```
BB_std = 2
BB_candle_period = 300
BB_length = 20

SMA_cross_candles = 2
SMA_candle_period = 300
SMA_fast_length = 12
SMA_slow_length = 24

EMA_cross_candles = 3
EMA_candle_period = 300
EMA_fast_length = 3
EMA_slow_length = 24

RSI_candle_period = 300
RSI_length = 14

STOCH_length = 14

MACD_candle_period = 300
MACD_fast_length = 12
MACD_slow_length = 26
MACD_signal = 9
```
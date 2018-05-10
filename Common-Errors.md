## NOT BUYING SIGNALS

https://github.com/CryptoGnome/Gnome-Alerts/wiki/VPS

## HOW TO FIX TIME SYNC ERROR WHEN TESTING API

http://www.timesynctool.com/

## MAKE SURE NOTIFICATIONS FOR TRADINGVIEW ARE ON

https://support.google.com/chrome/answer/3220216?co=GENIE.Platform%3DDesktop&hl=en

## FIX FOR SINGALS NOT REACHING YOUR EXCHANGE

If you’re dealing with issues where Autoview isn’t sending your alert buys to your exchange, it might be helpful to use the listener function of Autoview in the background of Chrome and close your TradingView tab completely.

To do this, follow these steps:

  * Visit `chrome://extensions/` in your browser
  * Make sure `Developer Mode` is turned on in the top right hand corner of the screen
  * Under AutoView extension, click `background page`
  * Click `Console` on top bar of the background page
  * Close your TradingView tab
  * Refresh the page and make sure `TradingView Listener Initlized` is displayed on the page
  * Make sure your AutoView extension is setup correctly by clicking on it and making sure your Chrome Account shows enabled, your exchange is Connected, and that TradingView says Background

This will allow your alerts setup to utilize the Autoview extension in the background and free up system resource for your machine, as well as use less bandwidth each month.

If there are any issues on the page, such as time sync errors with your exchange, etc, check out the other areas of the Wiki for help or reach out on CryptoGnome’s Discord and we’ll be happy to help!
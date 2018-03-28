# TradingView Full Length Alert Settings
# Open Google Chrome
2. Install https://chrome.google.com/webstore/detail/custom-javascript-for-web/poakhlngfciodnhlhhgnaaelnpjljija?utm_source=chrome-app-launcher-info-dialog
3. Copy the code
4. Go to tradingview.com
5. Click on the chrome extention that you installed (on top right)
6. Paste the code in and save it
7. Refresh tradingview.com

# Open Firefox
2. Install https://addons.mozilla.org/es/firefox/addon/tampermonkey/
3. Copy the code
4. Go to tradingview.com
5. Click on the Firefox extention that you installed (on top right) and click on "Add new script"
6. Paste the code in and save it, close the tab and return to tradingview.com
7. refresh tradingview.com

```// ==UserScript==
// @name         Full Length Alert signal box
// @namespace    http://tampermonkey.net/
// @version      0.1
// @description  Increases the alert signal box to 100% row length.
// @author       sokol815 LTC: LNpicahdGTFpuXNEhTVoUErPb6EEjBdmwg
// @match        https://www.tradingview.com/chart/*
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    var css = `
.tv-alert-dialog__group-item--left, .tv-alert-dialog__group-item--right {
    width: 100% !important;
}
`;

    var head = document.head || document.getElementsByTagName('head')[0], style = document.createElement('style');

    style.type = 'text/css';
    if(style.styleSheet){
        style.styleSheet.cssText = css;
    } else {
        style.appendChild(document.createTextNode(css));
    }
    head.appendChild(style);
})();
```
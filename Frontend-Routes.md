# Frontend Routes
Our components are organized as follows:
* ```Root```
  * ```App```
    * ```NavBar```
    * (main component goes here)
    * ```Footer```

The following routes, defined in App, will render components between NavBar and Footer.

* ```/```(when not logged in)
  * ```Splash```
* ```/``` (when logged in)
  * ```portfolio```
  * ```Watchlist```
  * ```search```
* ```/login```
  * ```SessionForm```
* ```/signup```
  * ```SessionForm```
* ```/users/:userId```
  * ``` ProfileComponent ```
  * ```StockIndex```
    * ```StockIndexItem```
* ```/stocks/:stockId```
  * ```StockShow```
# Backend Routes

## HTML
* ```GET / StaticPagesController#root```
## API Endpoints
### ```users```
* ```POST /api/users``` - sign up
### ```session```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

### ```stocks```
* ```GET /api/stocks``` - returns relevant stocks (filtered by data/params)
* ```GET /api/stocks/:ticker``` - returns stock
### ```orders```
* ```GET /api/orders``` - returns all orders
* ```GET /api/orders/:id``` - return a specific order
* ```POST /api/orders``` - purchase/sell a stock
### ```watches```
* ```GET /api/stocks/:ticker/watches``` - returns watched stocks of current user logged in
* ```POST /api/stocks/:ticker/watches``` - put a stock on current user's watchlist
* ```DELETE /api/stocks/:ticker/watches/:id``` - remove stock from current user's watchlist
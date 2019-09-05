# Backend Routes

## HTML
* ```GET / StaticPagesController#root```
## API Endpoints
### ```users```
* ```GET /api/users``` - returns the user information for the User Search 
* ```POST /api/users``` - sign up
### ```session```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

### ```stocks```
* ```GET /api/stocks``` - returns relevant stocks (filtered by data/params)
* ```GET /api/stocks/:id``` - returns stock
### ```orders```
* ```GET /api/orders``` - returns all orders
* ```GET /api/orders/:id``` - return a specific order
* ```POST /api/orders``` - purchase a stock
* ```DELETE /api/orders/:id``` - sell stock
### ```watches```
* ```GET /api/watches``` - returns watched stocks of current user logged in
* ```POST /api/watches``` - put a stock on current user's watchlist
* ```DELETE /api/watches/:id``` - remove stock from current user's watchlist
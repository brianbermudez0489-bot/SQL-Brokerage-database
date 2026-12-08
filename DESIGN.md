Entities and their attributes in the brokerage database

1: clients
*client_id
*first_name
*last_name
*age
*email

2: accounts
*account_id
*client_id
*cash_balance
*opened_date

3: trades (associative)
*trade_id
*security_id
*account_id
*date
*quantity
*trade_price

4: securities
*security_id
*ticker
*name
*asset_type
*coupon_rate

5: prices
*price_date
*price_id
*security_id
*price
*side
*order_type
*limit_price

6: dividends
*dividend_id
*security_id
*dividend_pershare
*dividend_date

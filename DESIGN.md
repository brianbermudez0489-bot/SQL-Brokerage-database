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

3: trades (associative)
*trade_id
*security_id
*account_id

4: securities
*security_id
*ticker
*company_name

5: prices
*price_id
*security_id
*price

6: dividends
*dividend_id
*security_id
*dividend 

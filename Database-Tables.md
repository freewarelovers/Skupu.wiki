Here we'll list all database tables and their properties / fields.

# Users

Properties:
* [int] id
* [text] name / username
* [image] cover picture
* [text] email

# Coupons

Properties:
* [int] id
* [int] vendor-id
* [text] discount - description of the discounted sum (e.g. $10 or 10% etc)
* [text] code (optional)
* [date] expiration-date (optional)

# Vendors

Properties:
* [int] id
* ...

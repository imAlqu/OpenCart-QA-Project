# OpenCart E-commerce QA Project

Manual and SQL testing of an OpenCart store installed locally, plus a separate API testing practice module on Restful Booker.

## Results

| Area | Tests | Pass | Fail | Blocked |
|---|---|---|---|---|
| Website (Registration, Login, Search, Cart, Checkout) | 74 | 70 | 3 | 1 |
| API (Restful Booker) | 13 | 12 | 1 | 0 |
| Database (SQL) | 5 | 5 | 0 | 0 |
| **Total** | **92** | **87** | **4** | **1** |

## Best bugs

**BUG02: cart and checkout totals are wrong (Major)**
I added up the product rows by hand and compared them with the cart total. Eco Tax was not multiplied by quantity: $2 short with 3 items, $19,998 short with 10,000 items.

![BUG02](Screenshots/BUG02_cart_total.png)

**BUG04: missing first name returns 500 (Major, API practice app)**
A negative test in Postman. I expected 400 Bad Request and got 500 Internal Server Error.

![BUG04](Screenshots/BUG04_missing_firstname.png)

**BUG01: long search keyword breaks the page layout (Minor)**
A boundary test with a very long keyword.

![BUG01](Screenshots/BUG01_long_search.png)

I also rejected one suspected bug (BUG03) after checking the settings: the extra amount was correct tax on shipping.

## Recommendation

The store is not ready for release until BUG02 is fixed and retested.

## Files

- `Test_Plan.md`: scope, approach, environment, entry and exit criteria
- `OpenCart_TestCases.xlsx`: test cases, API tests, SQL tests, bug reports, test summary, RTM
- `Restful_Booker_Tests.json`: Postman collection (13 requests)
- `Screenshots/`: bug and database evidence

## Tools

OpenCart 4.1.0.4, XAMPP (Apache, MySQL), phpMyAdmin, Postman, Excel, Chrome, Windows

# Test Plan: OpenCart E-commerce Store

## 1. Objective
Check that customers can register, log in, find products, manage the cart and place orders correctly, and that the data is saved correctly in the database.

## 2. Scope

**In scope**
- Registration, Login and logout, Search, Cart, Checkout
- Database validation of customers, orders, products and totals
- API practice on Restful Booker (a separate application, not part of OpenCart)

**Out of scope**
- Performance and security testing
- Real payments and email delivery
- Other browsers and mobile devices

## 3. Testing types
- Functional testing
- Negative and boundary value testing
- UI checks
- Database testing with SQL
- API testing

## 4. Approach
Requirements were derived by the tester, as there is no formal specification. Test cases are written per module and run manually. Totals are recalculated by hand. Data saved through the website is checked with SQL queries.

## 5. Environment

| Item | Detail |
|---|---|
| Application | OpenCart 4.1.0.4 on localhost |
| Server and database | XAMPP 8.2.12 (Apache, MySQL) |
| Browser and OS | Chrome on Windows |
| Tools | phpMyAdmin, Postman, Excel |
| API under practice | https://restful-booker.herokuapp.com |

## 6. Test data
Made-up names and example.com email addresses only.

## 7. Entry criteria
- Store installed and homepage opens
- Apache and MySQL running
- Test cases written for the module being tested

## 8. Exit criteria
- All planned tests executed, or marked Blocked with a reason
- All defects logged with severity and priority
- No open High priority defect in the store

## 9. Defect management
Defects are recorded in the Bug Reports sheet with steps, expected and actual results, severity, priority, status and screenshot, and linked to a test case ID.

## 10. Deliverables
Test Plan, test cases, bug reports, SQL tests, API tests and Postman collection, RTM, Test Summary Report.

## 11. Risks
- Local setup may differ from a live store (tax, shipping and payment settings)
- The public API practice site resets its data, so booking IDs and tokens stop working

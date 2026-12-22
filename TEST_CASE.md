# SauceDemo – Manual Test Cases

## Project Information
- Application: SauceDemo
- Tester: Sandiso Thomo
- Environment: iPhone 14 Pro Max, iOS, Safari
- Testing type: Manual functional testing
- Execution status: Not executed for this test run

## TC_001 – Login with valid credentials
- Preconditions: User is logged out.
- Test data: standard_user / secret_sauce
- Steps: Enter valid credentials and select Login.
- Expected result: User is redirected to the products page.

## TC_002 – Login with invalid password
- Preconditions: User is logged out.
- Test data: standard_user / invalid123
- Steps: Enter the valid username and invalid password. Select Login.
- Expected result: An error message is displayed and login is denied.

## TC_003 – Login with empty credentials
- Preconditions: User is on the login page.
- Test data: Username and password empty.
- Steps: Select Login without entering credentials.
- Expected result: A required-field error is displayed.

## TC_004 – Login with a locked account
- Preconditions: User is logged out.
- Test data: locked_out_user / secret_sauce
- Steps: Enter credentials and select Login.
- Expected result: Login is denied and a locked-account error is displayed.

## TC_005 – Login with an empty password
- Preconditions: User is logged out.
- Test data: standard_user / empty password
- Steps: Enter the username, leave the password empty and select Login.
- Expected result: A password-required error is displayed.

## TC_006 – Verify product images
- Preconditions: User is on the products page.
- Test data: Available products.
- Steps: Compare each product image with its name and description.
- Expected result: Product images correspond with their respective products.

## TC_007 – Sort products by ascending price
- Preconditions: User is on the products page.
- Test data: Price (low to high).
- Steps: Open the sorting menu and select Price (low to high).
- Expected result: Products are sorted in ascending price order.

## TC_008 – Add a product to the cart
- Preconditions: User is logged in and the cart is empty.
- Test data: Sauce Labs Backpack.
- Steps: Locate the backpack, select Add to cart and open the cart.
- Expected result: The backpack appears in the cart and the badge displays 1.

## TC_009 – Remove a product from the cart
- Preconditions: User is logged in and the backpack is the only item in the cart.
- Test data: Sauce Labs Backpack.
- Steps: Open the cart and select Remove next to the backpack.
- Expected result: The backpack is removed, the cart is empty and the quantity badge disappears.

## TC_010 – Add multiple products
- Preconditions: User is on the products page and the backpack is the only item in the cart.
- Test data: Sauce Labs Backpack, Sauce Labs Bike Light.
- Steps: Add the Bike Light and open the cart.
- Expected result: Both products appear in the cart and the badge displays 2.

## TC_011 – View product details
- Preconditions: User is on the products page.
- Test data: Sauce Labs Backpack.
- Steps: Select the backpack's name.
- Expected result: The correct product name, image, description and price are displayed.

## TC_012 – Sort products by descending price
- Preconditions: User is on the products page.
- Test data: Price (high to low).
- Steps: Open the sorting menu and select Price (high to low).
- Expected result: Products are sorted in descending price order.

## TC_013 – Sort products alphabetically
- Preconditions: User is on the products page.
- Test data: Name (A to Z).
- Steps: Open the sorting menu and select Name (A to Z).
- Expected result: Products are displayed in alphabetical order.

## TC_014 – Proceed to checkout
- Preconditions: User is logged in with a product in the cart.
- Test data: Sauce Labs Backpack.
- Steps: Open the cart and select Checkout.
- Expected result: The checkout information page is displayed.

## TC_015 – Checkout with valid information
- Preconditions: User is on the checkout information page.
- Test data: Thabo, Dlamini, 4001.
- Steps: Complete all required fields and select Continue.
- Expected result: The checkout overview page is displayed.

## TC_016 – Checkout with an empty first name
- Preconditions: User is on the checkout information page.
- Test data: Empty first name, Dlamini, 4001.
- Steps: Complete all fields except the first name and select Continue.
- Expected result: A first-name-required error is displayed and checkout does not proceed.

## TC_017 – Checkout with an empty last name
- Preconditions: User is on the checkout information page.
- Test data: Thabo, empty last name, 4001.
- Steps: Complete all fields except the last name and select Continue.
- Expected result: A last-name-required error is displayed and checkout does not proceed.

## TC_018 – Verify checkout total
- Preconditions: User is on the checkout overview page with both test products.
- Test data: Sauce Labs Backpack, Sauce Labs Bike Light.
- Steps: Add the individual product prices. Compare the sum with the subtotal. Add the displayed tax and compare with the final total.
- Expected result: The subtotal equals the combined product prices and the final total equals the subtotal plus tax.

## TC_019 – Complete an order
- Preconditions: User is on the checkout overview page with valid information.
- Test data: Sauce Labs Backpack.
- Steps: Select Finish.
- Expected result: An order confirmation message is displayed.

## TC_020 – Logout successfully
- Preconditions: User is logged in.
- Test data: standard_user.
- Steps: Open the navigation menu and select Logout.
- Expected result: User is redirected to the login page.

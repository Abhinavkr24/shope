# Shope — User Journeys

## 1. Guest Customer

Homepage
→ Browse Categories
→ Product Listing
→ Product Details
→ Select Variant
→ Add to Cart
→ Login or Register
→ Checkout

## 2. Registered Customer

Login
→ Browse Products
→ Select Product Variant
→ Add to Cart
→ Select Delivery Address
→ Reserve Inventory
→ Complete Payment
→ Order Confirmation
→ Order History

## 3. Failed Payment

Checkout
→ Inventory Reserved
→ Payment Attempt
→ Payment Failed
→ Retry While Reservation Is Valid
→ Release Inventory on Expiration

## 4. Order Cancellation

Order History
→ Order Details
→ Request Cancellation
→ Validate Eligibility
→ Cancel Order
→ Restore Eligible Inventory
→ Initiate Refund if Required

## 5. Administrator

Admin Login
→ Dashboard
→ Manage Products
→ Manage Inventory
→ Manage Orders
→ Review Refunds

## 6. Exceptional Scenarios

- Product unavailable during checkout.
- Price changed after cart addition.
- Duplicate checkout submission.
- Delayed payment confirmation.
- Duplicate payment webhook.
- Payment succeeds after reservation expiration.
- Database temporarily unavailable.
- Backend crashes during payment processing.
- Redis temporarily unavailable.
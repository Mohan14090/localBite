# LocalBite Testing Plan

Tests should be automated where practical and executed in CI before
deployment. Critical flows require integration coverage before release.

## Authentication Tests

- Customer registration
- Login and logout
- Invalid password
- Role permissions
- Expired and invalid refresh tokens

## Restaurant Tests

- Restaurant registration
- Menu creation
- Menu updates
- Restaurant availability
- Unauthorized restaurant edits

## Ordering Tests

- Add food to cart
- Update quantities
- Remove cart items
- Place orders
- Cancel orders
- Validate order totals
- Prevent concurrent checkout

## Payment Tests

- Cash on Delivery
- Payment success
- Payment failure
- Duplicate payment prevention
- Invalid or replayed payment webhooks

## Delivery Tests

- Rider assignment
- Order pickup
- Delivery confirmation
- Prevent assignment conflicts

## Security Tests

- Unauthorized access
- Invalid API requests
- Input validation
- Sensitive data protection
- SQL injection and XSS prevention
- Rate limiting and brute-force protection

## End-to-End Tests

- Customer to restaurant
- Restaurant to rider
- Rider to customer
- Payment success and failure paths

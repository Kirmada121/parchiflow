# ParchiFlow: payment pilot checklist

The public site does not move money, store financial identifiers, or collect names or medical records. A billing demo user can change only the two sample fees and whether online simulation is shown. Cash remains available. Practice queues expire after a day of inactivity, are scoped per browser, and are isolated from the owner's private demo.

## Before enabling money movement

- The hospital designates a billing administrator, sets approved fees, and completes onboarding for its own merchant account. Choose a provider with hospital approval; do not collect credentials through this demo.
- Secure real staff identities and permissions, tenant isolation, audit logs and dispute handling. Review consent, data minimization, retention, privacy obligations, accessibility, network outages, reconciliation and support with the hospital before any live pilot.
- Start with a gateway’s sandbox and a single outpatient registration counter. Keep pharmacy payments and personal medical data out of the first pilot.

## Provider integration

1. The backend calculates the price from the hospital’s saved fee and freezes it in an internal order. It creates a matching order via the provider API. Keep secret keys on the server.
2. Redirect the patient to the provider’s secure checkout. Treat a successful browser callback as a hint, not proof of payment.
3. Verify the signed callback and webhook on the server. Check the hospital account, order ID, amount, currency and final captured status. Process duplicate webhook deliveries idempotently; an order can join the doctor queue only once. For payment delays, show 'verification pending' rather than asking the patient to immediately pay again.
4. For pharmacy, keep payment status separate from medicine readiness. Paid does not mean ready, and cash is recorded by staff when handed over.
5. Test successful, failed, cancelled and delayed checkout, duplicate notifications, refunds, failed return to the site and a cash fallback before going live.

Official reference: [Razorpay Standard Web Checkout](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/integration-steps/) and [webhook validation](https://razorpay.com/docs/webhooks/validate-test/). These references are not a commitment to a payment provider.

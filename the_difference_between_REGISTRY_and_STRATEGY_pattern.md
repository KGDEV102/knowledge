1. Strategy Pattern

Your understanding:

One interface → many implementations → choose the implementation you need.

2. Registry Pattern

Your understanding:

It has a list/map of implementations and retrieves the correct one by name.

Strategy Pattern

"How do I design different behaviors?"

Example:

PaymentStrategy

     |
 ----------------
 |              |
Card          Paypal

It focuses on polymorphism.

Registry Pattern

"How do I find the correct behavior?"

Example:

Registry

{
 CARD   → CardPayment
 PAYPAL → PaypalPayment
}

It focuses on lookup.
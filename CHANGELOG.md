# Changelog

## [1.0.0]

### Added

- Initial public release of campaign and donation domain models, application services, and ports.
- Donation lifecycle from `created` through payment-backed `pending`, `succeeded`, `rejected`, and `refunded`.
- Idempotent checkout with provider payment ID association, lookup, and payment-result validation.
- Events for donation creation, pending payment, and subsequent state changes.
- Read models and query APIs for campaigns and donations.

[1.0.0]: https://github.com/fundrik/core/releases/tag/v1.0.0

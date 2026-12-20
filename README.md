# HTTP

Lightweight HTTP request and response abstraction with built-in test doubles.

## Upgrading to 2.0

Implementations of `HttpResponse` must expose `public function responseCode(): int`.
Return the status sent by `send()` without sending headers or reading the body.
Subclasses of `AbstractHttpResponse` already implement this contract.

## License

Copyright (c) 2025-2026, Stefan Priebsch <stefan@priebsch.de>

This project is licensed under the [BSD 3-Clause License](LICENSE).

# Cohere response limits

The native transport validates the timeout before sending a request, forwards the Kujo runtime's 8 MiB response limit, and checks injected response bodies before JSON decoding. Valid replies retain the existing output shape. The AI SDK driver also bounds the total UTF-8 bytes of an event stream before joining chunks or decoding a buffered body.

The deterministic offline release gate passed before and after. The native and driver suites increased from 7 and 5 passing tests to 8 and 6, using the AI SDK revision pinned in the package manifest. No live provider credentials were required.

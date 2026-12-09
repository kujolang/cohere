# Server-sent event framing performance

Starting revision `dffdf4d55928340572ed9e6cfee18b848e5a44e9`.

The parser extracts the data from ordinary single-line events directly. Multiline blocks still use the line-by-line parser, and streams with carriage returns still get newline normalization.

Seven alternating runs on Intel macOS with Kujo 1.10.0 parsed 6,000 synthetic UTF-8 events. Median time fell from 287.82 ms to 244.14 ms (15.2%). Both versions produced the same events and handled multiline CRLF input, empty data, comments and malformed data equivalently.

The credential-free release gate, `bash scripts/release_quality_gate.sh`, passed before and after the change with the same AI SDK source checkout.

# Server-sent event framing performance

Starting revision `170e511e3dcba976979bc0597611a8d5cff871d3`.

The parser extracts the data from ordinary single-line events directly. Multiline blocks still use the line-by-line parser, and streams with carriage returns still get newline normalization.

Seven alternating runs on Intel macOS with Kujo 1.10.0 parsed 6,000 synthetic UTF-8 events. Median time fell from 227.43 ms to 180.70 ms (20.5%). Both versions produced the same events and handled multiline CRLF input, empty data, comments and malformed data equivalently.

The credential-free release gate, `bash scripts/release_quality_gate.sh`, passed before and after the change with the same AI SDK source checkout.

# PASETO Test Vectors

See [this repository](https://github.com/paseto-standard/paseto-spec)
for the PASETO specification.

This repository contains the JSON-encoded test vectors for the various
PASETO token formats, as well as for optional PASETO extensions.

You may not need every attribute within a given test. We erred on the
side of over-specifying, rather than under-specifying.

## PASETO Test Vector Requirements

When `expect-fail` is `false`, decryption or signature verification **MUST**
return the exact UTF-8 bytes of the vector's `payload` string. These bytes
encode a JSON object with unique member names. The smallest valid claims
payload is `{}`.

When `expect-fail` is `true`, processing the token **MUST** fail. In these
cases, `"payload": null` means there is no expected plaintext.

When the keys are provided in multiple formats (raw binary OR PEM),
implementors **MAY** select which test vector is easier to work with.

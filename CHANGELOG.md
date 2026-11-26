Changelog
=========

Unreleased
----------

### Other

- The tests run on Node.js 6 (ECB used a null IV, which Node 6
  refuses) and on OpenSSL 3 (Node.js 17 and later), where the
  comparison with OpenSSL's Blowfish is skipped unless the legacy
  provider is enabled (node --openssl-legacy-provider).
- More tests: the key schedule with a salt as bcrypt uses it,
  against a hash from Python's bcrypt module; CFB and OFB with a
  partial block; refusal of partial blocks in ECB and CBC, bad IVs
  and bad keys.

1.0.0
-----

Published 2022-01-25. Earlier versions are not covered here; see the git
history.

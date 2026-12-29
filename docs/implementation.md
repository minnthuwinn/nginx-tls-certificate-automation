# Implementation decisions

## Production API integrations

I tested the Namecheap API and ZeroSSL API and use both in production for certificate automation. The following sequence describes the documented Namecheap run.

## Separate issuance from installation

The preparation work included Namecheap API checks, a certificate signing request, DNS validation and reissue. I reused the existing key for this change. The deployment step consumed the prepared certificate. Retrying a failed reachability check did not require another reissue, DNS change or key rotation.

## Check the probe before changing the server

One server passed its precheck while another timed out. I compared the failing loopback path with the server’s service address. HTTPS responded on the service address. That result established a usable path for testing and left the exact cause of the loopback timeout open.

## Keep changes local to one target at a time

The worker backed up existing files before installation. A successful configuration test allowed a graceful reload. A fresh TLS connection then provided the certificate actually served by that target. I used the expected fingerprint as the comparison value across all three servers.

The backup provided a recovery option. The successful run did not exercise restoration. A future recovery test should verify both restoration of the previous files and the fingerprint served after reload.

[Back to README](../README.md)

# IP-011 · Automated TLS certificate deployment across three NGINX load balancers

**Production infrastructure · Python · NGINX · TLS · Namecheap API · ZeroSSL API**

I tested both the Namecheap and ZeroSSL APIs and use both in production for TLS certificate automation.

## Recorded Namecheap rollout

After DNS validation and certificate reissue through Namecheap, I used a Python workflow to deploy a reissued certificate to three production NGINX load balancers. After each graceful reload, I checked the certificate presented by that server. **All three live fingerprints matched the expected certificate in one operator-triggered run.**

## Why check each server?

A successful handshake through a shared endpoint can reach just one load balancer. I needed to know whether every server had loaded the new certificate. I also needed a reliable way to reach each TLS listener before changing files.

## The check that stopped the rollout

A precheck timed out on one server. The same server answered HTTPS on its service address while the loopback probe timed out. That difference narrowed the investigation to the probe path. I kept the rollout blocked until the targets could be rechecked.

## Deployment architecture

The diagram shows the recorded Namecheap deployment. Server labels are synthetic.

```mermaid
flowchart TD
    C["Namecheap reissued certificate"] --> W["Python deployment worker"]
    W --> P{"All targets pass prechecks?"}
    P -->|No| H["Stop and check the TLS probe path"]
    P -->|Yes| S["Process one server at a time"]
    S --> A["NGINX A"]
    S --> B["NGINX B"]
    S --> D["NGINX C"]
    A --> V["Compare each live TLS fingerprint with the expected value"]
    B --> V
    D --> V
```

## How I deployed the change

1. Checked the certificate request, key and certificate for consistency. Kept issuance and DNS changes outside the deployment run.
2. Rechecked all targets before installation.
3. Backed up the existing files and installed the certificate on one server.
4. Ran `nginx -t`, gracefully reloaded NGINX and checked the certificate served over TLS.
5. Repeated the procedure for the remaining servers and reviewed the final worker state.

## Result and scope

All three servers passed configuration checks and live verification. The worker returned to idle without invoking rollback. Two notification retries remained queued.

The deployment records cover one operator-triggered Namecheap run. ZeroSSL production use is based on my operational experience. The three-server result applies only to the recorded Namecheap run.

[Implementation decisions](docs/implementation.md) · [Validation and evidence limits](docs/validation.md)

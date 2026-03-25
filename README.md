# Free DNS Lookup Toolkit 🔍

> DNS lookups, WHOIS, and domain analysis using free APIs. No API key required.

## Features

```python
import requests

# DNS over HTTPS (Cloudflare)
def dns_lookup(domain, record_type='A'):
    resp = requests.get('https://cloudflare-dns.com/dns-query', params={
        'name': domain, 'type': record_type
    }, headers={'Accept': 'application/dns-json'})
    answers = resp.json().get('Answer', [])
    for a in answers:
        print(f"  {a['name']} → {a['data']} (TTL: {a['TTL']})")
    return answers

# Examples
print("A records:")
dns_lookup('google.com', 'A')
print("\nMX records:")
dns_lookup('google.com', 'MX')
print("\nTXT records:")
dns_lookup('google.com', 'TXT')
print("\nNS records:")
dns_lookup('google.com', 'NS')
```

## WHOIS Lookup

```python
def whois_lookup(domain):
    # Using free WHOIS API
    resp = requests.get(f'https://whois.freeaitools.dev/?domain={domain}')
    return resp.json()
```

## SSL Certificate Check

```python
def check_ssl(domain):
    resp = requests.get(f'https://crt.sh/?q={domain}&output=json')
    certs = resp.json()[:5]
    for c in certs:
        print(f"  Issuer: {c.get('issuer_name', '')[:50]}")
        print(f"  Valid: {c.get('not_before')} to {c.get('not_after')}")
    return certs
```

## Use Cases

- **DevOps**: Verify DNS propagation
- **Security**: Check domain reputation and certificates
- **SEO**: Analyze competitor DNS configuration
- **Debugging**: Troubleshoot email delivery (MX records)

## Part of [Research API Suite](https://github.com/spinov001-art/awesome-free-research-apis)

MIT — [Aleksej Spinov](https://github.com/spinov001-art)

# Private DNS

## What DNS does

The Domain Name System (DNS) translates domain names, such as `example.com`, into IP addresses. A DNS resolver receives those queries and returns the corresponding records.

## Encrypted DNS options

Examples of providers that offer encrypted DNS services include:

- **AdGuard DNS** — offers filtering-oriented and non-filtering resolver options.
- **Cloudflare DNS** — offers public DNS resolvers, including encrypted DNS support.

Check each provider's current documentation for resolver hostnames, filtering behavior, retention policy, and supported protocols. Provider features and policies can change.

## Android Private DNS

On Android versions that support Private DNS:

1. Open **Settings**.
2. Find **Network & internet** or the device manufacturer's equivalent.
3. Open **Private DNS**.
4. Choose the provider-hostname option.
5. Enter the exact hostname published by your chosen provider and save.

Menu names vary by Android version and device. Do not enter an IP address in the provider-hostname field.

## What encrypted DNS does not do

- It does not hide your public IP address from websites.
- It does not encrypt all traffic from your device.
- It does not prevent tracking through cookies, browser fingerprinting, account sign-ins, or apps.
- The resolver can still process the DNS queries it receives.

A VPN and encrypted DNS solve different problems. Avoid assuming that combining tools guarantees anonymity.

## References

Use the provider's official setup documentation for current hostnames and configuration details.

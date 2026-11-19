---
title: Release Notes
heading: Release Notes
eyebrow: DNS Security
lead: Updates for DNS Security Lite and DNS Security Pro on iPhone, iPad and Mac.
---

## Version 3.9.6

- On Mac, the app now refreshes DNS status after you enable it in System Settings.
- Improved layout on iPad and iPhone Duo.
- Stability fixes.

## Version 3.9.5

- A new step-by-step guide helps you enable DNS Security in Settings on first launch.
- Choose the app language from iOS per-app language settings.
- DNS Security Lite shows the Pro upgrade where Pro features appear.
- About is reorganized into sections, with related apps on iPhone and iPad.

## Version 3.9.0

- Redesigned Config on iPad: a sidebar with each page opening beside it.
- DNS Speed Test (Pro): new "Pause Between Queries" option for servers that rate-limit rapid requests.
- You now get an alert if a setting fails to save.

## Version 3.8.5

### DNS Speed Test for Pro

- Compare up to 4 DNS profiles at once, built-in or your own.
- Test with your own list of up to 10 domains. Each domain is queried 3 times per server.
- Results are ranked fastest first, with bars that make the differences easy to see.
- Expand any server to see the best, median, and worst time for each domain.
- Queries slower than 2 seconds count as failed, so one slow server doesn't hold up the test.

Also in this version: custom DoH profiles for servers that require HTTP/2, such as Quad9, now pass the connection check when you add them.

## Version 3.8.0

- Wide layout support for iPhone Duo, with unified margins on larger screens.

## Version 3.7.0

### Network Exceptions for Pro

- Let selected domains, such as a company intranet, use the network's DNS instead of encrypted DNS.
- Optionally pause encrypted DNS when a URL you choose responds with HTTP 200 after a network change.

Network Exceptions are saved on each device. They are included with DNS Security Pro and available in DNS Security Lite after the Pro in-app upgrade.

The URL is checked when the network changes. A successful manual URL test does not confirm that the system has paused encrypted DNS.

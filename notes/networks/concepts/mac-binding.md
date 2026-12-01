# IP-MAC Binding

IP-MAC binding is a network control that associates a specific IP address with a
specific MAC address. It's used on switches, routers, and wireless networks to stop stop
address spoofing and keep a host tied to a specific interface on a segment.

## What is a Network Control

A network control is a safeguard; any mechanism, rule, or practice that reduces a
specific risk to a network is called a **network control** (the word comes from security
and compliance ISO 27001). So a control is usually grouped by what it does about the
risk:

| Type       | Job                               | Example                              |
| ---------- | --------------------------------- | ------------------------------------ |
| Preventive | Stop the bad thing from happening | Firewall rule, IP-MAC binding        |
| Detective  | Notice something has happened     | IDS alert, log monitoring            |
| Corrective | Limit damage and recovery         | Isolating a host, restoring a config |

They also differ in form -> **technical (a switch feature)**, **administrative ( a
policy)**, or **physical (a locked server room)**.

## What Threat Does IP-MAC binding Prevent

IP-MAC binding is a preventive, technical network control. A control only makes sense
next to the threat it addresses. What threat does IP-MAC binding remove? **IP spoofing**
is the answer. Read about [IP spoofing](../security/attacks/ip-spoofing.md).

## What IP-MAC Binding Does

IP-MAC binding is a layer two to layer three control that pins a device's network
address pair to one expected combination. The association helps a switch, router, or
wireless system recognize when a host is trying to use a different address identity on
the same segment and block the mismatch before it spreads. This is about making the
local network more deterministic.

## IP-MAC binding - a Single Piece of a Secure Architecture

Administrators usually apply IP-MAC binding where they can maintain an accurate map of
expected endpoints. This control is often paired with other controls such as switch port
security, DHCP snooping, static address reservations, and wireless access policies.
IP-MAC biding is one layer in broader edge=hardening strategy rather than a standalone
answer to spoofing.

> ⚠️ IP-MAC binding becomes harder to manage when used in environments that frequent and
> legitimate address changes are part of normal operations. So it it's more suitable for
> the relatively static environments.

## Practitioner Guidance

- Use IP-MAC binding where the endpoint population is stable enough for the map to stay
  current, and review it whenever device replacement, mobility, virtualization, or
  address reassignment becomes routine.
- Someone should own the mapping.
- IP-MAC binding is most effective as an edge control in a well-managed, low-churn
  network, not a substitute for broader host, switch, and address-management hygiene.

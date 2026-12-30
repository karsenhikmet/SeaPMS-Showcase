[![SeaPMS · One front desk for multiple hotels](assets/kapak.jpg)](https://www.hikmetkarsen.com/en/projects/seapms)

[Türkçe](README.md)　·　[Engineering notes ↗](https://www.hikmetkarsen.com/en/projects/seapms)　·　[Hikmet Karsen](https://github.com/karsenhikmet)

# One front desk for multiple hotels

SeaPMS manages room categories, nightly rates, guests and reservations. Staff access is scoped to the hotels they are authorized to manage.

**PostgreSQL · React · TypeScript**

## What if two receptionists assign room 204 at once?

Availability in a room category and availability of a particular room are separate checks. Two receptionists can see the same vacant room on screen. PostgreSQL rejects a second assignment for overlapping nights when it is saved.

## System design

```mermaid
flowchart TD
    A["Front desk"] --> B["Permission check"] --> C[("PostgreSQL")]
    C --> D["Room type capacity"]
    C --> E["Room and date conflicts"]
```

| Concurrent requests | Expected outcome |
| --- | --- |
| 50 assignments for the same room and nights | 1 accepted, 49 rejected |
| 50 bookings for 3 remaining rooms | 3 accepted, 47 rejected |

## Project status

Room setup, child pricing, guest records and reservations are implemented. Check-in, checkout, guest accounts and day closing are under review. A hotel pilot is planned.

*This repository documents the design. The application source is private.*

---

Other projects　·　[Ord](https://github.com/karsenhikmet/Ord-Showcase/blob/main/README.en.md) · [Okul Giriş](https://github.com/karsenhikmet/School-Access-Showcase/blob/main/README.en.md)　·　[Contact](mailto:hikmet@hikmetkarsen.com)

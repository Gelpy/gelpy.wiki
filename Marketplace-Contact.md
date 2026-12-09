# Contact reveal

Each party sees the other's verified phone and email only after the Gelper confirms the Gelp.

> **Status**
>
> In production. The marketplace code shipped with release 0.6.0 (2026-11-28), and the marketplace has been reachable since 2026-12-08, when the team set the marketplace mode to `on`. Gelpy is in pre-launch: sign-up is by invitation only.

## For users

- In a confirmed Gelp, the app shows the other party's name, phone, and email, with «Llamar» and «Escribir correo».
- From the closing on, only the name and the district remain.

## For developers

| Booking state | `GET /api/v1/bookings/:id/contact` |
|---------------|-------------------------------------|
| `confirmed` | The name, the verified phone, and the verified email |
| `pending`, `rejected`, or `cancelled` | 403 `CONTACT_NOT_AVAILABLE` |
| A third party asks | 404 |

- Each reveal is audited, without the phone or the email.
- The app never caches the contact.
- An unverified email is never shown.
- Phones, emails, and addresses are never public.

## Related pages

- [Bookings](Marketplace-Bookings)
- [QR closing](Marketplace-Qr-Closing)
- [Security overview](Security-Overview)

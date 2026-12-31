# Paper Plane

Mail draft and outbox workflow in native Blood.

## Implemented

Draft creation, header control-character rejection, one-time queue transition, accepted or review outcomes; ambiguous delivery never auto-resends.

## Verify

Blood 0.0.27 (b574eb11):

```sh
blood check
blood lint
blood test --engine vm
```

Three executable VM tests exercise the application-specific API.

## Limits

No SMTP, IMAP, MIME formatting, actual sending, email server or login. The host is responsible for proper address validation, serialization, authentication and consent before transmitting.

Pre-alpha development library. [Ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md). MIT software license.

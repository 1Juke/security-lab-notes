# The CIA Triad

**TryHackMe - Pre Security** · Attacks and Defenses

The three core goals that every security control aims to protect. Almost any security
decision can be mapped back to one or more of these.

## Confidentiality
- Only authorised people can access the data.
- Protected by: encryption, access control, authentication, least privilege.
- Broken by: data breaches, eavesdropping/sniffing, weak or shared passwords.

## Integrity
- Data stays accurate and isn't changed without authorisation.
- Protected by: hashing/checksums, digital signatures, access control, backups.
- Broken by: tampering, man-in-the-middle modification, unauthorised edits.

## Availability
- Systems and data are accessible when they're needed.
- Protected by: redundancy, backups, failover, DDoS protection, patching.
- Broken by: DoS/DDoS attacks, hardware failure, ransomware.

## Takeaways
- C, I, A is the lens for evaluating any system or control.
- Controls often support more than one goal (e.g. backups help both integrity and
  availability), and attacks are often described by which goal they break.

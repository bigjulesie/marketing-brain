---
kind: skill
department: distribution
---
# Skill: schedule and publish

1. Only approved variants are scheduled. The approval must match the variant's current content hash.
2. A video must be attached.
3. Immediately before each send, check the global pause and the brand pause.
4. Build the idempotency key from variant id, platform and content hash. If a publication with that key exists, do not send.
5. Send through the Publisher adapter only.
6. Record the result. Alert Slack with the live link, or with the error.
7. A failed send may be retried at most twice, and every failure is alerted.

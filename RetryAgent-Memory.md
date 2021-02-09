RetryAgent that only stores messages in RAM.
If Idlemail is shut down while this RetryAgent has mails in queue, the mails will most definitely be lost.

## Configuration parameters
| Property | Description                                                                     |
|----------|---------------------------------------------------------------------------------|
| `delay`  | Amount of seconds to wait until submitting the mail for a re-attempted sending. |
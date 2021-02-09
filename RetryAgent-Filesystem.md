RetryAgent that is an extension of the Memory agent.
This agent stores mail in RAM, but also stores them in a designated (configured) folder in the filesystem.
If Idlemail is restarted, this RetryAgent will restore the previous queue from the filesystm folder.

## Configuration parameters
| Property | Description                                                                                                       |
|----------|-------------------------------------------------------------------------------------------------------------------|
| `delay`  | Amount of seconds to wait until submitting the mail for a re-attempted sending.                                   |
| `path`   | Path to a folder in the filesystem, where this RetryAgent will save mails to and restore them from when starting. |
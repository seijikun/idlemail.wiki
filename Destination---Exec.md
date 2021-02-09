This destination uses a binary on the local filesystem to deliver the mail. One instance of the binary is spawned for each mail. The mail is piped into the stdin stream of the spawned binary.
The child process inherits the environment variables of idlemail.
Additionally to that, idlemail sets some custom environment variables with information about the mail:

## Special Environment Variables
These environment variables will be set by Idlemail, for the environment with which the configured executable will be started.

- `IDLEMAIL_SOURCE`: Set to the configured name of the source, from which the mail came
- `IDLEMAIL_DESTINATION`: Name of the destination for which the binary is executed. This e.g. allows re-using the same executable for multiple destinations, even if some specific logic is required per destination.

## Configuration parameters
| Property          | Description                                                                                                                                               |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `executable`      | Path to the executable to spawn for each mail                                                                                                             |
| \[`arguments`\]   | Optional string array of arguments to pass to the exectuable                                                                                              |
| \[`environment`\] | Optional Hashmap (json object) of environment variables that should be set additionally to, or overwrite variables inherited from idlemail's environment. |
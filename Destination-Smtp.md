This destination uses the SMTP protocoll to deliver retrieved mails.
Bear in mind, that you will most probably have to use authenticated SMTP, to be able to deliver a mail, which was originally sent from *a* to *b*, into a destination account *c*.

## Configuration parameters
| Property     | Description                                                                                                                                      |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `server`     | Address of the IMAP server to use (domain or IP).                                                                                                |
| `port`       | Port of the IMAP server to use.                                                                                                                  |
| `recipient`  | Mail address to deliver the mails to on the destination server. Most often the same as the mail address of the user that is used for connecting. |
| `encryption` | Connection encryption method (See Encryption)                                                                                                    |
| `auth`       | Authentification method (See Auth)                                                                                                               |
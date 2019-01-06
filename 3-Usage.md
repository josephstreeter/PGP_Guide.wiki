## When should I sign? When should I encrypt?
It is unnecessary to sign and encrypt every outgoing email. Well, then: when should you sign? And when should you encrypt? And when should you do nothing?

You have three rational choices when you are sending a message:

### Do nothing. 
If the contents of the message are public (non-confidential), and the recipient does not care whether you or an impostor sent the message, then do nothing. You can send the message as you've sent messages your whole life: in plain text.

### Sign, but don't encrypt
If the contents of the email are public (non-confidential), but the recipient wants assurance that you -- not an impostor -- actually sent the message, then you should sign but not encrypt. Simply follow the tutorial above, skipping over the encryption and decryption steps.

### Encrypt, but don't sign
If the content of the message is confidential, but you and the recipient are not concerned with assurance that the message came from who it says it came from. 

### Sign and Encrypt
If the content of the message is confidential, sign and encrypt. It may not matter to you whether the recipient wants the additional assurance that you sent the message or not. Some will always choose to sign messages even when encrypted.

For most messages that are sent security is just not necessary. The remaining messages can be encrypted or signed and encrypted. The confidential information could include bank numbers, social security numbers, credit card numbers, etc. The definition of confidential information is up to you, but its probably safer to sign and encrypt unnecessarily than allow sensitive information to be discovered and used against you. Signing without encryption is probably the least used method, but it is available.

## PGP MIME attachments and the Mail.app PGP plugin
It is possible to use PGP to send encrypted attachments (e.g. PGP MIME type), instead of using plain text (e.g. PGP INLINE).
* Attachments are a pain in the ass.
* People who use mail plugins for encryption have no idea how they work; the result is a false sense of security.
* Inline text works places where attachments don't (the shell, Facebook, iMessage, etc.).

Conversely, some PGP n00bs want to know why I don't recommend using a PGP plugin for their email client (i.e., the Mail.app PGP plugin).
Here's why:
* The majority of people who have sent me MIME test emails using the Mail.app plugins sent undecryptable messages, because they have no idea what they're doing or how it works.
* When a plugin generates an attachment and sends it before you can see what is going on, you have no idea what is happening or if it is working.
* Lots of applications and email clients do not have PGP built in, so you need inline anyway.

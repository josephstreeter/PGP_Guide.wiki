## Terms
PGP allows us to perform one or more of the following tasks; encrypt, decrypt, sign, or verify. This section will describe each of these tasks. It is important to understand how the pubic and private keys are used and by whom for each of these tasks. 

### Keypair
<Keypairs>

### Encrypt
Encrypt takes the recipient's public key and scrambles a message. This scrambled text is only able to be unscrambled by the recipient’s private key. The sender always encrypts with the recipient’s public key.

### Decrypt
Decrypt takes a message that has been encrypted using the recipient’s public key and descrambles it using the recipient’s private key and the passphrase associated with that private key. The recipient always decrypts with the recipient’s private key.

### Signing
Signing a message authenticates the author the message and provides cryptographic integrity. In other words, it ensures that the message was authored by the owner of the keypair that it was signed with and that it was not tampered with in transit. The sender always signs a message with the sender’s private key and the passphrase associated with it.

### Verifying
Verifying a message is the process of analyzing a signed message, to determine if the signing is true.
Signing and verifying can be thought of as opposites.

Note: Signing a message does not obscure the contents of the message; it only authenticates the sender and verifies that the message hasn’t been altered. However, an encrypted message can also be signed by the author. 

## Putting it all together

The sender of the message retrieves the recipient’s public key. The public key could be provided to the sender via email, copied off the recipient’s web page by the sender, or some other method. The point is that the public key is “public” so that the sender has access to it. 

The sender composes the message and uses the recipient’s public key to encrypt the text. 
The sender then copies the encrypted text and pastes it into an email, SMS, Facebook, chat, etc. and sends it. It’s important to note that only the encrypted text is secured. The sender and recipient’s email addresses, subject, and other header information can be read in plain text. 

Upon receiving the message, the recipient uses his own private key and password to decrypt the message. This is what makes the private key so important. Only someone with the private key and password, that is from the same key pair as the public key used to perform the encryption, can decrypt the message. 

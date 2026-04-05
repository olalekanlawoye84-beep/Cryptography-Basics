Symmetric Encryption AES-256-CBC
Bash: openssl enc -aes-256-cbc -salt -pbkdf2 -in message.txt -out encrypted.bin
-aes-256-cbc
-salt
-pbkdf2
Decrypt the File
To get your data back, use the -d flag
Bash: openssl enc -aes-256-cbc -d -pbkdf2 -in encrypted.bin -out decrypted.txt
Asymmetric Encryption (RSA)
Asymmetric encryption uses a Key Pair: a Public Key (to encrypt) and a Private Key (to decrypt)
Generate a 2048-bit private key
Bash: openssl genrsa -out private_key.pem 2048
Then, extract the public key from it:
Bash: openssl rsa -in private_key.pem -pubout -out public_key.pem
Encrypt with Public Key:
Bash:openssl pkeyutl -encrypt -inkey public_key.pem -pubin -in message.txt -out rsa_encrypted.bin
Decrypt with Private Key
Bash: openssl pkeyutl -decrypt -inkey private_key.pem -in rsa_encrypted.bin -out rsa_decrypted.txt

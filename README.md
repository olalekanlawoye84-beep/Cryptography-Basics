
#!/bin/bash

# --- Setup ---
echo "Creating sample message..."
echo "This is a secret message for the OpenSSL task." > message.txt

# --- 1. Symmetric Encryption (AES-256-CBC) ---
echo "Starting Symmetric Encryption (AES)..."
# We use -pass pass:yourpassword to automate the password input
openssl enc -aes-256-cbc -salt -pbkdf2 -in message.txt -out symmetric_encrypted.bin -pass pass:SuperSecret123
echo "Symmetric encryption complete: symmetric_encrypted.bin"

# --- 2. Asymmetric Encryption (RSA) ---
echo "Starting Asymmetric Encryption (RSA)..."

# Generate 2048-bit Private Key
openssl genrsa -out private_key.pem 2048

# Extract Public Key
openssl rsa -in private_key.pem -pubout -out public_key.pem

# Encrypt using the Public Key
openssl pkeyutl -encrypt -inkey public_key.pem -pubin -in message.txt -out asymmetric_encrypted.bin
echo "Asymmetric encryption complete: asymmetric_encrypted.bin"

# --- 3. Decryption Verification ---
echo "Verifying decryptions..."

# Symmetric Decrypt
openssl enc -aes-256-cbc -d -pbkdf2 -in symmetric_encrypted.bin -out symmetric_decrypted.txt -pass pass:SuperSecret123

# Asymmetric Decrypt
openssl pkeyutl -decrypt -inkey private_key.pem -in asymmetric_encrypted.bin -out asymmetric_decrypted.txt

echo "Verification complete. Check 'symmetric_decrypted.txt' and 'asymmetric_decrypted.txt'."

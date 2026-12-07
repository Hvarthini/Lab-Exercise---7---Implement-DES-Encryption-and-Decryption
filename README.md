# Lab-Exercise---7---Implement-DES-Encryption-and-Decryption
# Aim 
To use the Data Encryption Standard (DES) algorithm for a practical application, such as securing sensitive data transmission in financial transactions.
# Procedure 
1. DES is based on a symmetric key encryption technique that encrypts data in 64-bit blocks.
2. DES uses a Feistel network structure with 16 rounds of processing for encryption.
3. DES has a 64-bit key, but only 56 bits are used for encryption (the remaining 8 bits are for parity).
4. DES applies initial and final permutations along with 16 rounds of substitution and permutation transformations to produce ciphertext.

# Program 
```
from Crypto.Cipher import DES
from Crypto.Util.Padding import pad, unpad

key = b'12345678'  
cipher = DES.new(key, DES.MODE_ECB)

text = b"HelloDES!"  

padded_text = pad(text, 8)

encrypted = cipher.encrypt(padded_text)

decrypted_padded = cipher.decrypt(encrypted)
decrypted = unpad(decrypted_padded, 8)

print("Original:", text)
print("Encrypted:", encrypted)
print("Decrypted:", decrypted)
```
# Output

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/b8343d53-66af-4ab8-8bdc-54110e529cd2" />
<img width="1917" height="801" alt="image" src="https://github.com/user-attachments/assets/1dda0314-8014-40cf-8b16-396d46c7a79a" />

# Result
The DES Encryption and Decryption program is executed successfully.

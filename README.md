# Lab-Exercise-13---Message-Authentication-Code-MAC-
# AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)
# ALGORITHM:
1.Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2.Initialization: Choose a cryptographic hash function ( H ) (e.g., SHA-256) and a secret key ( K). o The message ( M ) to be authenticated is input along with the secret key ( K )

3.MAC Generation: Compute the MAC by applying the hash function to the combination of the message ( M ) and the secret key ( K ): [ \text{MAC}(M, K) = H(K Il M) ] where ( Il ) denotes concatenation of ( K ) and ( M ).

4.Verification: The recipient, who knows the secret key ( K computes the MAC using the received message ( M ) and the same hash function.

The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged. Security: The security of the MAC relies on the secret key ( K ) and the strength of the hash function ( H ), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.
# PROGRAM:
```
import hmac
import hashlib
key = b"secretkey"
message = b"Hello Students"
mac = hmac.new(key, message, hashlib.sha256)
print("Original Message:", message.decode())
print("Secret Key:", key.decode())
print("Message Authentication Code:", mac.hexdigest())
received_mac = mac.hexdigest()
if hmac.compare_digest(mac.hexdigest(), received_mac):
    print("Message is Authentic")
else:
    print("Message is Not Authentic")
```
# OUTPUT:

<img width="807" height="110" alt="image" src="https://github.com/user-attachments/assets/486ba26f-d512-4f5e-acf4-21b7e941e5c5" />

# RESULT:
The program is executed successfully.

A real-time chat app where messages are encrypted on the phone. Supabase only ever stores scrambled text, so even the server owner cannot read it.


Test
Create two accounts (use two phones, or one phone and one emulator).
Open each other's chat and send messages.
In Supabase Table Editor -> messages, you will see only unreadable ciphertext, never the real text.
How the encryption works
On first login, the phone makes a key pair (X25519). The private key stays in secure storage on the phone. The public key is saved in the profiles table.
To chat, the phone combines my private key with the other person's public key. Both people get the same shared secret.
The shared secret becomes an AES-256 key (HKDF).
Each message is encrypted with AES-256-GCM and a new random nonce. GCM also detects if anyone changed the message.
Only ciphertext, nonce and mac go to Supabase.

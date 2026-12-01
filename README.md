A real-time chat app where messages are encrypted on the phone. Supabase only ever stores scrambled text, so even the server owner cannot read it.

Setup
Supabase
Create a project at supabase.com.
Open SQL Editor, paste everything from supabase/schema.sql, and run it.
For easy testing, go to Authentication -> Providers -> Email and turn off "Confirm email".
Go to Project Settings -> API and copy the Project URL and the anon key.
Flutter
Run flutter create e2ee_chat.
Delete the new lib/ folder and the test/ folder.
Copy this lib/ folder and pubspec.yaml into the new project (replace the existing ones).
Open lib/main.dart and paste your URL and anon key.
Run flutter pub get, then flutter run.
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

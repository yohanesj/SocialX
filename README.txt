SOCIALX STARTER

Files:
- index.html: SocialX starter website with email/password sign-up, login, and text posts.
- firestore.rules: Firestore security rules for the /posts collection.

Firebase setup already completed by you:
- Authentication: Email/Password enabled
- Firestore: database created

IMPORTANT NEXT STEPS
1. In Firebase Console > Firestore Database > Rules, confirm the published rules match firestore.rules in this folder. If they differ, replace and Publish.
2. In Firebase Console > Authentication > Settings > Authorized domains, add the domain where you host this site.
3. Host index.html on an HTTPS static host (for example Firebase Hosting). Do not simply open the file from your phone's file manager; browser module imports may not work from file://.
4. Test account creation and posting.

SECURITY NOTES
- Firebase web config is client-side configuration, not a password or service-account private key.
- Never share account passwords, private keys, or service-account JSON.
- This is an early starter, not ready for public launch. It has no image/video uploads, comments, likes, reporting, blocking, moderation, abuse controls, privacy policy, or production review.
- The current rules allow signed-in users to read posts and only authors to update/delete their own posts. They do not yet provide full social-network moderation or abuse protections.

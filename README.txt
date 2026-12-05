MY SHOPPING STORE - FIREBASE CONNECTED PWA PACKAGE

This package contains the app files for My Shopping Store.

Firebase project: my-shopping-store-ee360
Firestore document used by this app: menu/current
Owner sign-in email configured in the app: bdmsonhat@gmail.com

IMPORTANT SETUP
1. Firestore Rules must be published with public read and authenticated write restricted to the owner email.
2. Firebase Authentication Email/Password provider must be enabled.
3. The owner account must exist in Firebase Authentication and have a password set. Do not share the password.
4. Upload/host these files on an HTTPS host (Firebase Hosting is recommended). The app is not live until hosted.
5. Open the hosted app, tap the store title five times, enter the owner email and Firebase Authentication password.
6. In the admin panel, tap “सभी ग्राहकों के लिए मेन्यू सेव करें” once to upload the initial menu. After that, customer devices receive live menu updates from Firestore.

The Firebase web configuration in index.html identifies the project and is intended for client apps. Never put private service-account keys or passwords in this file.

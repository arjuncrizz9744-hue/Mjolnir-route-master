MJÖLNIR ROUTE MASTER V4 — Firebase Cloud Sync prototype

1) Upload index.html to the root of the existing mjolnir-route-master GitHub repository and commit.
2) In Firebase Console > Firestore Database > Rules, replace the rules with firestore.rules and Publish.
3) The owner account must already exist in Firebase Authentication. The app identifies the owner by the UID embedded in the app.
4) For each staff account: create the account in Authentication, then create a Firestore document in collection `users` whose document ID is that staff UID and whose fields include `role` (string) = `staff`. Do not set staff role on owner account.
5) Sign in from the deployed HTTPS GitHub Pages URL. Existing browser-local records are uploaded to Firestore on the first owner sign-in only if the cloud collection is empty. Once cloud records exist, they are loaded from cloud.

Important: This is a first cloud-sync version. Staff can add/update records and record visits; only owner can delete records. Do not share passwords or private service-account keys. Firebase web config/API key is client-side by design; security depends on Authentication and Firestore Rules. Test with a backup first.

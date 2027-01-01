MJÖLNIR ROUTE MASTER - STAFF PERMISSIONS UPDATE

Files:
- index.html: updated Owner/Staff dashboard visibility and export guard.
- firestore.rules: Firestore rules for Owner and Staff.

Staff:
- Can view route records.
- Can add customers and leads.
- Can record visits (visit count increment only).
- Cannot delete records.
- Cannot export backup.
- Cannot manage staff from the dashboard.

Owner:
- Full route record access, delete, staff authorization, and backup export.

IMPORTANT DEPLOYMENT:
1. Publish the contents of this ZIP to the existing GitHub Pages repository (replace the existing files).
2. In Firebase Console > Firestore Database > Rules, publish the included firestore.rules.
3. Keep the Owner UID in firestore.rules unchanged.
4. Test Owner and Staff separately after deployment.

The Staff button is Owner-only and displays a reminder that staff accounts are managed in Firebase Authentication and Firestore. Staff login creation is not performed inside this prototype.

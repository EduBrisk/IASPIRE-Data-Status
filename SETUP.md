# Exam data intake: Firebase setup

About 20 minutes, done once. Firebase's free plan is enough for your team.

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and click **Create a project**. Name it, for example, `exam-data-intake`. Google Analytics can be turned off.
2. In the project, click the **Web** icon (`</>`) to add a web app. Give it a name. You don't need Firebase Hosting.
3. Firebase shows a `firebaseConfig` block. Copy its values into the `FIREBASE_CONFIG` block at the top of `index.html`.
4. Optional: if everyone uses company Google accounts, set `ALLOWED_DOMAIN` in `index.html` to your domain, for example `"yourcompany.com"`.

## 2. Turn on Google sign-in
**Build → Authentication → Get started → Sign-in method → Google → Enable → Save.**

## 3. Create the database
1. **Build → Firestore Database → Create database.**
2. Choose a location close to your team (for example `asia-south1`, Mumbai) and start in **production mode**.
3. Open the **Rules** tab, replace everything with the contents of `firestore.rules`, and click **Publish**.

## 4. Make yourself the first admin
1. In **Firestore Database → Data**, click **Start collection**.
2. Collection ID: `members`
3. Document ID: your Google email, in lowercase (for example `alvin@yourcompany.com`).
4. Add a field: name `role`, type string, value `admin`. Save.

## 5. Put it on GitHub Pages
1. Create a GitHub repository and upload `index.html`. **Do not upload `exam-intake-starting-data.json`**: GitHub Pages sites are public, and that file holds school data.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. After a minute your site is at `https://<your-username>.github.io/<repo-name>/`.
3. Back in Firebase: **Authentication → Settings → Authorized domains → Add domain**, then enter `<your-username>.github.io`.

## 6. First sign-in
1. Open your site and sign in with Google.
2. Go to the **Team** tab. Under **Import starting data**, choose `exam-intake-starting-data.json` and click **Import**. Do this once. It brings in every school, request and history entry from the Claude version.
3. Add your teammates' Google emails. Give the ingestion team the **Editor** role.

## Good to know
- The `apiKey` in `index.html` is meant to be public. Your data is protected by the rules from step 3: only people on the Team list can read anything, and only Editors and Admins can change it.
- Removing someone on the Team tab locks them out immediately.
- Free-plan limits (50,000 reads a day) allow a few hundred page opens a day at the current data size.

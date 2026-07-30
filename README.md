# My Blog Website (React + Firebase)

Built by following the "ReactJS Part 3" lab instructions.

## Setup

1. Install dependencies:
   ```
   npm install
   ```

2. Fill in your Firebase project credentials in `.env.local`
   (get these from Firebase Console → Project Settings → General → Your apps).

3. In Firebase Console → Firestore Database → Rules, publish:
   ```
   rules_version = '2';

   service cloud.firestore {
     match /databases/{database}/documents {
       match /posts/{postId} {
         allow read: if true;
         allow write: if request.auth != null;
       }
     }
   }
   ```

4. Run the dev server:
   ```
   npm run dev
   ```

## Routes
- `/` — Public blog homepage (post cards)
- `/post/:id` — Public post detail view
- `/login`, `/register` — Firebase Auth
- `/admin` — Admin dashboard (protected)
- `/admin/posts` — Create/edit/delete posts (protected)

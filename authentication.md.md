# authentication system

firebase auth + mongodb user storage.

## overview

hybrid auth system:
- firebase handles google oauth
- mongodb stores user data and sessions

## frontend (react)

### firebase config
`client/src/firebase.js`

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyCJNkeX6UxFNuMTgeAx_ioz4wpbH9czvUY",
  authDomain: "document-ai-chris.firebaseapp.com",
  projectId: "document-ai-chris",
  // ... other config
};
```

### auth context  
`client/src/auth/AuthContext.jsx`

tracks `currentUser` and `loading` states. uses firebase `onAuthStateChanged` to monitor auth status.

### protected routes
`client/src/auth/ProtectedRoute.jsx`

redirects unauthenticated users to landing page.

## google sign-in flow

`client/src/Landing/LandingPage.jsx`

1. user clicks google sign-in
2. firebase handles oauth with `signInWithPopup(auth, provider)`
3. extract `displayName`, `uid`, `email` 
4. call backend `/sign-in` endpoint
5. navigate to home

```javascript
const handleGoogleSignIn = async () => {
  const provider = new GoogleAuthProvider();
  const result = await signInWithPopup(auth, provider);
  const user = result.user;
  
  await fetch(`http://localhost:8000/sign-in?name=${user.displayName}&firebase_id=${user.uid}&email=${user.email}`);
  navigate('/home');
};
```

## backend (fastapi)

### `/sign-in` endpoint
`python/api.py`

params: `name`, `firebase_id` (required), `email`

process:
1. validate firebase_id
2. check if user exists in mongodb
3. create new user if needed
4. return user data

```python
user = user_model.create_user(
    name=name, 
    firebase_id=firebase_id, 
    email=email
)
```

response:
```json
{
  "success": true,
  "created": false,
  "user": {
    "_id": "...",
    "name": "user name",
    "firebase_id": "firebase_uid",
    "email": "user@example.com",
    "created_at": "2025-06-09T..."
  }
}
```

## user storage

### mongodb user model
`python/user_model.py`

stores: `name`, `firebase_id`, `email`, `created_at`

### session management
- firebase jwt tokens on frontend
- firebase_id passed with api requests 
- mongodb user lookup for authorization

## security

all endpoints require valid `user_id` (firebase uid). user data isolated by `firebase_id` - docs, vectors, dialogue history all user-scoped.

## sign-out
`client/src/Home/Home.jsx`

```javascript
const handleSignOut = async () => {
  await signOut(auth);
  navigate('/');
};
```

## flow summary

1. user clicks google sign-in
2. firebase oauth
3. frontend gets firebase user object
4. call backend `/sign-in`
5. backend creates/finds mongodb user
6. user authenticated, redirect to home
7. subsequent requests include firebase uid

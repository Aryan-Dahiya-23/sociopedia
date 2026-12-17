# Check signup, profiles and the feed

Use two browser profiles and separate test accounts. Open the Network panel before registering so you can distinguish an image upload failure from a rejected account.

## Register and sign in

1. Fill in both names, email, username and password at `/signup`. Choose a nonpersonal test image. The [signup component](../client/src/components/SignUp/SignUp.jsx) uploads the file to ImgBB first and sends its URL to `POST /register`.
2. Expect 201 for a new account. A 409 indicates an existing email or username. If no registration request appears, check the image upload and restart Vite after updating its key.
3. Sign in at `/signin` and open `/profile`. If requests fail in the browser, confirm the client is on `http://localhost:3000` and `VITE_URL` points at the API without a trailing slash.

## Follow a post

| Browser action | Request to inspect | What to verify |
| --- | --- | --- |
| Open the home feed | `GET /fetchposts?id=…` | The home page uses ID 0 for the initial guest request and a user ID for a personalized feed. |
| Publish a short caption | `POST /createpost` | Reload the author’s profile and find the new post. |
| Open the author from the second account | `GET /user`, `GET /fetchmyposts` | The selected profile and posts belong to the author. |
| Like or save a post | `POST /updatepost` | Check the corresponding `/fetchlikedposts` or `/fetchsavedposts` response after reload. |
| Change a friendship | `POST /updatefriend/:friendId` | Compare the result with `GET /fetchfriends` and revisit the feed. |

For a missing post, compare the ID in the feed query with the active account and inspect the [post controller](../server/contollers/postController.js). For missing default images, check that the API runs from `server/` so Express resolves the relative `uploads` directory.

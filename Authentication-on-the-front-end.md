The front-end includes lots of utilities to check the user's “authenticated” status. An authenticated user is an admin user who is signed in.
# Reading authentication status
**Inside any component**, use the `useAuth` hook to access information about the user's authentication status. Consider the following example:
```jsx
  const auth = useAuth();
  console.log(auth);
```
This will log to the console an object of the following structure:
```js
{
  "ready": true,           // Is the auth system loaded and ready to provide accurate information?

  "isAuthenticated": true, // Is the user authenticated?

  "accessToken": "...",    // A token that proves the user is logged in. You probably
                           // shouldn't use this directly; instead use the `useApi` hook
                           // described below to make authenticated requests.

  "idToken": "...",        // A token that contains information about the user's identity.

  "identity": {            // Info about the user's identity
    "nickname": "luke",
    "name": "luke@deentaylor.com",
    ...
  }
}
```
# Making authenticated API requests
The `useApi` hook is available in `src/auth.js`. `useApi` returns a set of API methods that will make an **authenticated** request when they are called. For example, if we use the following inside a react component:
```jsx
  const api = useApi();
  api.post('/new/resource', undefined, { /* resource data here */ });
```
this will send an *authenticated* request to the back-end, including a token that proves the user is signed in as an admin. Note that this will fail if the user is not authenticated, because the backend will reject the request. So, take care that a component only calls methods like `api.post` for authenticated users.

# Protecting pages
The following is an example of a page that is “protected” to be visible only to admin users:
```jsx
import React from 'react';
import PropTypes from 'prop-types';

import { isAdmin } from 'auth';
import NotFound from 'pages/404';

export default function ProtectedAdminRoute({ blocked }) {
  return blocked ? <NotFound /> : (
    <div>
      Secret stuff here!
    </div>
  );
}
ProtectedAdminRoute.propTypes = {
  blocked: PropTypes.bool.isRequired,
};

export function getServerSideProps(ctx) {
  const blocked = !isAdmin(ctx);
  if (blocked) ctx.res.statusCode = 404;
  return { props: { blocked } };
}
```

The isAdmin function returns “false” if the user is not authenticated properly, or “true” if the user is. In this example, we consider the page to be “blocked” in `getServerSideProps` when the user is not authenticated. `getServerSideProps` runs before the page loads. Here, when the page is “blocked” we change the status code of the page to 404, and then we pass a `blocked` prop to the page component. Then, the page component renders the `NotFound` page (from `pages/404.jsx`) if the page has been blocked. The result is that unauthenticated users will see the 404 page instead of the real page (“Secret stuff here!”) when they load this page.
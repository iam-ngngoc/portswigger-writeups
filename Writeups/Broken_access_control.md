# Lab 1: Unprotected admin functionality

This lab has unprotected admin functionality. Anyone with the URL can access the admin panel.

Browse to `/robots.txt` and see `Disallow: /administrator-panel`. Then, navigate to `/administrator-panel` and delete Carlos user.

# Lab 2: Unprotected admin functionality with unpredictable URL

This lab has unprotected admin functionality. Instead of `robots.txt`, the URL is disclosed in the source code.

Right click -> View page source -> find admin panel path -> navigate to admin panel -> delete Carlos user.

# Lab 3: User role controlled by request parameter

This lab uses a cookie `Admin=false` to control user roles. We can change `Admin=false` to `Admin=true` in the browser storage, navigate to `/admin`, and delete user `carlos`.

# Lab 4: User role can be modified in user profile

This lab uses a JSON request to update user profile info. When updating the email, the server returns the user's information including `"roleid": 1`. We can intercept the request, add `"roleid": 2` to the JSON body, navigate to `/admin`, and delete user `carlos`.

# Lab 5: URL-based access control can be circumvented

This lab has an admin panel that, when accessed, is blocked by the front-end.

- in Repeater, change the URL to `/` and add the header `X-Original-URL: /invalid` — the server responds with `404 Not Found`, meaning the back-end processes this header
- change the header to `X-Original-URL: /admin` to access the admin panel
- to delete `carlos`, send `GET /?username=carlos` with `X-Original-URL: /admin/delete`

# Lab 6: Method-based access control can be circumvented

- log in as `admin` in a normal browser, and as `wiener` in an incognito window
- as `admin`, promote `carlos`, then send this request to Repeater
- try to promote `wiener` to admin using his own account: replace the admin's session cookie with wiener's session cookie and send the request — the application responds `Unauthorized` (it only blocks `POST`)
- change `POST` to `POSTX` — the application responds `Missing parameter username` (showing the filter is bypassed)
- change the method from `POSTX` to `GET /admin-roles?username=wiener&action=upgrade` and send the request

# Lab 7: User ID controlled by request parameter

In this lab, we retrieve the API key using the `id=wiener` parameter in the URL. We change `id=wiener` to `id=carlos` to get Carlos's API key.

# Lab 8: User ID controlled by request parameter, with unpredictable user IDs

This lab uses globally unique identifiers (GUIDs) to identify users. We can find Carlos's GUID from his blog post, in a comment, message, post, review, etc. Then, we replace our `id` parameter with his GUID to get his API key.

# Lab 9: User ID controlled by request parameter with data leakage in redirect

The application gets the API key via the `id=wiener` parameter in the URL. When we change it to `id=carlos`, the server redirects us to the login page, but the response body still contains Carlos's API key.

# Lab 10: User ID controlled by request parameter with password disclosure

The application has a user account page that prefills the current user's password in a masked input. It retrieves the page via the `id` parameter. Changing it to `id=administrator` returns the admin's password in the response.

# Lab 11: Insecure direct object references

The app stores chat logs as static files with incrementing numbers. We can access another user's transcript by changing the filename in the URL to `1.txt` to find Carlos's password and log in.

# Lab 12: Multi-step process with no access control on one step

Log in as administrator in a normal browser and as wiener in an incognito browser. The app only verifies admin rights in the first 2 steps, assuming users must complete them before reaching step 3. By capturing the `POST /admin-roles` request from step 3 in Repeater and replacing the cookie and username with wiener's credentials, wiener can upgrade his own account.

# Lab 13: Referer-based access control

The application grants access to the admin subpage as long as a `Referer` header like `.../admin` is present. By taking the admin's `GET /admin-role?username=carlos&action=upgrade` request in Repeater and replacing the admin's session cookie and the `carlos` username with wiener's own credentials, wiener can upgrade his own account.

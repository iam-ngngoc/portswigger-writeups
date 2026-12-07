# Lab 1: Information disclosure in error messages

The `GET /product?productId=1` request displays product details and expects an integer for `productId`. Passing a non-integer value causes the application to return a full stack trace that reveals the framework version.

# Lab 2: Information disclosure on debug page

Add the target URL to scope, then use Engagement tools -> Find comments to locate developer comments. Found a comment containing a link to `/cgi-bin/phpinfo.php`. Accessing this path discloses the `SECRET_KEY`.

# Lab 3: Source code disclosure via backup files

Access `robots.txt` (or use Engagement tools -> Discover content) to find the hidden `/backup` directory. Navigate to `/backup/ProductTemplate.java.bak` to view the leaked source code and retrieve the database password.

# Lab 4: Authentication bypass via information disclosure

The HTTP `TRACE` method is designed for diagnostic purposes. When enabled, the web server responds to a `TRACE` request by echoing back the exact request it received.

- browsing to `/admin` discloses that the admin panel is only accessible when logged in as administrator or from a local IP
- sending a `TRACE /admin` request causes the server to echo back internal headers, revealing the custom header `X-Custom-IP-Authorization`
- go to `Proxy` -> `Match and replace` -> `HTTP match and replace rules` -> `Add`; leave the Match field empty, and set the Replace field to `X-Custom-IP-Authorization: 127.0.0.1`
- resend the request to `/admin` to access the admin panel and delete user `carlos`

# Lab 5: Information disclosure in version control history

- download all files in `/.git` using `wget -r <URL>`
- run `git log` to check the history
- run `git show <commit_hash>` to see the password
- log in as admin and delete user `carlos`

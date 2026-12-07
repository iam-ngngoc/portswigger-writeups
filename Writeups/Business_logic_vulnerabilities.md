# Lab 1: Excessive trust in client-side controls

The application trusts client-side input during the checkout workflow.

- send `POST /cart` to Repeater
- clear the cart, modify the `price` parameter to a value lower than the store credit, and send the request -> the item's price is changed

# Lab 2: 2FA broken logic

Review this lab in the Authentication topic.

# Lab 3: High-level logic vulnerability

The application does not check the `quantity` parameter — it can be manipulated with negative values.

- add the expensive item to the cart
- intercept a `POST /cart` request for a cheap item and change its quantity to a negative number
- the application calculates the new total (`-price1 + price2`), reducing the final cost below the account balance

# Lab 4: Low-level logic flaw

This lab contains an integer overflow vulnerability.

- add the leather jacket to the cart to capture the `POST /cart` request
  - the application only accepts a 2-digit `quantity` parameter, meaning the maximum value per request is 99
- remove the item to empty the cart
- understand 32-bit integer mechanics:
  - total integer range: `2^32 = 4,294,967,296 = 2,147,483,647 - (-2,147,483,648) + 1`
  - max signed integer: `2,147,483,647`
  - when exceeding the limit: `2,147,483,647 + 1 = -2,147,483,648` (wraps around to the min integer)
- since the price is stored in cents, how many payloads are needed to complete one full cycle?
  - `2^32 / (133700 x 99) ~= 324` times
  - Burp Intruder always starts with payload 0, so configuring the attack for 324 payloads actually sends 325 requests (324+1) — enough to complete a full cycle and bring the total price back to positive
  - setting the payload count to 323 is correct instead: this sends exactly 324 requests (323+1), keeping the large negative number in place
- calculate the total price without overflow: `324 x 99 x 133700 = 4,288,561,200`
- calculate the remaining overflow balance: `4,288,561,200 - 4,294,967,296 = -6,406,096` -> `-6,406,096 / 133700 ~= 47` items
- add another item until the total price is positive but lower than the store credit

# Lab 5: Inconsistent handling of exceptional input

- copy the site link, then go to `Scope` -> `Add` -> `Site map filter` -> `Show only in-scope items` -> `Engagement tools` -> `Discover content` -> click "Session is not running" -> `Discover content` helps find the `/admin` path
- access `/admin`: the application responds "Admin interface only available if logged in as a DontWannaCry user"
- navigate to `/register`: the application says "If you work for DontWannaCry, please use your @dontwannacry.com email address"
- register an account with a very long string (at least 200 characters) as the local part, e.g.:

  `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA@exploit-0a99009a04ed798e8065ad04015c007f.exploit-server.net`

- check the Email Client to activate the account and log in — the email is truncated at exactly 255 characters:

  `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA@expl`

- register a new account using `dontwannacrycom`, making sure the letter `m` lands exactly on the 255th character, so the email becomes:

  `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA@dontwannacry.com.exploit-0a99009a04ed798e8065ad04015c007f.exploit-server.net`

- activate the link in the Email Client and log in — now you have permission to delete the Carlos user

How the catch-all subdomain is resolved:

```
[very-long-string] @ [dontwannacry.com] . [YOUR-EMAIL-ID] . [web-security-academy.net]
        ^                    ^                  ^                       ^
     Bước 4                Bước 3             Bước 2                  Bước 1
(Tên người dùng)       (Subdomain con)    (Hòm thư của bạn)      (Hệ thống PortSwigger)
```

Bước 1: Tìm đến hệ thống mẹ (web-security-academy.net)
Khi bạn bấm đăng ký, server của trang web sẽ gửi một yêu cầu lên Internet: "Tôi muốn gửi một bức thư đến domain này". Các máy chủ DNS trên Internet sẽ nhìn vào phần đuôi lớn nhất ở bên phải là web-security-academy.net để chuyển gói tin về trung tâm máy chủ của PortSwigger.

Bước 2: Định tuyến về máy chủ con của bạn (YOUR-EMAIL-ID)
Khi gói tin đã vào đến cổng của PortSwigger, hệ thống mẹ sẽ kiểm tra tiếp phần tiền tố bên trái: YOUR-EMAIL-ID. Tại đây, PortSwigger nhận ra: "À, đây là ID hòm thư của học viên A", và nó sẽ chuyển tiếp gói tin vào phân vùng chứa Email Client của riêng bạn.

Bước 3: Xử lý tên miền phụ (dontwannacry.com)
Bây giờ gói tin đã nằm trong máy chủ Mail của bạn rồi. Máy chủ của bạn sẽ đọc tiếp phần bên trái: dontwannacry.com. Vì bài Lab đã được lập trình sẵn cấu hình (gọi là Catch-all Wildcard Subdomain), tức là chấp nhận mọi tên miền phụ vô điều kiện. Do đó, máy chủ của bạn nói: "Tên miền phụ là gì cũng được, miễn là có đuôi YOUR-EMAIL-ID của tôi thì tôi nhận hết!"

Bước 4: Phát thư vào hộp thư (very-long-string)
Cuối cùng, máy chủ nhìn vào phần User trước dấu @. Nó thấy tên người nhận là một chuỗi siêu dài very-long-string. Nó chỉ việc bỏ bức thư đó vào giao diện hiển thị cho bạn thấy.

# Lab 6: Inconsistent security controls

- copy the site link, then go to `Scope` -> `Add` -> `Site map filter` -> `Show only in-scope items` -> `Engagement tools` -> `Discover content` -> click "Session is not running" -> `Discover content` helps find the `/admin` path
- access `/admin`: the application responds "Admin interface only available if logged in as a DontWannaCry user"
- navigate to `/register`: the application says "If you work for DontWannaCry, please use your @dontwannacry.com email address"
- register a normal account, and activate it via the link in the Email Client
- since the application has an update-email functionality, update the email to one ending in `dontwannacry.com` — now you have permission to delete the Carlos user

# Lab 7: Weak isolation on dual-use endpoint

- log in, go to the change-password function, and delete the `current-password` field entirely -> the application changes the password without verifying the current one
- change the username from `wiener` to `administrator` and send the request -> this resets the administrator's password
- log in as administrator and delete the Carlos user

# Lab 8: Password reset broken logic

Review this lab in the Authentication topic.

# Lab 9: 2FA simple bypass

- analyze login behavior: entering valid credentials prompts for a 2FA verification code at `/login2`
- since the application fails to verify whether the 2FA step was completed, log in as Carlos and change the URL from `/login2` to `/my-account`

# Lab 10: Insufficient workflow validation

- analyze the payment process: adding an affordable item to the cart and placing the order sends `POST /cart/checkout`, which redirects to `GET /cart/order-confirmation?order-confirmed=true` to complete the order
- add the expensive item to the cart and directly resend `GET /cart/order-confirmation?order-confirmed=true` -> the order completes without deducting store credit

# Lab 11: Authentication bypass via flawed state machine

- analyze the login process: entering a valid username and password requires selecting a role before reaching the main page
- find the `/admin` page via the content discovery tool
- log out of the current account, turn Intercept ON, and enter the username and password
- forward requests until the `GET /role-selector` request appears, then drop it
- navigate directly to `/admin` in the browser to access the administrator panel

# Lab 12: Flawed enforcement of business rules

There's a `NEWCUST5` voucher for new customers; signing up at the bottom of the shop gives another voucher, `SIGNUP30`.

- applying the same voucher twice is rejected, but applying a different voucher bypasses that check
- repeat with alternating vouchers until the discount covers the item

# Lab 13: Infinite money logic flaw

Proof of Concept (PoC) logic:

- sign up for the coupon at the bottom of the page to receive the code `SIGNUP30`
- add a $10 gift card to the cart, apply `SIGNUP30`, and complete the checkout for $7
- redeem the generated gift card code at `/my-account` to gain +$3

Automate with a Burp macro:

- `Settings` -> `Sessions` -> `Session handling rules` -> `Add`
  - `Scope` tab -> select `Include all URLs`
  - `Details` tab -> under `Rule actions`, select `Add` -> `Run a macro`
- add the following 5 requests:
  - `POST /cart`
  - `POST /cart/coupon`
  - `POST /cart/checkout`
  - `GET /cart/order-confirmation?order-confirmed=true`
  - `POST /gift-card`
- select `GET /cart/order-confirmation?order-confirmed=true` -> `Configure item` -> highlight the gift card code in the response, name the parameter `gift-card`
- select `POST /gift-card` -> `Configure item` -> set the `gift-card` parameter to derive from response #4 of the macro (the order-confirmation request)

Run the attack:

- send `GET /my-account` to Intruder
- set a Null payload to repeat enough times to reach the expensive item's price, and set **Resource Pool** maximum concurrent requests to 1
- start the attack

# Lab 14: Authentication bypass via encryption oracle

Proof of Concept (PoC) logic:

- log in with `wiener:peter`, select "Stay logged in", and post a comment; submitting an invalid email returns "Invalid email address: your input" and sets an encrypted notification cookie reflected via `GET /post?postId=x`

Mechanism:

- `POST /post/comment` acts as the encryption oracle (encrypts the email parameter into the `Set-Cookie` header)
- `GET /post?postId=x` acts as the decryption oracle (decrypts the notification cookie and reflects the output in the response)

Note — why decode the cookie before trimming bytes? Data transmitted over HTTP isn't raw binary; the application processes it through two encoding layers: `raw ciphertext (binary) -> Base64 -> URL-encoded -> cookie string`. To manipulate the raw ciphertext in Hex view, we must reverse this order (URL-decode -> Base64-decode).

Exploit:

- **get the cookie structure**: decrypt the `stay-logged-in` cookie via `GET /post?postId=x` to reveal `wiener:timestamp` — confirming the format `username:timestamp`
- **initial encryption**: encrypt `administrator:timestamp` via `POST /post/comment` and decrypt the resulting notification cookie to confirm the reflected message: `Invalid email address: administrator:timestamp`
- **initial test (fail)**: the prefix `Invalid email address: ` is 23 bytes long; decoding the cookie (URL -> Base64), deleting the first 23 bytes, and re-encoding (Base64 -> URL) causes a decryption error — the application requires the ciphertext length to be a multiple of 16 (AES block size)
- **padding calculation**:
  - prefix length = 23 bytes, block size = 16 bytes
  - `23 mod 16 = 7` -> `16 - 7 = 9` bytes of padding needed
  - total bytes to remove = `23 + 9 = 32` bytes (2 full 16-byte AES blocks)
- **crafting and cutting**: encrypt `xxxxxxxxxadministrator:timestamp` via `POST /post/comment`; decode the notification cookie (URL -> Base64), delete the first 32 bytes in Hex view, and re-encode (Base64 -> URL)
- **verify payload**: send the crafted ciphertext to `GET /post?postId=x` — the prefix is removed completely, leaving only `administrator:timestamp`
- **get admin permission**: send `GET /`, remove the `session` cookie, and replace the `stay-logged-in` cookie with the forged ciphertext

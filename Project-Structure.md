The `src` folder contains the main project files.

```bash
./
├── controllers/
├── logs/
├── middleware/
├── model/
├── public/
├── routes/
├── services/
├── views/
├── appConfig.js
└── server.js
```
`server.js` is the main entry point of the app.

`appConfig.js` contains all the project config.

`public` folder holds all the static resources i.e css, images and js

`model` folders contains the `cache.js` and `model.js`. This app does not use `Mongoose` but relies on direct calls to Mongodb to promote learning the api.

- `model.js` has helper functions that wraps the logging and caching functionality and returns output. Some of the database calls are cached using [nodecache](https://www.npmjs.com/package/nodecache.js) an in-memory caching tool.

- `cache.js` simply provides a wrapper around `nodecache`. Switching to other caching solutions like `Redis` can be done by editing `cache.js` leaving the rest of the code intact.

### Javascript files
```bash
public/js/
├── ajax/
├── cache.js/
├── node.js/
├── validate.js/
├── admin.js
├── app.js
├── comment.js
├── fakepay-client.js
├── itemPage.js
├── modal.js
├── purify.min.js
├── swipe.min.js
├── Utils.js
├── variables.js
└── zxcvbn.min.js
```
JS files have been written as modules with `app.js` as the main file. 

I have used three third party library here:
- [purify.min.js](https://www.npmjs.com/package/dompurify): sanitizes HTML and prevents XSS attacks. This client side library is only used in the admin section when submitting blog posts to clean html content.
- I also use [striptags](https://www.npmjs.com/package/striptags) on the server side when submitting user comments. This removes all HTML tags. Since no HTML is required on user comments, `dompurify` is overkill and also requires a DOM like `jsdom` to be present server side. `striptags` is thus the lightweight solution with no additional dependencies.  
- [swipe.min.js](https://github.com/lyfeyaj/swipe) is used on the product page and allows for mouse and touch (swiping) gestures on the product images.
- [zxcvbn.min.js](https://github.com/dropbox/zxcvbn) estimates password strength and is used on the `signup` and `change password` pages. We use it to display a colored bar, indicating password strength and provide suggestions to improve password strength.

All other JS files have been written by me.

There are 4 git submodules which link to my other projects on github.
- ajax: https://github.com/BennyThadikaran/ajax
- cache.js: https://github.com/BennyThadikaran/cache.js
- node.js: https://github.com/BennyThadikaran/node.js
- validate.js: https://github.com/BennyThadikaran/validate.js

This app does not implement an actual payment gateway rather it mimics the [Razorpay api](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/build-integration/) through the `src/public/js/fakepay-client.js` and `src/services/fakepay-server.js`. This does not make external calls to Razorpay, it only simulates the responses.

### Model.js
This script is heavily inspired by [van11y-accessible-modal-window-aria](https://github.com/nico3333fr/van11y-accessible-modal-window-aria) and implements some important features. I have reused my own code to keep the script small.

It implements the following features:
- All contents of the page is wrapped in a `div` with class of `js-modal-page` and the model is inserted at the end of the `body`.
- `tab` key cycles through the focusable elements in the modal. Focus never leaves the modal.
- `esc` key to quit the modal. Clicking the close button or clicking outside the modal has same effect.
- `space` or `enter` key to trigger a click action on the element in focus.

### Middleware
```bash
middleware/
├── breadcrumb.js
├── csrf.js
├── preset.js
└── securityHeaders.js
```
- `breadcrumb.js` adds a variable `bc` to `res.locals` which is an array of breadcrumb objects made available to view templates.
- `csrf.js` provides csrf validation and implements double submit cookie pattern. Its overcomes some of the issues with now depreciated [csurf](https://www.npmjs.com/package/csurf) library. See [Security Features](https://github.com/BennyThadikaran/FusionX/wiki/Security-Features#csrf-protection) for details.
- `preset.js`
  - Updates cartCount which is used on the frontend to display count of cart items in main navigation.
  - Updates login status of user and user role for admin users.
  - When a user, enters checkout, items are reserved from stock. If user exits checkout, the items are removed from reserve and added back to stock. This middleware checks and removes items from reserve.
- `securityHeaders.js` adds security related HTTP headers explained in [Security Features](https://github.com/BennyThadikaran/FusionX/wiki/Security-Features#csp-and-security-headers)

### Routes and Controllers
These are mostly self explanatory and related functionality are grouped together.

Some of the important routes like authentication, checkout and products will be explained separately.
```bash
routes/
├── 404.js
├── blogRoute.js
├── cartRoute.js
├── checkoutRoute.js
├── cspRoute.js
├── homeRoute.js
├── profileRoute.js
└── shopRoute.js
controllers/
├── authController.js
├── blogController.js
├── cartController.js
├── checkoutController.js
├── commentsController.js
├── cspController.js
├── homeController.js
├── profileController.js
└── shopController.js
```

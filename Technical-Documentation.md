# FusionX

FusionX is an E-Commerce website built using Node.js, Express, MongoDb.

My primary motive in building FusionX was to emulate Amazon.in website with its product structure. Amazon has multiple product categories and each item has multiple variants to choose.

FusionX has a full featured Blog & Comments system, Authenthication, User profile. It also has python scripts for bulk uploading products and generating seed data. The Admin system is not full featured yet and is added for convenience.

This document provides a technical overview and my thought process in designing and developing FusionX. 

I focus my discussion on the product, offer system and checkout flow.

**Live Deployment**: https://worrisome-scrubs-toad.cyclic.app/

**User Interface**: [Video Walkthrough - YouTube Playlist](https://www.youtube.com/playlist?list=PLP8TCmaYTZwQaz7cn4pHVSeE8JTsPGNF2)

## Contents
- [Project Structure](#project-structure)
- [Middleware](#middleware)
- [Product Structure](#product-structure)
- [Product Identification](#product-identification)
- [Product page requests](#product-page-requests)
- [Product listing page requests](#product-listing-page-requests)
- [PRODUCT schema](#product-schema)
- [PRODUCT_VARIANTS schema](#product_variants-schema)
- [VARIANT_INFO schema](#VARIANT_INFO-schema)
- [Shopping Cart Operations](#shopping-cart-operations)
- [Reserve Cart items on Checkout](#reserve-cart-items-on-checkout)
- [Remove reserved items](#remove-reserved-items)
- [Postal Code Lookups](#postal-code-lookups)
- [Discount and offers system](#discount-and-offers-system)
- [Checkout Flow](#checkout-flow)
- [Conclusion](#conclusion)
- [Schemas](#users-collection-schema)

## Project Structure

FusionX uses:
- Bulma CSS framework
- PinoJs for logging
- Cypress and Jest for testing
- Express-session for session management
- [Node-Cache](https://www.npmjs.com/package/node-cache) for server side caching (In-Memory)
- [LocalStorage and In-Memory caching](https://github.com/BennyThadikaran/cache.js) (Client side caching)

MongoDb queries are written in plain vanilla without use of Mongoose library.

Authenthication is session based and uses bcrypt for password hashing.

[PinoJs](https://github.com/pinojs/pino) is used for logging throughout the application. PinoJs operates in a worker thread separate from the main process, which reduces load on the server.

There are 4 git submodules in the `public/js` folder. These are fully tested in Jest.

The src folder contains the main project files.

```
src/
├── controllers
├── middleware
├── model
├── public
├── routes
├── services
├── views
├── appConfig.js
└── server.js

7 directories, 2 files
```

`server.js` is the main entry point of the app.

`appConfig.js` contains all the project config.

`public` folder holds all the static resources i.e css, images and js

`model` folder contains the `cache.js` and `model.js`.

- `model.js` has helper functions for MongoDb database that wraps the logging and caching functionality. The database calls are cached using `nodecache`, an in-memory caching tool.
- `cache.js` provides a wrapper around `nodecache`. This makes it easy to switch to other caching solutions making changes only to cache.js.

```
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
├── multistep.js
├── purify.min.js
├── swipe.min.js
├── Utils.js
└── zxcvbn.min.js

4 directories, 11 files
```

`app.js` is the main entry point and bundled using `RollupJS`.

[ajax](https://github.com/BennyThadikaran/ajax), [cache.js](https://github.com/BennyThadikaran/cache.js), [node.js](https://github.com/BennyThadikaran/node.js), [validate.js](https://github.com/BennyThadikaran/validate.js) are git submodules. These are fully tested with `jest`. These are hosted by the same name on my Github repo.

`Dompurify (purify)`, `swipe` and `zxcvbn` are third party libraries.

- [Dompurify](https://www.npmjs.com/package/dompurify) sanitizes HTML and prevents XSS attacks.
- [swipe](https://github.com/lyfeyaj/swipe) is an image touch slider with mouse and touch gestures.
- [zxcvbn](https://github.com/dropbox/zxcvbn) helps estimating password strength and used on signup and change password pages.

![Password strength zxcvbn](https://res.cloudinary.com/doyu4uovr/image/upload/s--zLHYsVtn--/f_auto/v1701949964/fusionx-doc/pwd-strength_uhiarl.png)

The app does not implement an actual payment gateway rather it mimics the **Razorpay API** through the `src/public/js/fakepay-client.js` and `src/services/fakepay-server.js`. It does not make external calls to Razorpay, it only mimics the responses.

`modal.js` provides accessible modal windows and is heavily inspired by [van11y-accessible-modal-window-aria](https://van11y.net/accessible-modal/) and implements some important features. I have reused my own code to keep the script small.

![accessible modals](https://res.cloudinary.com/doyu4uovr/image/upload/s--5tlQRMQT--/c_scale,f_auto,w_500/v1701949963/fusionx-doc/modal_rxjocp.png)

It implements the following features:

- All contents of the page is wrapped in a `div` with class of `js-modal-page` and the modal is inserted at the end of the body.
- `tab` key cycles through the focusable elements in the modal. Focus never leaves the modal.
- `esc` key to quit the modal. Clicking the close button or clicking outside the modal has same effect.
- `space` or `enter` key to trigger a click action on the element in focus.

### Middleware

```
src/middleware//
├── breadcrumb.js
├── cacheHeaders.js
├── csrf.js
├── preset.js
└── securityHeaders.js

0 directories, 5 files
```

- `breadcrumb.js` adds a variable bc to res.locals which is an array of breadcrumb objects made available to view templates.
- `csrf.js` provides csrf validation and implements double submit cookie pattern. Its overcomes some of the issues with now depreciated `csurf` library.
- `preset.js`
  - Updates cartCount which is used on the frontend to display count of cart items in main navigation.
  - Updates login status of user and user role for admin users.
  - When a user, enters checkout, items are reserved from stock. If user exits checkout, the items are removed from reserve and added back to stock. This middleware checks and removes items from reserve.
- `securityHeaders.js` adds security related HTTP headers. [See Security Features](https://github.com/BennyThadikaran/FusionX/wiki/Security-Features)

## Product Structure

Each product can have multiple variants.

Variants can be based on:

- a **single attribute** (Ex. Color)
- or **multiple attributes** (Ex. Size and Color for T-Shirts or Ram Size and Color for Mobiles).

## Product Identification

Each variant is identified by a unique 15 character SKU.

The SKU is composed of 6 Char (A-Z) Category code, 6 char (Alphanum) Product code and 3 digit(Zero padded) variant code.

| CATEGORY | PRODUCT | VARIANT |
| -------- | ------- | ------- |
| EFACFR   | MIUY8E  | 001     |

The CATEGORY code is further subdivided into MAIN, SUB and PRODUCT category.

| MAIN               | SUB         | PRODUCT     |
| ------------------ | ----------- | ----------- |
| EF                 | AC          | FR          |
| EXERCISE & FITNESS | ACCESSORIES | FOAM ROLLER |

This allows efficient product listing and mapping url to product pages.

I have written in more detail about the database design in [Product Database Design Part 1](Product-Database-Design) and [Product Database Design Part 2](Product-Database-Design-‐-Part-2)

FusionX is structured to handle various product categories like Electronics, Clothing, Fitness, etc. with little to no changes in code.

## Product page requests

`GET: /shop/:sku/:itemName`

![Product page](https://res.cloudinary.com/doyu4uovr/image/upload/s--C0zCMl_5--/c_scale,f_auto,w_600/v1701949962/fusionx-doc/item-page_wotcww.png)

When a request is recevied,

1. The router matches the pattern and direct the request to the `productPage` controller.
2. The controller queries the product info through the `Model.getProduct`.
3. `Model.getProduct` passes an aggregation query to MongoDb which:

   - Matches the product by SKU,
   - Looks up the product variants,
   - Applies other operations to format and shape the resulting document.

4. The product info is passed to the VIEW engine (EJS) which renders the page as per template.

## Product listing page requests

`GET /shop?<optionalQueryParam>`

![Product listing page](https://res.cloudinary.com/doyu4uovr/image/upload/s--2Fj_N7pa--/c_scale,f_auto,w_600/v1701949962/fusionx-doc/item-listing_sgxysw.png)

The optional query params are used for:

- filtering by category, brand etc
- or sorting by price.

When a request is received,

1. the router matches the pattern and direct the request to the `shopList` controller.
2. the shopList controller instantiates the `Model.ProductFilter` class
3. the `ProductFilter` class:

   - maps the unique product attributes and specs for the specific category (used to generate product filters on the listing page)
   - parse the query params and return a sanitized query object making it readily usable in MongoDb queries.

4. The controller queries the product lists through the `Model.getProductLists`.
5. `Model.getProductLists` receives the sanitized query and pagination limits and:

   - calls the `model.compileProductPipeline` to compile an aggregation pipeline.
   - The pipeline will filter the results, apply pagination and sort the results.
   - the aggregation pipeline query is passed to MongoDb to return a list of products.

6. By default pagination is performed using MongoDb ObjectId, which is more efficient.
7. If results are sorted by price, skip and limit method is used.
8. The product lists are passed to the VIEW engine (EJS) which renders the page and product filters as per template.

## PRODUCT schema

```javascript
{
   _id: 'ObjectID',
   href: 'String',
   product_code: 'String',
   title: 'String'
}
```

The `product` collection holds the Parent document and contains generic information about the product.

The `product_code` is unique for each document in the collection and provides an easy way to lookup all parent products.

This collection is currently not directly utilized within the app.

## PRODUCT_VARIANTS schema

```javascript
{
   _id: 'ObjectID',
   gst: 'Int32',
   href: 'String',
   images: "Array['String', 'String']",
   info_id: 'ObjectID',
   mrp: 'Double',
   other_specs: {
      dimensions: 'String',
      weight: 'String'
   },
   price: 'Double',
   qty: 'Int32',
   reserved: [
      {
         created_on: 'Date',
         qty: 'Int32',
         sessionId: 'String',
         sku: 'String'
      }
   ],
   sku: 'String',
   specs: [
      {
         k: 'String',
         v: 'String'
      }
   ],
   title: 'String',
   type: [
      {
         k: 'String',
         v: 'String'
      }
   ],
   z_index: 'Double'
}
```

The `product_variants` contains the information that is unique to each child variant of the product.

The `type` field holds the product option details. For a T-shirt this would be Size and Color.

The `specs` field hold the other attributes useful in querying and filtering like the Brand, Country Of Origin and BaseColor etc.

Both the type and specs field follow the `Attribute Pattern` and has been indexed to speed up queries.

`other_specs` field displays all other additional info about the product. These are not queried or used in filtering but provides important product details.

`info_id` field references a document in the `variant_info` collection. This collection holds product descriptions.

`z_index` works similar to the CSS property of the same name. It controls the visibility of the item variant on the listing pages.

   - The primary variant is set to a value of 1.
   - The rest are set to 0.5.
   - Out of stock items are set to 0 (No visibility)

## VARIANT_INFO schema

```javascript
{
   '_id': 'ObjectID',
   'info': 'String'
}
```

This is a simple document to hold HTML descriptions of the product. This is separated into its own collection to keep queries light and efficient.

## Shopping Cart Operations

**Implementation:** [src/controllers/cartController.js](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/cartController.js)

Cart operations include get, add, remove, update and clear cart items.

Adding an item to stock does not reserve the quantity for the user. Stock is reserved/released only when customer enters or exits checkout.

This is to ensure users dont end up blocking products in cart indefinitely and maximizing the chances of product being sold.

`Cart` collection consists of the product attributes along with `qty` and `userId` referencing the `user` collection

```javascript
{
  '_id': 'ObjectID',
  'alt_img': 'String',
  'gst': 'Int32',
  'img': 'String',
  'price': 'Int32',
  'qty': 'Int32',
  'sku': 'String',
  'title': 'String',
  'userId': 'ObjectID'
}
```

For guest users, cart is maintained in session store, while logged-in user's cart in maintained in Database. This allows cart items to persist between multiple logins.

| METHOD | URL          | POST BODY                | Description          |
| ------ | ------------ | ------------------------ | -------------------- |
| GET    | /cart        | NA                       | Get cart items       |
| POST   | /cart/clear  | NA                       | Clear cart items     |
| POST   | /cart/add    | `qty=<qty>`, `sku=<sku>` | Add cart item        |
| POST   | /cart/update | `qty=<qty>`, `sku=<sku>` | Update cart quantity |
| POST   | /cart/remove | `sku=<sku>`              | Remove cart item     |

### Add cart items

1. Get product details by Sku from `product_variants` collection

   - if item does not exist, return json error response
   - if out of stock, return json error response.
   - if stock is insufficient, set qty to remaining stock.

2. Add the product to `cart` collection and return a success response

### Update cart items

1. Get product details by Sku from `product_variants` collection. If stock is insufficient, return json error response

2. Update the product quantity in `cart` collection and return a success response

### Sync Cart items on Login

A guest user's cart is stored in session store, whereas the logged customer cart is stored in database.

**Implementation**:
[controllers/authController.js:login](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/authController.js#L80) ,
[src/model/model.js:syncCartItems](https://github.com/BennyThadikaran/FusionX/blob/main/src/model/model.js#L785)

On sucessfull login, sync process is triggered, only if the user has items in session cart.

1. It queries the `cart` collection in MongoDb by userId.
2. It iterates over the session cart items:
   - if item is present in Db cart and item quantity is different, update the cart item.
   - if item is not present, insert the item in Cart.
3. For insert operations, `Collection.insertMany` is used to reduce database calls.
4. All Database calls are made concurrently using async `Promise.all`

## Reserve Cart items on Checkout

On entering checkout, the items quantities are reserved by deducting items from the `product_variants` collection.

**Implementation**
[src/controllers/checkoutController.js:getUserCheckout](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L440) ,
[src/controllers/checkoutController.js:getGuestCheckout](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L61) ,
[src/model/model.js:reserveProductsForCheckout](https://github.com/BennyThadikaran/FusionX/blob/main/src/model/model.js#L722)

**Below is the query sent to MongoDb to reserve products:**

```javascript
db.collection("product_variants").updateOne(
  { sku: sku, qty: { $gte: qty } },
  {
    $inc: { qty: -qty },
    $push: { reserved: { sessionId, sku, qty, created_on: new Date() } },
  }
);
```

1. The first argument, filters products by sku and quantity greater than or equal to cart quantity. Since SKU is unique we will have one item filtered.
2. The second argument has two parts.

   a. The `$inc` operator to reduce quantity by cart item quantity.
   b. The `$push` operator appends a sub-document with the sessionId and other meta data to the `reserved` field.
   c. The `reserve` field is a array on the `product_variants` collection.

3. If product is out of stock or insufficient, the query will return an object with `modifiedCount` key set to 0.

The queries are run concurrently with async `Promise.all`. Once settled, we iterate over the result.

1. If query was sucessfull, items are added to the `checkout` object in session store.
2. If query failed, we check for stock availability.
    a. If out of stock, item is added to `errorItem` array.
    b. If stock is insufficient, we update and retry, reserving the available quantity.
    c. If sucessfull, updated item is added to checkout session object.
    d. If failed, items is marked out of stock and added to `errorItem` array
3. A response is sent with the `errorItem` object and `checkout` object.
4. User is notified of any items that are out of stock.

## Remove reserved items

If the user exits the checkout section, the reserved items are removed.

**Implementation**
[src/middleware/preset.js](https://github.com/BennyThadikaran/FusionX/blob/main/src/middleware/preset.js#L28) ,
[src/model/model.js:removeProductsFromCheckout](https://github.com/BennyThadikaran/FusionX/blob/main/src/model/model.js#L745)

The `middleware/preset.js` is responsible for calling this operation. `model.js:removeProductsFromCheckout` is called and `checkout` object in the session store is deleted.

```javascript
db.collection("product_variants").updateOne(
  {
    sku: item.sku,
    "reserved.sessionId": sessionId,
  },
  {
    $inc: { qty: item.qty },
    $pull: {
      reserved: { sessionId },
    },
  }
);
```

The above query to `product_variants` filters the products by `sku` and the `reserved.sessionId` field. Once found the increment operator adds back the reserved quantity and the pull operator removes the item from the reserved array.

## Postal Code Lookups

**Implementation:**

[controllers/checkoutController.js:postalCodeLookup](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L1024) , 
[model/model.js:getPostalData](https://github.com/BennyThadikaran/FusionX/blob/main/src/model/model.js#L1563) , 
[services/utils.js:fetchPostalData](https://github.com/BennyThadikaran/FusionX/blob/main/src/services/utils.js#L289)

![Postal data autofill](https://res.cloudinary.com/doyu4uovr/image/upload/s--UwUjCpEg--/c_scale,f_auto,w_600/v1701949962/fusionx-doc/autofill-postal_npoa8i.png)

In the checkout section, on entering the postal code, both the Region and State are looked up and populated for the user. This reduces typing errors and improves user experience.

Postal data is stored in `pincodes` collection.

```javascript
{
    '_id': 'ObjectID'
    'District': 'String',
    'Pincode': 'String',
    'State': 'String',
}
```

The postal code lookup feature is implemented in  and 

It is implemented in the following steps:

1. If postal data is available in cache, return the data.
2. If cache not available, look up postal data in database, cache and return the data.
3. If postal data not found in database, make an request to India Post Api.
4. Add the new postal data to database, cache it and return the data.

## Discount and offers system

FusionX provides a simple system for Item or shipping discounts.

Below is the schema for the `OFFERS` collection.

```javascript
{
    '_id': 'ObjectID',
   'code': 'String',
   'expiry': 'Date',
   'info': 'String',
   'minAmt': 'Int32',
   'minQty': 'Int32',
   'mode': 'String',
   'start': 'Date',
   'type': 'String',
   'sku': 'Array',
   'value': 'Int32'
}
```

| Field  | Description                                                                                 |
| ------ | ------------------------------------------------------------------------------------------- |
| code   | discount / coupon code                                                                      |
| expiry | Expiry date of the offer                                                                    |
| info   | A short description of the offer.                                                           |
| minAmt | Minimum order value to avail offer. Set to 0 to disable.                                    |
| minQty | Minimum order quantity to avail the offer. Set to 0 to disable                              |
| mode   | Apply a cash or percentage discount. Can be one of `CSH` or `PCT`.                          |
| start  | Start date of offer                                                                         |
| type   | Apply offer to shipping or individual items. Can be one of `SHIP` or `ITEM`                 |
| sku    | Full or partial list of SKUs to apply offer to specific products, category or sub-category. |
| value  | Discount value as percentage or cash value depending on mode                                |

The sku is an array that accepts a list of full product SKUs to target individual items or partial product identifiers to target an entire category or subcategory of products.

For example, `CA` targets the `Clothing and accessories` category while `CAMX` targets the `mens` section within the same category.

## Checkout Flow

The checkout process is different for guest and logged in users.

- Logged in users enter their billing address once and reuse the stored address on subsequent purchases.
- If user has multiple addresses they can select and reuse stored addresses.
- They can also add a new shipping address or switch their billing address in the profile section.
- This allows for faster checkouts and less typing.

The Checkout flow is designed as 3 step process.

1. Contact details, billing & Shipping address
2. Review Items and Offers
3. Review Order and Make payment

### Step 1: User enters contact details and address

`GET /checkout`

![Checkout flow - checkout form](https://res.cloudinary.com/doyu4uovr/image/upload/s--KatG5qXx--/c_scale,f_auto,w_600/v1701954707/fusionx-doc/checkout-1_nxiud8.png)

**Implementation**:
[controllers/checkoutController.js:getGuestCheckout](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L61) ,
[controllers/checkoutController.js:getUserCheckout](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L440)

- On entering the `First name` and `Last name` fields, the `Fullname` is auto-populated in the billing address.
- On entering the `Pincode`, the state and region fields are auto-populated.

On clicking next, the form data is validated client-side and submitted to the server.

- The server validates the form data and generates a `checkout` object that contains all order information.
- A sha1 hash is generated from the billing, shipping and user details and added to the `checkout` object.
- The `checkout` object itself is added to the session store.
- An sha1 hash is generated for shipping and billing address. Once addresses are stored in the database, the hash is indexed and used for efficient querying.
- If the user backtracks through the checkout process, the hashes are compared. If the hashes are equal, we skip validation.
- If the checkout information has changed, the data is revalidated and hashed.

If the validation was sucessfull,

- Subtotals, GST is calculated. Free Shipping offer is applied, if applicable.
- Available offers and discount codes and queried and returned for next step

The response is sent back and user is directed to next step in the checkout process.

### Step 2: Review Items and Offers

`POST /checkout <FormData>`

![Checkout flow - review items and add offers](https://res.cloudinary.com/doyu4uovr/image/upload/s--ze-j7fZ6--/c_scale,f_auto,w_600/v1701949962/fusionx-doc/checkout-2_bpak0t.png)

`POST /checkout/offer code=<discount/offer code>`

**Implementation**:
[controllers/checkoutController.js:postGuestCheckout](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L156) ,
[controllers/checkoutController.js:postUserCheckout](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L562) ,
[src/controllers/checkoutController.js:applyOffer](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L982)

Here the User can review the items, quantities, subtotals and can apply any offers, if applicable. Once the items and offers have been reviewed, User moves to the next step.

### Step 3: Review Order and Make payment

`GET /checkout/review`
`GET /checkout/order`
`POST /checkout/:orderId`

![Checkout - make payment](https://res.cloudinary.com/doyu4uovr/image/upload/s--f_qnJYNx--/c_scale,f_auto,w_600/v1701949962/fusionx-doc/checkout-final_co7hsj.png)

**Implementation:**
[controllers/checkoutController.js:review](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L897) ,
[controllers/checkoutController.js:userOrder](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L799) ,
[controllers/checkoutController.js:guestOrder](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L346) ,
[controllers/checkoutController.js:finaliseOrder](https://github.com/BennyThadikaran/FusionX/blob/main/src/controllers/checkoutController.js#L903) ,
[model/model.js:createGuestOrder](https://github.com/BennyThadikaran/FusionX/blob/main/src/model/model.js#L949) ,
[model/model.js:createUserOrder](https://github.com/BennyThadikaran/FusionX/blob/main/src/model/model.js#L1196) ,
[model/model.js:processSuccessfulOrder](https://github.com/BennyThadikaran/FusionX/blob/main/src/model/model.js#L1433)

**FakePay implementation (Razorpay SDK mock)**
[services/fakepay-server.js](https://github.com/BennyThadikaran/FusionX/blob/main/src/services/fakePay-server.js) ,
[public/js/fakepay-client.js](https://github.com/BennyThadikaran/FusionX/blob/main/src/public/js/fakepay-client.js)

The final order details are presented to the user. This includes the billing/Delivery address, payment information, item details, offer applied etc.

The payment button is presented to the user.

On clicking the payment button:

1. A GET request is sent to `/checkout/order`
2. The `checkoutController.js:guestOrder` receives the request and calls `model.js:createGuestOrder`
   1. `createGuestOrder` starts a MongoDb transaction.
   2. Creates or updates the user details in the [users collection](#users-collection-schema).
   3. Creates or updates the billing and shipping address in the [addresses collection](#addresses-collection-schema).
   4. Generates the order document to be inserted into the [orders collection](#orders-collection-schema).
   5. Within the transaction, multiple calls to MongoDb are wrapped in Promise.all and further wrapped in try-catch to handle rejections.
   ```javascript
    try {
        <!-- begin transaction -->
        <!-- Calls to promise.all -->
        <!-- end transaction -->
    } catch(e) {
        <!-- Log any errors or exceptions -->
    } finally {
        <!-- end mongodb session -->
    }
    <!-- return result -->
   ```
   6. Once done, the MongoDb transaction is closed and the order object with the ObjectIds from the `order`, `addresses` document are returned.
3. Once the orderId is generated, we initiate the payment gateway instance.
   - I created `services/fakepay-server.js` which mocks the [Razorpay NodeJs Sdk](https://razorpay.com/docs/payments/server-integration/nodejs/payment-gateway/build-integration/). The steps are the same, initiate an instance and call the method to generate the payment order id.
   - On the client-side, i created `public/js/fakepay-client.js` which mocks the client side. Razorpay provides an option of a callback url or callback function which it will call on successfull payment. I opted for the callback url method. [Click here to see frontend implementation](https://github.com/BennyThadikaran/FusionX/blob/main/src/public/js/app.js#L803)
4. A JSON response is returned with the paymentId, orderId and other details required by `public/js/fakepay-client.js`.
5. The Fakepay payment modal window is triggered and user can execute the payment.

![Fakepay](https://res.cloudinary.com/doyu4uovr/image/upload/s--tWwz6CpD--/c_scale,f_auto,w_500/v1701949962/fusionx-doc/fakepay_mxmwgn.png)

6. Once the payment is completed, the handler function is called. It makes a POST request to `/checkout/<orderId>` with the payment details. This request is routed to the `checkoutController.js:finaliseOrder`.
   1. The verification of payment signatue is not implemented.
   2. If successfull, `model.js:processSuccessfulOrder` function is called which starts a MongoDb transaction.
   3. Reserved items in `product_variants` are removed by filtering by sessionId and sku.
```javascript
db.collection("product_variants").updateMany(
  { sku: { $in: skus }, "reserved.sessionId": sessionId },
  { $pull: { reserved: { sessionId } } },
);
```

   4. Order document in `orders` collection is updated with payment status and shipment status and payment id.
   5. Once done, transaction is closed and result returned.
   6. Check if any items in the purchase are out of stock and update their `z_index` field to 0. (This removes product visibility from listing pages)
```javascript
const result = await db
  .collection("product_variants")
  .updateMany({ sku: { $in: skus }, qty: 0 }, { $set: { z_index: 0 } });
```
   7. If any items are out of stock, set the `z_index` of the next available variant to 1. In the below query, the first 12 chars of the SKU identifies the parent item. The last 3 chars are zero padded digits incrementing from 1. So we filter all variants by their parent SKU and qty greater than 0 and set the z_index of the first item to 1. 
```javascript
await db
  .collection("product_variants")
  .updateOne(
    { sku: { $regex: sku.substring(0, 12) }, qty: { $gt: 0 } },
    { $set: { z_index: 1 } }
  );
```
   8. Return a success response and redirect the client to success order page.

## Conclusion
If you read this far, I truly thank you for taking the time and interest in my project.

Thank you,
Benny Thadikaran, Project Author,

PS: Below are some collection schemas for reference.

## Users collection schema
```javascript
{
   '_id': 'ObjectID',
   'email': 'String',
   'fname': 'String',
   'hash': 'String',
   'lname': 'String',
   'role': 'String',
   'tel': 'String'
}
```

## Addresses collection schema
```javascript
{
   '_id': 'ObjectID',
   'address': 'String',
   'hash': 'String',
   'isDefault': 'Boolean',
   'name': 'String',
   'postalCode': 'String',
   'region': 'String',
   'state': 'String',
   'userId': 'ObjectID'
}
```
## Orders collection schema
```javascript
{  '_id': 'ObjectID',
   'billTo': {  'address': 'String',
                'hash': 'String',
                'isDefault': 'Boolean',
                'name': 'String',
                'postalCode': 'String',
                'region': 'String',
                'state': 'String',
                'userId': 'String'},
   'createdAt': 'Date',
   'itemDiscount': 'Int32',
   'items': [  {  'alt_img': 'String',
                  'cgst': 'Int32',
                  'discount': 'Int32',
                  'gst': 'Int32',
                  'igst': 'Int32',
                  'img': 'String',
                  'price': 'Int32',
                  'qty': 'Int32',
                  'sgst': 'Int32',
                  'sku': 'String',
                  'title': 'String',
                  'total': 'Int32'}],
   'payment': {  'id': 'String',
                 'orderId': 'String',
                 'provider': 'String',
                 'status': 'String'},
   'shipment': {  'address': {  'address': 'String',
                                'hash': 'String',
                                'isDefault': 'Boolean',
                                'name': 'String',
                                'postalCode': 'String',
                                'region': 'String',
                                'state': 'String',
                                'userId': 'ObjectID'},
                  'status': 'String'},
   'shipping': 'Int32',
   'shippingDiscount': 'Int32',
   'subtotal': 'Int32',
   'total': 'Int32',
   'type': 'String',
   'userId': 'ObjectID'}
```
The FusionX product listing page has a Product Filter form for filtering products by price, color, brand and country of origin and various other category specific attributes.

This post explains the mechanism behind the product listing and filtering features.

Below diagram show the structure and flow of the product filtering system.

![Diagram of the structure of product listing request](https://res.cloudinary.com/doyu4uovr/image/upload/s--bndmsW_f--/b_rgb:ffffff,f_auto/v1689141920/FusionX/productlist_boh1ou.svg)

Lets take a simple request to the shop's T-shirt section: `/shop?category=camxts`
1. A GET request is sent to `/shop?category=camxts` and makes it way to the `controller/shopController.js`

2. The `shopController`, instantiates the `ProductFilter` class. This class gathers unique values for specs and type on the product_variants collection.

3. `ProductFilter.getFilter` method returns these unique values, which can then be used to generate the product filter form on the front end.
> ```javascript
> // Example output from ProductFilter.getFilter()``
> {
>   type: { size: [ 'L', 'M', 'S', 'XL', 'XXL' ] },
>   specs: {
>     basecolor: [
>       'Black',  'Blue',
>       'Brown',  'Green',
>       'Red',    'White',
>       'Yellow'
>     ],
>     brand: [ 'Apollo', 'Carhartt', 'Dickies', 'Hanes', 'Russell', 'Urbano' ],
>     material: [ 'Cotton', 'Polyester' ],
>     origin: [ 'China', 'India' ]
>   }
> }
> ```
4. `ProductFilter.parseQueryString` takes the `req.query` object as parameter and returns a sanitized object that can used to query the database. By default, products are sorted by the _id field and in descending order.
> ```javascript
> // output of ProductFilter.parseQueryString({ category: 'camxts' })
> {
>   specsLength: 0,
>   typeLength: 0,
>   sortBy: '_id',
>   sort: -1,
>   category: 'camxts'
> }
>
> /* 
> output of ProductFilter.parseQueryString({
>   size: 'M',
>   basecolor: [ 'Green', 'Red' ],
>   category: 'camxts',
>   by: '_id'
> }) 
> */
> {
>   specsLength: 1,
>   typeLength: 1,
>   sortBy: '_id',
>   sort: -1,
>   category: 'camxts',
>   type: { size: 'M' },
>   specs: { basecolor: [ 'Green', 'Red' ] }
> }
> ```
5. The `specsLength` and `typeLength` fields from the above, denote the length of the `type` and `specs` field on the sanitized object. If the length of either is greater than 1, we will need an aggregation query to get the product lists. Else a normal query will suffice.

6. We use a helper function `compileProductQuery` from `model.js` which takes the sanitized query object and generates a query.
> ```javascript
> // Output of compileProductQuery for request /shop?category=camxts
> { qty: { '$gt': 0 }, z_index: 1, sku: { '$regex': 'camxts' } }
>
> // And here is the final query made to Mongodb
> db.collection("product_variants").find(
>   { qty: { $gt: 0 }, z_index: 1, sku: { $regex: "camxts" } },
>   {
>     limit: 10,
>     sort: { _id: -1 },
>     projection: { href: 1, image: { $first: "$images" }, title: 1, price: 1 },
>   }
> );
> ```

## More Complex Filtering with Aggregation pipeline
For a request like /shop?basecolor=Green&basecolor=Red&brand=Dickies&brand=Hanes&category=camxts&by=_id
```javascript
// req.query
{
  basecolor: [ 'Green', 'Red' ],
  brand: [ 'Dickies', 'Hanes' ],
  category: 'camxts',
  by: '_id'
}

// Sanitized query
{
  specsLength: 2,
  typeLength: 0,
  sortBy: "_id",
  sort: -1,
  category: "camxts",
  specs: {
    basecolor: ["Green", "Red"],
    brand: ["Dickies", "Hanes"],
  },
}
```
As we can see, the `specsLength` on the sanitized query is greater than 1. We will use another helper function `compileProductPipeline` to get our aggregation pipeline.
```javascript
// Output of compileProductPipeline
[
  {
    $match: {
      sku: { $regex: "camxts" },
      qty: { $gt: 0 },
      "specs.v": ["Green", "Red"],
    },
  },
  { $match: { "specs.v": ["Dickies", "Hanes"] } },
  { $sort: { _id: -1 } },
  { $limit: 10 },
  { $project: { href: 1, image: { $first: "$images" }, title: 1, price: 1 } },
]

// Our final aggregation pipeline
db.collection("product_variants").aggregate([
  {
    $match: {
      sku: { $regex: "camxts" },
      qty: { $gt: 0 },
      "specs.v": ["Green", "Red"],
    },
  },
  { $match: { "specs.v": ["Dickies", "Hanes"] } },
  { $sort: { _id: -1 } },
  { $limit: 10 },
  { $project: { href: 1, image: { $first: "$images" }, title: 1, price: 1 } },
]);
```

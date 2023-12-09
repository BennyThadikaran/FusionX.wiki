FusionX has been designed to support diverse product categories from Electronics to Clothing without little to no code changes.
 
The products are structured into 3 collections: `products`, `product_variants`, `variant_info`

It follows the convention of single parent product and multiple child variants.

### Products collection
```javascript
{
   _id: 'ObjectID',
   href: 'String',
   product_code: 'String',
   title: 'String'
}
```
The product collection holds the Parent document and contains generic information about the product. 

The `product_code` is unique for each document in the collection and provides an easy way to lookup all parent products.

This collection is currently not directly utilized within the app.

### Product_variants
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

The `specs` field hold the other attributes useful in querying and filtering like the `Brand`, `Country Of Origin` and `BaseColor` etc.

Both the `type` and `specs` field follow the [Attribute Pattern](https://www.mongodb.com/developer/products/mongodb/attribute-pattern/) and has been indexed to speed up queries.

`other_specs` field displays all other additional info about the product.

`info_id` field references a document in the `variant_info` collection. This collection holds product descriptions.

### Variant_info
```javascript
{
   '_id': 'ObjectID',
   'info': 'String'
}
```

### FusionX Product Category and Filter system
SKU is a 15 character code for example `EFACFRMIUY8E001`

It can be broken down as below:

| CATEGORY CODE | PRODUCT CODE | VARIANT CODE |
|---|---|---|
| EFACFR | MIUY8E | 001 |
| 6 CHARS A-Z | 6 CHARS ALPHANUM | 3 DIGIT ZERO PADDED |

VARIANT CODE starts at 1 and is zero padded. It increments for every new variant added.

PRODUCT CODE remains the same for all child variants.

CATEGORY CODE can be further broken down as below:

| MAIN CATEGORY | SUB CATEGORY | PRODUCT CATEGORY |
|---|---|---|
| EF | AC | FR |
| EXERCISE & FITNESS | ACCESSORIES | FOAM ROLLER |

This can be mapped as Exercise and Fitness > Accessories > Foam Roller

Below is how the child variants of `EFACFRMIUY8E` would look like

- **EFACFR MIUY8E 001**
- **EFACFR MIUY8E 002**
- **EFACFR MIUY8E 003**

Using only A-Z characters allows for upto 650 MAIN CATEGORY CODES.
 
### Querying with FusionX category system
This system allows for fast and easy querying of Product listings on MongoDb

**To list all products in Women's section**
```javascript
{
  sku: {
    $regex: "cawx";
  }
}
```
**To list all products in Men's T-shirts section**
```javascript
{
  sku: {
    $regex: "camxts";
  }
}
```
**To list all variants of a product with sku camxasa0sj6u002, we remove the last 3 digits i.e variant number**
```javascript
{
  sku: {
    $regex: "camxasa0sj6u";
  }
}
```
Finally below is all the product categories on FusionX

| CLOTHING & ACCESSORIES > MEN | CODE |
|---|---|
| Athletic Socks | CAMXAS |
| Shorts | CAMXSH |
| Track Pants | CAMXTP |
| T-Shirts | CAMXTS |
| Hoodies | CAMXHO |

| CLOTHING & ACCESSORIES > WOMEN | CODE |
|---|---|
| Athletic Socks | CAWXAS |
| Shorts | CAWXSH |
| Track Pants | CAWXTP |
| T-Shirts | CAWXTS |
| Active Wear | CAWXAW |

| EXERCISE & FITNESS > ACCESSORIES | CODE |
|---|---|
| Foam Rollers | EFACFR |
| Resistance Bands | EFACRB |
| Resistence Tubes | EFACRT |

In the next part, we discuss the [listing and filtering of products](Product-Database-Design-‐-Part-2)
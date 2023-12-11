## Contents
- [Initial setup](#initial-setup)
- [Available Python scripts](#available-python-scripts)
- [The Template Classes](#the-template-classes)
- [Generating a template file](#generating-a-template-file)
- [The Template file](#the-template-file)
- [Images in Template file](#images-in-template-file)
- [Create Product Category in Database](#create-product-category-in-database)
- [Add Products to Database](#add-products-to-database)

### Initial Setup

The folder `py_scripts` contain scripts for seeding the Mongodb database.

**Requires Python version >= 3.8**

Make sure to update your `src/.env` file with the `MONGO_CONN_STRING`.

Run the below code in your project folder. It creates a [python virtual environment](https://docs.python.org/3/tutorial/venv.html) and installs [pymongo](https://pypi.org/project/pymongo/)

```bash
py -m venv py_scripts
cd py_scripts
source bin/activate
pip install -r requirements.txt 
```

Make sure virtual environment is activated, before executing the scripts. Run `source bin/activate`

Once installed, you can run the scripts `py <scriptName>.py`.

`cd` into the `py_scripts/src`

### Available Python scripts

The below scripts are the main Python scripts.
 
**`addPincode.py`** - Adds ~19100 pincodes to the `pincodes` collection of your database.

**`addCategory.py`** - Add product category to the `product_categories` collection. These are used to generate breadcrumbs and shop navigation.

**`addProducts.py`** - Adds product listings to the database using the tsv (Tab Separated Values) template files in `tsv` folder.

**`addAdmin.py`** - Assigns `admin` role to an existing user in the `users` collection.

In addition, there are helper/utility scripts:

**`Model.py`** - It defines a helper class for connecting to the MongoDb database. It also parses the `src/.env` file for `MONGO_CONN_STRING`

**`Templates.py`** - Its defines the `BaseTemplate` class and three product category classes which inherit the BaseTemplate class.

### The Template classes
Template classes are defined in `py_scripts/src/Templates.py`

`BaseTemplate` class defines the mandatory columns that a template file must have. 

It runs validations on the file, before connecting to the database and performing insert operations to add products.

```python
class BaseTemplate(builtins.object)
 |  BaseTemplate(file: pathlib.Path, db: Model.Model)
 |  
 |  A base class for all product templates
 |  
 |  Child classes must implement:
 |  type_columns: Tuple(str, ...) - Required Attribute
 |      columns names for product variant options like size, color etc
 |  
 |  added_specs: Tuple(str, ...) - Optional Attribute
 |      Any additional column names to add to spec_columns
 |  
 |  added_other_specs: Tuple(str, ...) - Optional Attribute
 |      Any additional column names to add to other_specs_columns
 |  
 |  added_validations: callable - Optional method
 |      Any additional validations to be run on the file
 |  
 |  Methods defined here:
 |  
 |  __enter__(self)
 |  
 |  __exit__(self, exc_type, exc_value, exc_trace)
 |  
 |  __init__(self, file: pathlib.Path, db: Model.Model)
 |      Initialize self.  See help(type(self)) for accurate signature.
 |  
 |  generate_file(self)
 |      Generates a template file with the filename supplied in the contructor
 |  
 |  run(self)
 |      Run validations on the file and if error free,
 |      add products to the database
 |  
 |  ----------------------------------------------------------------------
 |  Data descriptors defined here:
 |  
 |  __dict__
 |      dictionary for instance variables (if defined)
 |  
 |  __weakref__
 |      list of weak references to the object (if defined)
 |  
 |  ----------------------------------------------------------------------
 |  Data and other attributes defined here:
 |  
 |  added_other_specs = None
 |  
 |  added_specs = None
 |  
 |  added_validations = None
 |  
 |  alpha_num = 'abcdefghijklmnopqrstuvwxyz0123456789'
 |  
 |  child_columns = ('price', 'mrp', 'qty', 'image1', 'image2', 'image3', ...
 |  
 |  other_spec_columns = ('weight', 'dimensions')
 |  
 |  parent_columns = ('listing_type', 'brand', 'title', 'category_code', '...
 |  
 |  spec_columns = ('origin', 'material', 'basecolor')
 |  
 |  type_columns = None
```

BaseTemplate is not used directly. It must be inherited by a category specific class.

I have defined 3 child classes in templates.py: `FoamRoller`, `Clothes`, and `ExerciseBands`

```python
class FoamRoller(BaseTemplate):
    type_columns = ('density',)
```
Child class must define the mandatory `type_columns` attribute set to a `tuple`. Whatever columns you define here must be added to the template file (which we discuss next).

### Generating a template file
Lets add a new category of `Mobiles` and add some mobile listings. We need to first define a template class in `Templates.py`

Browsing through Amazon i came up these attributes for my class.
```python
class Mobiles(BaseTemplate):
    type_columns = ("size", "color")
    added_specs = ("operating system", "screen size", "inbuilt storage")
    added_other_specs = ("cellular technology", "network service provider")
```
`type_columns` are the product options for the Mobiles.

`added_specs` are used to filter our products on the shop listing page. For example, filter Mobiles by `operating system` - Windows, Android or IOS.

`added_other_specs` contain everything else that is not filtered but provided users with additional information about the product.

Now that we defined our Mobile class let write a quick script to generate the template file.

Create a new file `generateTemplate.py` and import the Mobiles class from Templates.py
```python
from pathlib import Path
from Model import Model
from Templates import Mobiles

# current folder
DIR = Path(__file__).parent

# path to .env file
env_path = DIR.parent.parent / 'src' / '.env'

db = Model(env_path)

with Mobiles(DIR / 'tsv' / 'mobiles.tsv', db) as tmp:
    tmp.generate_file()
```
Make sure to activate python virtual environment before running the script. The `tsv` folder should now contain the `mobiles.tsv` file with all the defined columns.

### The Template file

When filling the template files there are few rules to consider:
- No Blank lines between listings.
- Every product listing must have only 1 parent listing and at least 1 child listing.
- `listing_type` must be `MAIN` for parent row and `SUB` for child row.

Most of the columns should be self explanatory.

Following the rules in [Product Database Design](Product-Database-Design#fusionx-product-category-and-filter-system) we can come up with a category code like:

Electronics (EL) > Mobile & Accessories (MA) > Mobiles (MO) and our result code is `ELMAMO`

GST can be filled on the parent row (applies to all child listings) or on the child listings individually.

### Images in Template file

For the image columns, lets assume your images are hosted on [Cloudinary](https://cloudinary.com), you have a image url like

`https://res.cloudinary.com/<cloud_name>/image/upload/<transformations>/<version>/<public_id>.<extension>`

We can take the first portion of the url, the part that will never change `https://res.cloudinary.com/<cloud_name>/image/upload/`

We add it to the `src/appConfig.js` under `imgUrl` key. The rest of the url can be added to the image columns in the template file.

The first image is the main image and will be displayed in product listing and product pages.

> FusionX is currently using https://placehold.co/ as the `imgUrl` which has its own image transformation syntax for defining image size etc. 
>
> If using a service like Cloudinary make sure to update the < transformations > part of the url in the `src/public/js` files
>
> This is defined in `src/public/js/app.js` in the `loadShopItems` function and `src/public/js/itemPage.js` in `updateImages` function

### Create product category in Database

We need to add product category to be displayed in shop navigation and breadcrumbs. We can use the `categories.csv` file in the `py_script/src` folder.

- Create a file called `mobile_category.csv` with the following fields: `category`, `code`, `desc`, `subcategory`
- We add the first row for our mobile categories with the following values: `Electronics`, `elmamo`, `Mobiles`, `Mobile & Accessories`

Below is the final `mobile_category.csv` file.
```
category,code,desc,subcategory
Electronics, elmamo, Mobiles, Mobile & Accessories
```
We pass the file as an argument to `addCategories.py`

`py addCategories.py mobile_category.csv`

### Add Products to Database

Once your `mobiles.tsv` file is updated with products and categories added, we need to add this to the database.

Edit the `addProducts.py` or write your own script as below:

```python
from pathlib import Path
from Model import Model
from Templates import Mobiles

DIR = Path(__file__).parent

if __name__ == '__main__':
    env_path = DIR.parent / '..' / 'src' / '.env'

    db = Model(env_path)

    with Mobiles(DIR / 'tsv' / 'mobiles.tsv', db) as tmp:
        tmp.run()
```

The file will be validated for errors and if all is fine the products will be added to the Database.
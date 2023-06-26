The folder `py_scripts` contain scripts for seeding the Mongodb database.

You must have atleast `python3` (preferably latest) installed to run these scripts.

Make sure to **update your src/.env file** with the MONGO_CONN_STRING.

**`addPincode.py`** - Adds ~19100 pincodes to the `pincodes` collection of your database.

**`addProducts.py`** - Adds product listings to the database using the tsv (Tab Delimited Values) template files in `tsv` folder.

Run the below code in your project folder. It creates a [python virtual environment](https://docs.python.org/3/tutorial/venv.html) and installs [pymongo](https://pypi.org/project/pymongo/)

```bash
python3 -m venv py_scripts
cd py_scripts
source bin/activate
pip3 install -r requirements.txt 
```

Once installed, you can run the scripts `python3 addPincode.py`.

Make sure you always activate the virtual environment before running the scripts with `source bin/activate`

### The Template classes
Template classes are defined in `py_scripts/src/Templates.py`

`BaseTemplate` class defines the mandatory columns that a template file must have. 

It runs validations on the file, before connecting to the database and performing insert operations to add products.

```python
class BaseTemplate(builtins.object)
 |  BaseTemplate(file, db)
 |  
 |  A base class for all product templates
 |  
 |  Child classes must implement:
 |  type_columns [Required Attribute, Tuple(str, ...)]:
 |      columns names for product variant options like size, color etc
 |  
 |  added_specs [Optional Attribute, Tuple(str, ...)]:
 |      Any additional column names to add to spec_columns
 |  
 |  other_added_specs [Optional Attribute, Tuple(str, ...)]:
 |      Any additional column names to add to other_specs_columns
 |  
 |  added_validations [Optional method]:
 |      Any additional validations to be run on the file
 |  
 |  Methods defined here:
 |  
 |  __enter__(self)
 |  
 |  __exit__(self, exc_type, exc_value, exc_trace)
 |  
 |  __init__(self, file, db)
 |      Initialize self.  See help(type(self)) for accurate signature.
 |  
 |  run(self)
 |      Run validations on the file and if error free,
 |      add products to the database
 |  ----------------------------------------------------------------------
 |  Data and other attributes defined here:
 |  
 |  added_specs = None
 |  
 |  added_validations = None
 |  
 |  alpha_num = 'abcdefghijklmnopqrstuvwxyz0123456789'
 |  
 |  child_columns = ('price', 'mrp', 'qty', 'image1', 'image2', 'image3', ...
 |  
 |  other_added_specs = None
 |  
 |  other_spec_columns = ('weight', 'dimensions')
 |  
 |  parent_columns = ('listing_type', 'brand', 'title', 'category_code', '...
 |  
 |  spec_columns = ('brand', 'origin', 'material', 'basecolor')
 |  
 |  type_columns = None


```

BaseTemplate is not used directly. It must be inherited by a category specific class.

I have defined 3 child classes in templates.py: `FoamRoller`, `Clothes`, and `ExerciseBands`

```python
class FoamRoller(BaseTemplate):
    type_columns = ('density',)
```
Child class must define the mandatory `type_columns` attribute set to a `tuple`. Whatever columns you define here must be added to the template file.

### Using the template files

The product template must have the following mandatory columns:

For the Parent listing: `listing_type`, `brand`, `title`, `category_code`, `href`, `image`, `gst`

For the Child Listing: `price`, `mrp`, `qty`, `image1`, `image2`, `image3`, `image4`, `image5`, `description`, `origin`, `material`, `basecolor`, `weight`, `dimensions`

Category specific, product option column can be added for each product class. For example, `clothes.tsv` has a `color` and `size` column.



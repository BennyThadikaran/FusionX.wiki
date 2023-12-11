## Clone repo and install dependencies

Clone the repo along with its submodules

```bash
git clone --recurse-submodules https://github.com/BennyThadikaran/FusionX.git
```

> If you cloned the repo without `--recurse-submodules`, run `git submodule update --init` to resolve.

Install the dependencies

```bash
cd FusionX;
npm install
```

## .env

Create a `.env` file in the `src` folder and add the `SESSION_SECRET`, `STORE_SECRET`, `MONGO_CONN_STRING`, `DOMAIN_NAME`
```
SESSION_SECRET=<YOUR SESSION SECRET>
STORE_SECRET=<YOUR STORE SECRET>
MONGO_CONN_STRING=<YOUR MONGO CONNECTION STRING>
DOMAIN_NAME=http://localhost:3000
```
**To generate the secret**, start a repl session in node and run:

```javascript
require("crypto").randomBytes(64).toString("hex");
```

`DOMAIN_NAME` is used to set CORS headers and can be left as above.

## Seed the database

At this point, you can start the server, but there is no data to display.

Open a terminal and navigate to the project root and follow the [initial setup](Using-Python-scripts#initial-setup).

Once done, run `py addPincode.py` to add postal data.

To add products as available on the live deployment, run the below scripts.

```bash
py addCategory.py categories.csv # add product categories

py addProducts.py # add products
```

To create your own products, see [Generating a template file](Using-Python-scripts#generating-a-template-file).

## Run Dev server

To start a development server with nodemon

```bash
npm run dev
```

Once the server is running, open your browser and visit `http://localhost:3000` to view the website.

## Create Admin user

Use the signup option on the website to create an account. Try loging in to make sure your account was created.

Once the account is created, open your terminal and navigate to `src/py_scripts` folder and run `addAdmin.py` passing the emailID used to create the account. This will assign the user with emailID a `role` of `admin`

```bash
# emailID must be quoted
py addAdmin.py 'admin@example.com
```
Re-login with the same emailID and hover the mouse over the user :bust_in_silhouette: icon. You should now see additional options to `create user` and `create blog post`.

## Run production server
To start a production server with bundled and minified javascript and css

```bash
# Make build.sh executable
chmod +x build.sh

# Run build.sh
./build.sh

# Copy .env to dist folder - ONLY REQUIRED WHEN RUNNING LOCALLY
cp src/.env dist/

# Start a production server
npm run start
```

`npm run build` is only meant for automated deployment to actual servers.

It adds an extra step `git submodule update --init` to pull and update the submodules prior to executing `build.sh`

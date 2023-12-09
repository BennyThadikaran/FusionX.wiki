## Clone repo and install dependencies

Clone the repo along with its submodules

```bash
git clone --recurse-submodules https://github.com/BennyThadikaran/FusionX.git
```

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

At this point, you can start the server, but there is no data to display. Follow the [initial setup](Using-Python-scripts#initial-setup) and run the `py addPincode.py` to add postal data.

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

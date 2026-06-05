Secrets API — Auth Methods

An Express server demonstrating four types of API authentication: no auth, basic auth, API key, and bearer token.

Auth methods covered

/noAuth — public endpoint, no credentials needed
/basicAuth — username + password via HTTP Basic Auth
/apiKey — API key passed as a query parameter
/bearerToken — JWT token in the Authorization header
Getting started

# 1. Clone and install

git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git

cd YOUR_REPO && npm install


# 2. Create .env

MY_USERNAME=your_username

PASSWORD=your_password

API_KEY=your_api_key

BEARER_TOKEN=your_bearer_token


# 3. Run

node index.js

Get your credentials at secrets-api.appbrewery.com

Tech stack

Node.js + Express
Axios
EJS
dotenv

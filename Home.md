# LTI Media Resources wiki

## App Architecture

File structure:

- 📁 .github
  - GitHub actions and Dependabot config are found here
- 📁 migrations
  - Mongo migration scripts
- 📁 public
  - Contains all images that the server will serve
- 📁 src
  - 📁 client
    - 📁 components
    - 📁 services
    - 📄 index.js
  - 📁 server
    - 📁 api
    - 📁 jobs
    - 📁 models
    - 📁 services
    - 📄 index.js
- 📄 constants.js
- 📄 .env.dist
  - When setting up the app locally, copy `.env.dist` to a new `.env` file, and fill in the values
  - Environmental variables, such as API URLs, logins, and tokens, should be included here, but left blank
  - Secrets and sensitive info should be prefixed with `SECRET_` so that git-secrets will prevent the details from being committed
- 📄 README.md
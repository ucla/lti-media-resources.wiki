# LTI Media Resources wiki

## App Architecture

File structure:

- 📁 .github
  - GitHub actions and Dependabot config are found here
- 📁 migrations
  - MongoDB migration scripts for setting up necessary db collections
- 📁 public
  - Contains all images that the server will serve
- 📁 src
  - 📁 client
    - 📁 components
      - Frontend React components
        - Code reused between different views should be separated into reusable components
        - Each folder name is the component name, with the main file in each folder being index.js
          - Supporting component .js files used only by the enclosing component should also be placed within the folder
    - 📁 services
    - 📄 index.js
  - 📁 server
    - 📁 api
      - Defines backend routes used by the frontend to retrieve data for display
    - 📁 jobs
      - Contains Node.js scripts for server jobs, such as those for updating the databases for Bruincast, Video Reserves, and Music Reserves records
    - 📁 models
      - Defines functions for querying and aggregating data directly from the database
    - 📁 services
      - Processes and formats data received from `/models` before passing it to `/api` routes
    - 📄 index.js
- 📄 constants.js
  - Defines constants for better organization and readability of parameters and variables such as mediaType, tab indices, and collection names
- 📄 .env.dist
  - When setting up the app locally, copy `.env.dist` to a new `.env` file, and fill in the values
  - Environmental variables, such as API URLs, logins, and tokens, should be included here, but left blank
  - Secrets and sensitive info should be prefixed with `SECRET_` so that git-secrets will prevent the details from being committed
- 📄 README.md
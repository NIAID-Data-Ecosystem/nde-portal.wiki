
## About the different environments

We have three instances for the portal.
- [Development](https://d3d1vy3voytpzm.cloudfront.net/): Used for internal review.
- [Staging](https://data-staging.niaid.nih.gov/): Ready for wider scope of review and last checks before moving to production.
- [Production](https://data.niaid.nih.gov/): Live production instance.

Each environment is configured in a `.env` file.
- Development [config](https://github.com/NIAID-Data-Ecosystem/nde-portal/blob/main/.env.dev)
- Staging [config](https://github.com/NIAID-Data-Ecosystem/nde-portal/blob/main/.env.staging)
- Production [config](https://github.com/NIAID-Data-Ecosystem/nde-portal/blob/main/.env.production)

Here is a rundown on how each environment is configured.

| Environment | NDE PORTAL URL                         | NDE API URL                                | STRAPI API URL                                                        |
| ----------- | -------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------- |
| Production  | https://data.niaid.nih.gov             | https://api.data.niaid.nih.gov/v1          | content: http://3.94.51.240/strapi <br/> assets: http://3.94.51.240   |
| Staging     | https://data-staging.niaid.nih.gov     | https://api-staging.data.niaid.nih.gov/v1  | content: https://data-staging.niaid.nih.gov/strapi <br/> assets: https://d3d1vy3voytpzm.cloudfront.net/strapi |
| Development | https://d3d1vy3voytpzm.cloudfront.net/ | https://api-staging.data.niaid.nih.gov/v1  | content: https://data-staging.niaid.nih.gov/strapi <br/> assets: https://d3d1vy3voytpzm.cloudfront.net/strapi |


**Note** The staging environment may use either the staging or production version of the NDE API depending on review requirements.

## About local development

To configure your local environment, follow the instructions in the `.env.example` [file](https://github.com/NIAID-Data-Ecosystem/nde-portal/blob/main/.env.example).

```
BASE_URL                      = The base url of the portal. Ex: http://localhost:[PORT] in dev mode.
GH_API_KEY                    = GitHub API key to access sources information. (needed in development mode)
NEXT_PUBLIC_GOOGLE_ANALYTICS  = Google analytics key to track user activity. (optional)
NEXT_PUBLIC_API_URL           = NDE API url. Ex: https://api.data.niaid.nih.gov/v1 or https://api-staging.data.niaid.nih.gov/v1
NEXT_PUBLIC_STRAPI_API_URL    = API URL to access Strapi cms content.
NEXT_PUBLIC_STRAPI_ASSETS_URL = API URL to access Strapi cms assets.
README_API_KEY                = README.io API key to access docs.
```
Environment variables that are preceded by `NEXT_PUBLIC` are accessible by the [client-side](https://nextjs.org/docs/pages/building-your-application/configuring/environment-variables#bundling-environment-variables-for-the-browser) and therefore should not contain sensitive information.

_Note that when developing locally, you will need to edit the `.env.local` file with sensitive information. While this file is in the `.gitignore` by default, please ensure that this file is ignored._


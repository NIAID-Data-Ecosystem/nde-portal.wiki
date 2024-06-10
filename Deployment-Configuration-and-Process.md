## Environments and their corresponding branches

Here is a rundown of each environment, its corresponding Portal URL, and the associated GitHub branch. Pushing changes to any of the branches listed below will initiate an automatic re-build and re-deployment of the application:

| Environment | NDE PORTAL URL                         | GitHub Branch      |                                          
| ----------- | -------------------------------------- | -------------------|
| Production  | https://data.niaid.nih.gov             | production         |
| Staging     | https://data-staging.niaid.nih.gov     | main               |
| Development | https://nde-dev.biothings.io           | dev                |

You can find additional information about [configuring your environment here](https://github.com/NIAID-Data-Ecosystem/nde-portal/wiki/Configuring-your-environment).

## GitHub Actions and Automatic Deployment

You can view the different [GitHub Actions here](https://github.com/NIAID-Data-Ecosystem/nde-portal/tree/main/.github/workflows).

When you push a commit to any of the specified branches, automatic deployment executes the following build and testing commands:

* `yarn run build`: Compiles the application for production.
* `yarn run serve`: Serves the compiled application.
* `yarn run test`: Runs the test suite to ensure code quality and functionality.

You can also run these commands locally. Be aware that the deployment will fail if any of these commands fail.

## Skipping tests

Some tests depend on external factors that may be beyond our control. For example, the "Check for broken links" test will fail if a link in a source is broken.

Although it is not recommended, you can choose to ignore any failing tests by adding 'skip test' to the commit message. This will cause the build to bypass any failed tests. For more details, refer to the [deploy_prod.yml file on GitHub](https://github.com/NIAID-Data-Ecosystem/nde-portal/blob/main/.github/workflows/deploy_prod.yml#L31C58-L31C69).

## Updating STRAPI Content

For most STRAPI content, changes made in the STRAPI CMS will automatically appear in the portal without requiring any code changes.

However, if the content update involves creating a new route (such as a dynamic page under featured/ or documentation/), you will need to trigger a re-build. For example, if you add a feature page called “Spotlight on Source” with the slug /featured/spotlight-on-source in the STRAPI CMS, you must initiate a re-build. During this build process, the new route will be generated. No code changes are needed for this process.

Additional information about [STRAPI dynamic routes](https://github.com/NIAID-Data-Ecosystem/nde-portal/wiki/Strapi-Content#dynamic-routes).

#### Steps:
1. Navigate to the [actions](https://github.com/NIAID-Data-Ecosystem/nde-portal/actions) tab. Find the last deployment on the desired branch.
![image](https://github.com/NIAID-Data-Ecosystem/nde-portal/assets/25373313/b19d0883-2493-4024-98e6-34d72e83cb08)

2. Click on re-run all jobs.
![image](https://github.com/NIAID-Data-Ecosystem/nde-portal/assets/25373313/41ec211b-1a13-4e5d-99f7-1934bc8e2cff)



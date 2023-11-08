We use [Strapi](https://docs.strapi.io/), a content management system (CMS), to manage some NDE content. The [NDE Strapi CMS](https://strapi.nde.biothings.io/admin/) is currently used to manage the content for our news, events, and documentation. 

## Requesting an account

To change the content, you will need to request an account from the NDE team. Once approved you can access your admin account [here](https://strapi.nde.biothings.io/admin/).

## Publication states

Content in Strapi has two publication states: draft or publish. The [dev](https://nde-dev.biothings.io/) and [staging](https://data-staging.niaid.nih.gov/) instances of the portal queries and displays both the draft and published content from the Strapi API. This allows users of our CMS to view what their content would look like live as they update it.

When the content is ready to be migrated to production, simply update the publication state from `draft` to `publish`. The [production](https://data.niaid.nih.gov/) instance of the portal only displays `published` content. 

Note that once something is `published`, you can return it to `draft` mode if desired. This would be useful in the case that a user wants to retract an item from being displayed in production.

## Configure your environment

Configuration information across instances is available [here](https://github.com/NIAID-Data-Ecosystem/nde-portal/wiki/Configuring-your-environment).

## Dynamic routes

For content that generates new pages using [Next.js dynamic routes,](https://nextjs.org/learn-pages-router/basics/dynamic-routes), a re-build is necessary in order to generate the page and view the content. This is the case with documentation pages which are dynamically created during the build process. For example, if a user wants to create a new piece of documentation content title `Use Cases`, they will need to trigger a re-build which will then create a new route `/docs/use-cases` that renders this new content. If a user wants to create a new documentation page or remove a documentation page, they will need to trigger a re-build. 

However, when existing content is updated and published on the NDE Strapi CMS, the content will dynamically render on the portal without needing to trigger a re-build.

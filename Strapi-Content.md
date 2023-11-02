We use [Strapi](https://docs.strapi.io/), a content management system (CMS), to manage some NDE content. The [NDE Strapi CMS](https://strapi.nde.biothings.io/admin/) is currently used to manage the content for our news, events, and documentation. 

## Requesting an account

To change the content, you will need to request an account from the NDE team. Once approved you can access your admin account [here](https://strapi.nde.biothings.io/admin/).

## Publication states

Content in Strapi has two publication states: draft or publish. The [dev](https://nde-dev.biothings.io/) and [staging](https://data-staging.niaid.nih.gov/) instances of the portal queries and displays both the draft and published content from the Strapi API. This allows users of our CMS to view what their content would look like live as they update it.

When the content is ready to be migrated to production, simply update the publication state from `draft` to `publish`. The [production](https://data.niaid.nih.gov/) instance of the portal only displays `published` content. 

Note that once something is `published`, you can return it to `draft` mode if desired. This would be useful in the case that a user wants to retract an item from being displayed in production.

## Configure your environment

Configuration information across instances is available [here](https://github.com/NIAID-Data-Ecosystem/nde-portal/wiki/Configuring-your-environment).
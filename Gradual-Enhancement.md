## Why Gradual Deployment?

The goal of this project is to provide a clear path for gradual enhancement during the migration of Rails ERB files to React. By gradual enhancement, we mean the following.

1. The migration should not be disruptive for the end-user. There should be no noticeable degradation of UX.
1. The migration should not be disruptive for search engines. The SEO scores and rankings should be maintained at the very least.
1. The migration should be gradual and performed over many stages. Deployment should not be a highly risky "Big Ban" event.

## The features that enable Gradual Deployment

Website migrations following the guidelines of the current project will possess the following characteristics, which will enable you to perform Gradual Deployment.

1. Common authentication mechanism between Next.js pages and Rails ERB pages
1. Same URLs
1. Fully rendered HTML on first load (SSR or SSG)

## What a Gradual Deployment project will look like

1. Build the foundation for migration. i.e. setting up the Next.js server and the deployment workflow.
1. Migrate and deploy the first few pages. Deploy to production and gather feedback.
1. Continue migration and deployment of all necessary pages, incorporating lessons learned from previous deploys.
1. Once all the necessary pages have been converted to Next.js, then use Next.js features to make them better.

In addition to enabling Gradual Deployment, this project also provides helper functions to speed up migration. Therefore, you should be able to complete the first 3 steps rapidly.

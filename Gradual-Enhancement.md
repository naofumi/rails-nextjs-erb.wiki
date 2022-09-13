## Why Gradual Enhancement?

The goal of this project is to provide a clear path for gradual enhancement during the migration of Rails ERB files to React. By gradual enhancement, we mean the following.

1. The migration should not be disruptive for the end-user. There should be no noticeable degradation of UX.
1. The migration should not be disruptive for search engines. The SEO scores and rankings should be maintained, and preferably improved.
1. The migration should be gradual and performed over many stages. Enhancement should not be a highly risky "Big Bang" event.

## Requirements for Gradual Enhancement

1. Common authentication mechanism between Next.js pages and Rails ERB pages
1. Same URL
1. Fully rendered HTML on first load (SSR or SSG)

## What a Gradual Enhancement project will look like

1. Migrate and deploy the first few pages. Deploy to production and gather feedback.
1. Continue migration and deployment of all necessary pages, incorporating lessons learned from previous deploys.
1. Once all the necessary pages have been converted to Next.js, then make the pages better.

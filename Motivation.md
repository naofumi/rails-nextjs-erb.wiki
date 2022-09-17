This repository is a demo project demonstrating integration of Next.js and Ruby on Rails using a BFF (Backend For Frontend) architecture.

The aim is to enable the developer to easily transition between a Next.js front-end and a Ruby on Rails ERB front-end, while maintaining the same URLs and user experience. The developer will be able to swap technologies on individual pages without any externally observable differences.

This capability should enable the developer to gradually migrate a website built with ERB technology to one based on React, or vice versa. Instead of a "Big-bang" style release, the developer can release each page as it is ready, one by one. A discussion of the [general capabilities provided by Next.js for a gradual migration](https://nextjs.org/docs/migrating/incremental-adoption#rewrites) is given in the official documentation. This project additionally provides specific steps and helper libraries to move assist moving forward on this journey, as well as a demonstration of how smooth the process can be.

Some of the things that we focus on are;

1. **SEO:** The web pages must be generated with either SSR or SSG -- on the first request, the server has to send a fully generated HTML page to the client.
1. **URLs:** We will make a maximum effort not to change URLs -- the URLs for the ERB pages and the React pages have to stay the same.
1. **Authentication:** Authentication must be seamless between the ERB pages and the React pages.
1. **Ease of transition:** The developer experience of re-writing ERB pages to React has to be as pleasant as possible. The custom code required to write React pages has to be minimal.
1. **Front-end friendliness:** Neither the Front-end nor the Back-end should be forced to make compromises. Both should be able to work in a development environment that is optimised for their comfort.

SEO is hugely significant since for a large number of websites, SEO is essential for building and maintaining the business -- earning money. Therefore, in many cases, SEO is a must. URL changes will also impact SEO so it is imperative that these do not change.

If the URLs were to change, then ensuring that there are no internal broken links may lead to nightmare situations, especially if you are changing many different pages. Keeping the URLs (at least the GET URLs) the same, regardless of whether the pages are built in Rails ERB or React, will greatly reduce complexity.

We also aim to provide generic libraries to make the transition as smooth as possible. In particular, we will provide libraries to simplify sending and receiving information from the API server.

Note that although the primary focus is to enable smooth transitions, this should also help new organise new projects.

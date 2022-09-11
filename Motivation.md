This repository is a demo project demonstrating integration of Next.js and Ruby on Rails using a BFF (Backend For Frontend) architecture.

The aim is to enable the developer to easily transition between a Next.js front-end and a Ruby on Rails ERB front-end while maintaining the same URLs and user experience. The developer will be able to swap technologies on individual pages without any externally observable differences.

This capability should enable the developer to gradually migrate a website built with ERB technology to one based on React, or vice versa. Instead of a "Big-bang" style release, the developer can release each page as it is ready, one by one. A discussion of the [general capabilities provided by Next.js for a gradual migration](https://nextjs.org/docs/migrating/incremental-adoption#rewrites) is given in the official documentation. This project additionally provides specific steps and helper libraries to move forward on this journey, as well as a demonstration of how smooth the process can be.

Some of the things that we focus on are;

1. **SEO:** The web pages must be generated with either SSR or SSG -- on the first request, the server has to send a fully generated HTML page to the client.
1. **URLs:** We will make a maximum effort not to change URLs -- the URLs for the ERB pages and the React pages has to stay the same.
1. **Authentication:** Authentication must be seamless between the ERB pages and the React pages.
1. **Ease of transition:** The developer experience of re-writing ERB pages to React has to be as pleasant as possible. The custom code required to write React pages has to be minimal.
1. **Front-end friendliness:** Front-end developers often must work within a back-end framework and a programming language which they are not familiar with. This causes stress. It would be better for the front-end team to work within a self-contained environment, tailored and designed for their needs, in a programming language that they fully understand.

SEO is hugely significant since for a large number of websites, SEO is essential for building and maintaining the business -- earning money. In many cases, SEO will be the un-negotiable, absolute top priority. URL changes will also impact SEO so it is imperative that these do not change.

Ease of transition is a complicated topic. However, it is my observation that a large proportion of the complexity in React projects is in form management. The complexity arises from sources such as controlled components that tie DOM changes to internal state, validation, global state management libraries like Redux, the need to convert form data to JSON, and a general lack of a standardised methodology. This is in stark contrast to form management in ERB, which may not be as dynamic as a React controlled form, but on the other hand, is extremely simple. Therefore, within the current project, we will strive to make React form management similar to ERB, and hence much simpler. The hope is to make it possible to transition ERB to React with minimal additional JavaScript code.

URLs also play a role in easing the transition. If the URLs were to change, then ensuring that there are no internal broken links may lead to nightmare situations, especially if you are changing many different pages. Keeping the URLs (at least the GET URLs) the same regardless of whether the pages are built in Rails ERB or React, will greatly reduce the quality control burden.

The current project uses Next.js to manage React, and Ruby on Rails for ERB and the API. We also plan to investigate the same approach with other technologies, including Laravel and potentially Remix run.
## Authentication

We inherit the cookie-based authentication used for the Rails ERB pages.

In a regular Rails ERB app, authentication tokens will be issued by the Rails server and stored in the session. Cookies are the key to storing and accessing authentication tokens.

### Authentication for API requests from the Next.js server (SSR)

**Situation**

When API requests are sent from the Next.js server to the Rails server inside `getServerSideProps()` or `getStaticProps()`.

**How authentication works**

Fetch requests from the Next.js server will not carry cookie-related information since they have not originated on the browser. We use the apiGetProps() and the apiGetMultiple() functions. Both have code that passes-through cookie information between the browser and the Rails server. As a result, authentication works fine.

### Authentication for non-GET requests from the browser (forms)

**Situation**

When the browser sends a non-GET request from a form.

**How authentication works**

The requests are sent, as is, to the Rails API server using the `rewrite()` function. All cookie information is maintained and therefore authentication will work without any additional work.

### Static pages && SSG

Although authentication for static pages is possible, it is complex. Converting them to SSR is probably simpler.

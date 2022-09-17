## Authentication

We inherit the cookie-based authentication used for the Rails ERB pages. Pages build in Next.js will simply use what Rails already has.

In a regular Rails ERB app, authentication tokens will be issued by the Rails server and stored in the session. Cookies are the key to storing and accessing authentication tokens. We provide some helpers that allow Next.js pages to use this system.

As a results, Next.js pages do not have to even think about authentication. No extra work is necessary.

### Authentication for API requests from the Next.js server (SSR)

**Situation**

When API requests are sent from the Next.js server to the Rails server inside `getServerSideProps()` or `getStaticProps()`.

**How authentication works**

Fetch requests from the Next.js server will not carry cookie-related information since they have not originated on the browser. We use the apiGetProps() and the apiGetMultiple() functions which wrap regular fetch calls. Both have code that passes-through cookie information between the browser and the Rails server. As long as you use these functions, authentication works fine.

### Authentication for non-GET requests from the browser (forms)

**Situation**

When the browser sends a non-GET request from a form.

**How authentication works**

The requests are sent, as is, to the Rails API server using the `rewrite()` function. Since `rewrite()` maintains all cookie information, authentication will work without any additional work.

### Static pages && SSG

Although authentication for static pages is possible, it is complex. Converting them to SSR is probably simpler.

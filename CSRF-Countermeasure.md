## CSRF counter measures

Cookie-base authentication is susceptible to CSRF attacks. The best way to counter CSRF is to issue authentication tokens per-session or per-page. Typically, these authentication tokens are sent on every non-GET request, and are verified by the server before allowing changes on the server.

We have provided a `CsrfToken` component that you can embed in any form to send authentication tokens with your non-GET requests. When the `CsrfToken` is loaded, it will send a request to the server for an authentication token. It will then embed the token in an `<input type="hidden">` HTML tag so that it will be picked up by form submission.

The server endpoint providing the authenticity token will need to be provided in the Rails app.

The `CsrfToken` component will send an extra request to the server. However, since Rails does not touch the database when generating authentication tokens, this will barely increase server load. Furthermore, since the request is made asynchronously, the user will experience no additional lag.

The benefit of a `CsrfToken` component that requests authentication tokens on the client-side, is that, in addition to SSR pages, it can also be embedded in static pages rendered without any props or with `getStaticProps()` and still generate fresh authentication tokens.

Note that the `FormTo` and `ButtonTo` components that we have provided include an embedded `CsrfToken`. We recommend that you use these helpers if possible, since these will handle everything for you.

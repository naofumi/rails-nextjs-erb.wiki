The Next.js server acts as a BFF (Backend For Frontend). The following describes what this means for each type of request. Note that we describe a typical request flow, but you can change this if you wish.

### A GET request for a page served by Next.js

For example, assume that the browser accesses `http://localhost:3000/categories` and in your Next.js project directory, you have a file `/pages/categories/index.js` for this page.

In this case, the following will happen.

1. The browser request `GET /categories` will be received by the Next.js server on the `next` container and routed to the file `/pages/categories/index.js`.
1. Assuming that the `/pages/categories/index.js` file is for SSR and contains a `getServerSideProps()` function, we will typically send a request to `GET http://web:3000/categories` inside `getServerSideProps()` to retrieve information about the categories.
1. The `GET http://web:3000/categories` request will be sent from the Next.js server (`next` container) to the Rails server (`web` container). Rails will return a JSON response back to the Next.js server and it will in turn generate server-side rendered HTML which is then sent to the browser.

### A GET request for a page not served by Next.js

For example, assume that the browser accesses `http://localhost:3000/categories` and in your Next.js project directory, you **DO NOT** have the file `/pages/categories/index.js`. Also assume that the Rails server returns ERB generated HTML from the `GET /categories` endpoint.

In this case, the following will happen.

1. The browser request `GET /categories` will be received by the Next.js server on the `next` container. However, since `/pages/categories/index.js` does not exist, Next.js will not process this request.
1. Instead, due to the `rewrites()` statement in `nextjs/next.config.js` (see below), the Next.js server will delegate the request to the Rails server (`web` container). This is commonly called a reverse proxy.
1. Since the Rails server can handle `GET /categories` requests, it will generate an HTML response and send this back to the Next.js server, which it will in turn send this as is to the browser.

**nextjs/next.config.js**

```js
  // https://nextjs.org/docs/migrating/incremental-adoption#rewrites
  async rewrites() {
    return {
      // After checking all Next.js pages (including dynamic routes)
      // and static files we proxy any other requests
      fallback: [
        {
          source: '/:path*',
          destination: `http://web:3000/:path*`,
        },
      ],
    }
  },

```

### A non-GET request from the browser on a React generated page

For example, assume that the browser is displaying the page `http://localhost/categories/1/edit` which was generated from the file in `/nextjs/pages/categories/[cid]/edit.js`. On this page, the user has entered information into the form and has pressed the submit button.

This should be processed as follows.

1. The form should have the following attributes -- `<form action="/api/categories/1" method="PATCH" onSubmit={handleSubmit}>`
1. The `handleSubmit()` function should look like the code below. In summary, the `handleSubmit()` function will hand over form processing to the `submitForm()` function, sending in the form DOM element as an argument.
1. The `handleSubmit()` function will send a PATCH request with the form data to `http://localhost:3000/api/categories/1`. Note that this request is sent to `http://localhost:3000` (the Next.js server on the `next` container) and not directly to the Rails server.
1. The Next.js server will receive the request for `PATCH /api/categories/1`. However, since it does not have a route for `/api/categories/1`, it will hand it over to the Rails server (`web` container) due to the `rewrites()` function in `nextjs/next.config.js` (see above).
1. The Rails server will receive `PATCH /api/categories/1`. After updating the database, it will send back a JSON response to the Next.js server. The Next.js server will in turn, send the response as is to the browser.
1. The browser will receive the JSON response and process it in either of the `success` or `failure` callbacks.

**nextjs/pages/categories/[cid]/edit.js**

```js
  const handleSubmit = async (event) => {
    event.preventDefault()

    submitForm({
      form: event.target,
      success: (response, jsonResult) => {
        router.push(`/categories/${jsonResult.id}`)
      },
      failure: (response, jsonResult) => {
        setErrors(jsonResult)
      }
    })
  }
```

#### Important notes

1. The form action is directed to the Next.js server (on `http://localhost:3000`) and not towards the Rails server (on `http://web:3000`). This is because, in production, we will not expose the Rails server to the Internet. We hide the Rails server mainly because we don't want to confuse search engines with multiple ports.
1. With a regular Rails ERB setup, the form action would point to `/categories/1` and not to `/api/categories/1`. This is the one place where we are not able to maintain the same URLs -- non-GET requests will have to point to a different URL. The reason for this is because the Next.js server does not differentiate between different methods, and will try to process the PATCH request using the `/nextjs/pages/categories/[cid].js` file (if it exists). Since this file cannot manage non-GET methods, it will fail. This means that we cannot rely on the Next.js server routing system to ignore the non-GET request and delegate it to the Rails server, and so we need to specify a route that the Next.js server will not recognise at all. Configuring the Rails server to receive requests on both `/categories/1` and `/api/categories/1` using the same controller can be achieved with the following configuration.

**config/routes.rb**
```ruby
  ...

  scope '/api', as: 'api', constraints: {format: 'application/json'} do
    resources :categories
  end

  resources :users

  ...
```

### A non-GET request from the browser on a ERB generated page

The same discussion as above applies to ERB generated pages as well (which is understandable since React generated HTML and ERB generated HTML are identical after being rendered in the browser).

Therefore ERB generated pages will have to be re-written to point to `/api/categories/1` and not `/categories/1`. This can typically be done very simply as show below. Note the addition of `:api` to the `model` argument.

Importantly, requests to `/api/categories/1` and `/categories/1` will be handled identically by the same `CategoriesController`. Unless you have code that specifically looks up the request URL, you should be able to safely rewrite all your forms without introducing errors, including the ones that do not yet have pages re-written in React.

```erb
<%= form_with(model: [:api, category]) do |form| %>
...
<% end %>
```

### Authentication

We inherit the cookie-based authentication used for the Rails ERB pages. The scheme is as follows.

1. In a regular Rails ERB app, authentication tokens will be issued by the Rails server and stored in the session. In the case of the default SessionCookieStore, the session information will reside in a http-only cookie that is signed and encrypted. In the case of other CookieStores, the session identifiers will again be stored in cookies. In all cases, cookies will be the key to storing and accessing authentication tokens.
1. In the current project, it is imperative that the Next.js pages and the Rails ERB pages share the same authentication mechanism. Therefore, both pages will use cookies to access authentication tokens.
1. For page that are sent from the browser and are directed to the Rails server via the Next.js `rewrite()` mechanism, there is nothing to do. `rewrite()` will pass-through all cookie-related information and therefore authentication will work fine.
1. For requests that are sent to the Rails server via `getServerSideProps()` or `getStaticProps()` from the Next.js server, these will not carry cookie-related information since they have not originated on the browser. In the `apiGetProps()` and `apiGetMultiple()` functions, we have code that passes-through cookie information between the browser and the Rails server. As a result, authentication works fine as long as we use these functions.

#### Notes

Many SPAs authenticate using JavaScript inside the browser and store authentication tokens in either localStorage (which is frowned on by some experts) or browser memory. However, this is incompatible with ERB authentication schemes which store the tokens in http-only cookie-based sessions.

As a result, users will have to login at least twice per session as they cross from Next.js pages to ERB. We consider this degradation in UX to be unacceptable.

### CSRF measures

Cookie-base authentication is susceptible to CSRF attacks. The best way to counter CSRF is to issue authentication tokens per-session or per-page. Typically, these authentication tokens are sent on every non-GET request, and are verified by the server before allowing changes on the server.

We have provided a `CsrfToken` component that you can embed in any form to send authentication tokens with your non-GET requests. When the `CsrfToken` is loaded, it will send a request to the server for an authentication token. It will then embed the token in an `<input type="hidden">` HTML tag so that it will be picked up by form submission.

The server endpoint providing the authenticity token will need to be provided in the Rails app.

The `CsrfToken` component will send an extra request to the server. However, since Rails does not touch the database when generating authentication tokens, this will barely increase server load. Furthermore, since the request is made asynchronously, the user will experience no additional lag.

The benefit of a `CsrfToken` component that requests authentication tokens on the client-side, is that, in addition to SSR pages, it can also be embedded in static pages rendered without any props or with `getStaticProps()` and still generate fresh authentication tokens.

### No JavaScript

Some of the Next.js and Remix documentation boast that functionality is maintained even without JavaScript on the browser. However, in this project, we do not aim for this.

There are two features described above that will not work without JavaScript. There are no current plans to provide a no-JavaScript workaround for these.

1. Redirection after form submission.
1. CSRF authenticity token generation.

Our goal is to reduce the amount of custom code necessary to replicate a Rails ERB app in Next.js. In combination with SSR, this often results in cases where JavaScript is not needed for basic functionality. However this is a fortunate by-product and not the goal.

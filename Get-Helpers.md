## API request handling

We also provide functions to simplify sending API requests and error handling. Again, since the main objective of this project is initially replicate Rails ERB functionality, we do not provide caching or retry capabilities to compensate for network inefficiencies. Indeed, these features may be less essential since the API requests inside `getServerSideProps()` will go through inter-data centre networks that are fast and highly reliable, potentially making retries and caching unnecessary.

Although not as severe as the form situation, React code for fetching API responses is also often repetitive and located in multiple files. Again, our aim is to make this simpler.

### apiGetProps()

```js
export async function getServerSideProps (context) {
  return apiGetProps({
    context: context,
    url: 'http://web:3000/api/categories',
    options: {},
    success: (response, categories) => {
      return {
        props: {
          categories,
          breadcrumbs: [{name: 'Categories', href: '/'}],
          actionButton: {url: "/categories/new", text: "New Category"}
        }
      }
    }
  })
}
```

`apiGetProps()` serves the simple function of fetching JSON from an API server. Inside the `success` callback, you can modify the props that you send to the component for display.

...
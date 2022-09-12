## Form handling

There are many ways to different ways to handle forms in React.

The React official documentation recommends the usage of [Controller Components](https://reactjs.org/docs/forms.html#controlled-components). On the other hand, the [Next.js documentation on forms](https://nextjs.org/docs/guides/building-forms) mostly discusses non-Javascript techniques. Even the Javascript form section uses uncontrolled components in contrast to React's official recommendation. Furthermore, the most popular form validation library, [React Hook Form](https://react-hook-form.com) also seems to recommend non-controlled components.

Furthermore, the React projects that I seen contain a lot of code specific for each single form. Typically I see 3 to 4 files specific to a single form, and this is true even for very basic forms with only two `<input type=text>` fields. This is very different from sending forms in Rails ERB. With Rails ERB, you typically only have form related code in a single location on a single view file. Even better, the forms for POST and PATCH/PUT requests are consolidated into a single `form_with` helper function so you end up using only 1 file of code per 2 forms.

This is problematic when converting Rails ERB templates to React. Our primary goal is to replicate basic Rails functionality and therefore the complexity should be similar. It does not make sense to add several times more complexity for the same functionality.

Here I have provided a set of functions that allow you to write React forms with as little extra code as possible. These are sufficient to provide the same functionality as Rails ERB forms.

### submitForm()

```jsx
export default function EditCategory ({category, breadcrumbs, actionButton}) {
  const router = useRouter()
  const [ errors, setErrors ] = useState([])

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

  return (
  	  ...
      <form onSubmit={handleSubmit} action={`/api/categories/${category.id}`} method="PUT">
        <CsrfToken />
        <label htmlFor="name">
          Name
        </label>
	    <input
	      type="text"
	      name="category[name]"
	      id="name"
	      defaultValue={category.name}
	    />
        <label htmlFor="name">
          Description
        </label>
        <textarea
          name="category[description]"
          id="description"
          rows={5}
          defaultValue={category.description}
        />
        <button type="submit">
          Save
        </button>
      </form>
     ...
  )
}
```

The above is the code for sending a form. (The `category`, `breadcrumbs`, `actionButton`) are
provided through a `getServerSideProps()` function that is not shown).

1. `submitForm()` is a generic function that handles the display of a progress loader and errors. No extra code is necessary to handle these.
1. We use the `name` attribute in the `<input>` tag to codify the data structure that we wish to send. This enables us to completely omit the code required to convert the values into a JSON structure. In this example, we are sending values that would be decoded as `{category: {name: [name_value], description: [description_value]} }` on the server. This format has been described in the [Rails Guide](https://guides.rubyonrails.org/action_controller_overview.html#hash-and-array-parameters) and similar coding is available for PHP as well.
1. We are sending POST data in the HTTP body that is formatted in `application/x-www-form-urlencoded` as opposed to `application/json`. The former is native to the browser and therefore no extra work is necessary to send forms in this format. Combined with the former item, this makes preparation of the form data for sending totally unnecessary.
1. This form is an uncontrolled component. `<input>` tags do not have to update state via callback functions.
1. Client side validation can be handled by HTML5 validation features, or by separate JavaScript callbacks that can be bound to the form via event listeners. This is not shown here.

One feature of `submitForm()` is that client-side code defines the response to successful and failed requests. In Rails ERB code (and also in Inertia.js), server-side code is responsible for determining where to redirect after a success, or how to show errors. In our `submitForm()`, the client decides, giving the front-end team maximum flexibility over the UI without having to touch the back-end code.

## Configuring the loading indicator (the Loader component)

We have provided a `Loader` component so that you can displaying spinners to indicate that a form has been submitted. This component exports `showLoader()` and `hideLoader()` which are used inside `submitForm()` to control the display of the loader.


**nextjs/components/layout/application.js**

```jsx
export default function Application({children, breadcrumbs, actionButton}) {
  return (
    <>
      <div className="relative">
        <Loader className="absolute top-3 right-3 z-10" width="200" height="200" />
      </div>

      ...
    </>
  )
}
```

Here we describe the steps required to install Next.js into an existing Ruby on Rails site. We assume that the Ruby on Rails site is running Rails 7, but the knowledge should be easily transferable to other versions. We also assume that the Rails project is running inside Docker.

### Copy then nextjs folder to your new project

The Next.js installation for this demo project is derived from the [`With Docker` example](https://github.com/vercel/next.js/tree/canary/examples/with-docker) and tweaked to run in development mode. The easiest way to install this into your project is to simply copy the entire folder into your project root directory.

### Modifying your Rails installation

#### .gitignore settings

Update your `.gitignore` file in your project root directory so that unnecessary files inside the `nextjs` directory will not be checked-in to your Git repository.

#### Provide endpoints scoped to `/api`

Since our objective is to simply move an Rails ERB views to React, it makes sense to reuse our controller actions as much as possible. Rails makes this easy with the `respond_to` method, which allows a single controller action to switch output formats depending on what was requested in the `Accepts:` HTTP header. Thus the following controller action will render the view template in `app/views/frameworks/index.html.erb` by default and render a JSON representation of the `@frameworks` collection if the `Accepts: application/json` HTTP header is present. This allows us to reuse our controller actions and greatly reduces the work required on the server side.

For both HTML and JSON, we use the same `GET /frameworks` request with the only difference being in the `Accepts:` HTTP header.

```ruby
  # GET /frameworks or /frameworks.json
  def index
    @frameworks = Framework.all
    respond_to do |format|
      format.html
      format.json { render json: @frameworks }
    end
  end
```

However as mentioned above, when sending non-GET requests, we cannot use the same URL. Non-GET requests need to be sent to a URL that is not handled by the Next.js router. This URL can be named anything, but we propose that you use the same URL prefixed with `api/`.

To allow Rails to receive the prefixed URLs in the same controller actions, we add `scope '/api'` to `routes.rb`.

```ruby
  scope '/api', as: 'api', constraints: {format: 'application/json'} do
    resources :categories
    resources :users
    resources :frameworks
  end

  resources :users
  resources :categories
  resources :frameworks
```

For any routes that you plan to convert to React, add them into the `scope '/api'` block.

#### Send Rails ERB non-GET requests to the `api/` scope

Whenever we add a React page to the `nextjs/pages/` directory, the Next.js router will recognise that as a route and direct future requests to that file.

For example, if you add a file `nextjs/pages/categories.js`, then any HTTP requests to `/categories/` will be handled by that file. This includes non-GET requests such as POST, PUT, PATCH and DELETE requests. Unfortunately, Next.js cannot handle these non-GET requests.

This means that the moment you add the file `nextjs/pages/categories.js` to your app, you effectively block access to all non-GET requests to `/categories/`. Therefore, it is a good idea to rewrite all your non-GET requests to point to `api/categories/` beforehand. Since these requests will be forwarded to the exact same controller as before, this is all you need to do.

The following is an example of adding an `api/` scope to a form request.

```erb
<%= form_with(model: [:api, category]) do |form| %>
...
<% end %>
```

Do this for all of your ERB non-GET requests.

#### Serving JSON

You need to update your API endpoints to serve JSON. If you have used Rails scaffolding to create your controllers and views, your app will already serve JSON from jbuilder files in your views. Alternatively, you can simply use `render json: [model]`. This is the approach that we have preferred in this demo. Either approach is fine.

The jbuilder approach is good when you want to heavily customise your JSON. It allows you to easily output JSON in whatever structure you desire. The downside is that when you add field to your model, you have to add each of them manually.

The `render json: [model]` approach is good when light customisation is sufficient. It will automatically add any model fields as they are added to the database. The downside is that it can become complex to maintain when your customisation needs increase.

The following is one of the controller actions in this demo, illustrating that the `render json: [model]` can provide a significant level of customisation that is not as comprehensive as the jbuilder approach, but nonetheless sufficient in many cases.

```ruby
  # GET /categories/1 or /categories/1.json
  def show
    respond_to do |format|
      format.html
      format.json {
        render json: @category, include: [ frameworks: { include: [header_image: { methods: :url } ]} ]
      }
    end
  end
```

#### Add a CSRF Token endpoint

Add a CSRF token endpoint to a controller that does not require authentication. Rails will require CSRF tokens even before login so make sure that authentication is not necessary to get the tokens.

An example is shown below. The `form_authenticity_token` is all that you need to get the token.

```ruby
  def csrf
    render json: { authenticity_token: form_authenticity_token }
  end
```

Point the CsrfToken component `nextjs/components/csrf_token.js` to send requests to the above endpoint.

#### Switch off Hotwire/Turbo if necessary

Go to `app/javascript/application.js` and turn off Turbo if necessary. You may need to export the `Turbo` object as below.

```js
import { Turbo } from '@hotwired/turbo-rails';
Turbo.session.drive = false;
```

#### Add an indicator to show how the current page is rendered

We have found it useful to display whether the current page is rendered by React or by ERB. We typically add a badge to the `app/views/layouts/application.html.erb` layout and to the React layout as well.

#### docker-compose.yml

Since the original Rails development environment should already be configured with `docker-compose.yml`, all we need to do is to add the Next.js container and adjust the network ports.

The simplest way to to copy the `next` container section in the demo `docker-compose.yml` file.

Note that the external port for `web` container (running Rails) is moved to `3001`. We use this only when we have already created React pages (available through port `3000`), but we want to directly access the ERB pages, bypassing the Next.js server. Port 3001 is not used anywhere else. In production, we should remove this external port since we would never want to show both the React and ERB pages (it would most likely be detrimental for SEO).

Also, if you wish to run Next.js in production mode, simply use `command: yarn start` instead of `command: yarn dev` and set environment variables accordingly.

#### Allow non-localhost clients to access the Rails app in development

In development, Rails is configured to [restrict access from external clients](https://guides.rubyonrails.org/configuring.html#actiondispatch-hostauthorization). Pending further information on how to set this up better, we have simply turned this off in development.

**config/environments/development.rb**

```ruby
  config.hosts = []
```

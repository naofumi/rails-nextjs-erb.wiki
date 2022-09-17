## Preparations on the Rails side

### Serving JSON

You need to update your API endpoints to serve JSON. If you have used Rails scaffolding to create your controllers and views, your app will already serve JSON from Jbuilder files in your views. Alternatively, you can simply use `render json: [model]`. This is the approach that we have preferred in this demo. Either approach is fine.

The Jbuilder approach is good when you want to heavily customise your JSON. It allows you to easily output JSON in whatever structure you desire. The downside is that when you add field to your model, you have to add each of them manually.

The `render json: [model]` approach is good when light customisation is sufficient. It will automatically add any model fields as they are added to the database. The downside is that it can become complex to maintain when your customisation needs increase.

The following is one of the controller actions in this demo, illustrating that the `render json: [model]` can provide a significant level of customisation that is not as comprehensive as the Jbuilder approach, but nonetheless sufficient in many cases.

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

## Preparations on the React side



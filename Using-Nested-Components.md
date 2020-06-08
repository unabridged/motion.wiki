To nest components in the way that Motion supports, render your components in your templates:

```ruby
<%= render TodoFormComponent.new(todo: Todo.new) %>
```

Nested components are not allowed in the state of your Component classes. Here is an example:

```ruby
class TodosComponent < ViewComponent::Base
  include Live

  attr_reader :todos, :new_form

  def initialize(todos: Todo.all)
    @todos = todos
    @new_form = TodoFormComponent.new # NOT allowed
  end
end

# In your template, don't do this
<%= render @new_form %>
```

Doing this will result in a `NestedComponentInStateError` and is likely why you're here, reading this.

Fundamentally, components live in the DOM. The component instance that you have is a template for what to render, **NOT** a handle to the actual rendered component. To get an intuition for why it works this way, consider what would happen if you rendered a component in a broadcast and sent the resulting markup to many clients. Which of those clients instances should this handle refer to? What if no one ever renders the markup?

In theory, it is fine to build up these templates over time and store them in your state, but that will almost certainly not result in something you expect. Chances are, you have already rendered this template once and now you want this instance to allow you to access that rendered component. This won't work.

Instead, put nested component renderings where they belong, in the template.

## Fix Options

* To communicate from parent to child, instantiate child components in the view, instead of in component class. 
* To communicate from child to parent, use global state (i.e. a database) or broadcasts.
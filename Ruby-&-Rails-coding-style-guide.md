## Ruby convention
### Empty Lines between Methods
Use empty lines between method definitions and also to break up methods into logical paragraphs internally.

![image](https://user-images.githubusercontent.com/89436004/189321658-0f9e21f7-ddc6-4745-9738-d1cd3a6ab1f1.png)


### Empty Lines around Attribute Accessor
Use empty lines around attribute accessor.

![image](https://user-images.githubusercontent.com/89436004/189322608-43bccb51-0be6-4e7d-92c5-a279155548c1.png)


### Empty Lines around Access Modifier
Use empty lines around access modifier.

![image](https://user-images.githubusercontent.com/89436004/189322792-5f5b0bf4-faaf-453c-8390-90a19b266a97.png)


### Line Continuation in Expressions
Avoid line continuation with \ where not required. In practice, avoid using line continuations for anything but string concatenation.

![image](https://user-images.githubusercontent.com/89436004/189323090-6b983cc9-6cf2-4642-ac01-f427f3c03670.png)


### Multi-line Method Chains
Trailing .

When continuing a chained method call on another line, include the . on the first line to indicate that the expression continues.

![image](https://user-images.githubusercontent.com/89436004/189323419-97491e80-4e63-4bd4-8511-65af7cecd86c.png)


### Method Arguments Alignment
![image](https://user-images.githubusercontent.com/89436004/189323940-fb8ef0aa-028c-48d7-8100-4e0c21569098.png)


### Multi-line Arrays Alignment
![image](https://user-images.githubusercontent.com/89436004/189324041-c4166caf-7d78-455e-b45b-38abafea438d.png)


### Predicate Methods Prefix
Avoid prefixing predicate methods with the auxiliary verbs such as is, does, or can. These words are redundant and inconsistent with the style of boolean methods in the Ruby core library, such as empty? and include?.

![image](https://user-images.githubusercontent.com/89436004/189324173-31360071-a46d-449d-b403-7e22420ca5c7.png)


### Returning Result from if/case
Leverage the fact that if and case are expressions which return a result.

![image](https://user-images.githubusercontent.com/89436004/189324287-797845a0-9fd4-4052-91bf-c480bf85f406.png)


### Release External Resources
Release external resources obtained by your program in an ensure block.

![image](https://user-images.githubusercontent.com/89436004/189324670-211acceb-5511-4623-b75e-6647be6815e3.png)


### Trailing Comma in Block Parameters
Avoid comma after the last parameter in a block, except in cases where only a single argument is present and its removal would affect functionality (for instance, array destructuring).

![image](https://user-images.githubusercontent.com/89436004/189324764-9a268dfb-6d70-4e67-a14e-34a31c8cc7e7.png)


### Stabby Lambda Definition with Parameters
Don’t omit the parameter parentheses when defining a stabby lambda with parameters.

![image](https://user-images.githubusercontent.com/89436004/189330467-2c00fbae-552d-4d7d-be54-d63b17922b03.png)


### Stabby Lambda Definition without Parameters
Omit the parameter parentheses when defining a stabby lambda with no parameters.

![image](https://user-images.githubusercontent.com/89436004/189330603-bd42b288-d6a2-4d9e-a427-bd2a250d38b0.png)


### Short Methods
Avoid methods longer than 10 LOC (lines of code). Ideally, most methods will be shorter than 5 LOC. Empty lines do not contribute to the relevant LOC.

### Using super with Arguments
Always use parentheses when calling super with arguments:

![image](https://user-images.githubusercontent.com/89436004/189325091-a11e100d-9f58-4a80-b21a-ed53f0465770.png)


### Too Many Params
Avoid parameter lists longer than three or four parameters.

### Boolean Keyword Arguments
Use keyword arguments when passing boolean argument to a method.

![image](https://user-images.githubusercontent.com/89436004/189325173-8cb49d40-8b3c-44c2-a5df-2264bafe4d92.png)


### Keyword Arguments vs Optional Arguments vs Option Hashes
Prefer keyword arguments over optional arguments.

![image](https://user-images.githubusercontent.com/89436004/189325300-9f9c1a65-e48f-4d56-ae42-280d9cce657f.png)


### Use keyword arguments instead of option hashes.

![image](https://user-images.githubusercontent.com/89436004/189325415-fe251792-392e-44c3-ad2d-0ebdd66bccee.png)


### String Concatenation
Avoid using **String+** when you need to construct large data chunks. Instead, use **String<<**. Concatenation mutates the string instance in-place and is always faster than String#+, which creates a bunch of new string objects.

![image](https://user-images.githubusercontent.com/89436004/189325483-154571a4-cb88-4ae2-9d6f-d92da20b9488.png)


### Long Strings
Break long strings into multiple lines but don’t concatenate them with +. If you want to add newlines, use heredoc. Otherwise use :

![image](https://user-images.githubusercontent.com/89436004/189325637-3d4c1fea-843c-4ea1-a509-311beb409f07.png)


### Using Regular Expressions as String Indexes
For simple constructions you can use regexp directly through string index.

![image](https://user-images.githubusercontent.com/89436004/189327521-361dd8be-1b62-47fa-a149-864fb145478c.png)


### Use non-capturing groups when you don’t use the captured result.
![image](https://user-images.githubusercontent.com/89436004/189327643-577f1b6d-90e8-4f17-b66b-0155c5776f3e.png)


### Refer named regexp captures by name
Prefer using names to refer named regexp captures instead of numbers.

![image](https://user-images.githubusercontent.com/89436004/189327734-84531fc5-4abd-4b20-9fcb-cb9c9b85a047.png)


### Caret and Dollar Regexp
Be careful with ^ and $ as they match start/end of line, not string endings. If you want to match the whole string use: \A and \z (not to be confused with \Z which is the equivalent of /\n?\z/).

![image](https://user-images.githubusercontent.com/89436004/189327824-c8b890b7-5611-4f09-8722-2502648e02ea.png)


### Comment Complex Regular Expressions
Use x modifier for complex regexps. This makes them more readable and you can add some useful comments.

![image](https://user-images.githubusercontent.com/89436004/189327949-da8c66c1-51bd-4232-ade3-e9af02ffe108.png)


### Rails convention
**DO NOT USE REFERRENCE FIELD IN DB MIGRATION**. Example:

![image](https://user-images.githubusercontent.com/89436004/189328017-66c5bf40-f12f-4707-94d3-f41513bccf81.png)


### YAML Config
Keep any additional configuration in YAML files under the config/ directory.

Since Rails 4.2 YAML configuration files can be easily loaded with the new config_for method:

**Rails::Application.config_for(:yaml_file)**

### Routing
Member Collection Routes
When you need to add more actions to a RESTful resource (do you really need them at all?) use member and collection routes.

![image](https://user-images.githubusercontent.com/89436004/189328354-451197c1-17a3-4369-a474-c7551b3c14a4.png)


### Nested Routes
Use nested routes to express better the relationship between Active Record models.

![image](https://user-images.githubusercontent.com/89436004/189328467-26cfceb9-621a-42dd-9eac-85a4bbcd3073.png)


### Shallow Routes
If you need to nest routes more than 1 level deep then use the shallow: true option. This will save user from long URLs posts/1/comments/5/versions/7/edit and you from long URL helpers edit_post_comment_version.

![image](https://user-images.githubusercontent.com/89436004/189328594-9bf044a6-59ab-4a6f-8406-31f32259a8d4.png)


### Controllers
* **Skinny Controllers**:
Keep the controllers skinny - they should only retrieve data for the view layer and shouldn’t contain any business logic (all the business logic should naturally reside in the model).

* **One Method**:
Each controller action should (ideally) invoke only one method other than an initial find or new.

* **Shared Instance Variables**:
Minimize the number of instance variables passed between a controller and a view.

### Models
* **Meaningful Model Names**:
Name the models with meaningful (but short) names without abbreviations.

* **Non-ActiveRecord Models**:
If you need objects that support ActiveRecord-like behavior (like validations) without the database functionality, use ActiveModel::Model.

![image](https://user-images.githubusercontent.com/89436004/189328728-c5e4fec2-4353-45a7-8af0-b7e6a1334828.png)


Starting with Rails 6.1, you can also extend the attributes API from ActiveRecord using ActiveModel::Attributes.

![image](https://user-images.githubusercontent.com/89436004/189328810-3db5881e-c4a0-49c6-ac83-51ce4725bcd6.png)


* **Model Business Logic**:
Unless they have some meaning in the business domain, don’t put methods in your model that just format your data (like code generating HTML). These methods are most likely going to be called from the view layer only, so their place is in helpers. Keep your models for business logic and data-persistence only.

* **Models: Active Record**
* **Enums**
* **Prefer using the hash syntax for enum**

![image](https://user-images.githubusercontent.com/89436004/189328964-420b5fe0-92cf-4c61-a02d-e53c9ebcb697.png)

* **Macro Style Methods**:
Group macro-style methods (has_many, validates, etc) in the beginning of the class definition.

![image](https://user-images.githubusercontent.com/89436004/189329101-4a1fe7b9-486d-4c49-beda-a26745c72302.png)


* **has_many :through**:
Prefer **has_many :through** to has_and_belongs_to_many. Using **has_many :through** allows additional attributes and validations on the join model.

* **New-style Validations**:
Always use the "new-style" validations.

![image](https://user-images.githubusercontent.com/89436004/189329236-14edf876-5b14-43e6-ae5d-982b33ead7e3.png)


* **Single-attribute Validations**:
To make validations easy to read, don’t list multiple attributes per validation.

![image](https://user-images.githubusercontent.com/89436004/189329307-94e618f0-90ed-425d-9c4b-0b0b23795043.png)


* **Custom Validator File**:
When a custom validation is used more than once or the validation is some regular expression mapping, create a custom validator file. Keep custom validators under app/validators.

![image](https://user-images.githubusercontent.com/89436004/189329418-cfdbb91d-027a-4d49-a2d6-93c167f1596a.png)


* **Named Scope Class**:
When a named scope is too complicated, it is prefer to use class method and return ActiveRecord::Relation object, like this:

![image](https://user-images.githubusercontent.com/89436004/189329498-8a56899f-229f-42da-91c7-f6a7aa35e3e8.png)


* **Callbacks Order**:
Order callback declarations in the order in which they will be executed. For reference, see Available Callbacks.

![image](https://user-images.githubusercontent.com/89436004/189329582-51f2c26a-ff9a-466e-b2c0-f011193d962d.png)


* **Migrations**:
DB Schema Load. Use **rake db:schema:load** instead of **rake db:migrate** to initialize an empty database.

* **Reversible Migration**:
Don’t use non-reversible migration commands in the change method. Reversible migration commands are listed below. **ActiveRecord::Migration::CommandRecorder**

### Views
* **No Direct Model View**:
Never call the model layer directly from a view.

* **No Complex View Formatting**:
Avoid complex formatting in the views. A view helper is useful for simple cases, but if it’s more complex then consider using a decorator or presenter.

* **Partials**:
Mitigate code duplication by using partial templates and layouts.

* **No Instance Variables in Partials**:
Avoid using instance variables in partials, pass a local variable to render instead.

![image](https://user-images.githubusercontent.com/89436004/189330064-a9805c8c-81a7-4547-a516-e7c49f89b336.png)


* **Internationalization**:
Translated Labels When the labels of an Active Record model need to be translated, use the activerecord scope:

![image](https://user-images.githubusercontent.com/89436004/189330181-89e15731-0467-4110-b15b-12551977744c.png)


Then User.model_name.human will return "Member" and User.human_attribute_name("name") will return "Full name". These translations of the attributes will be used as labels in the views.

Case:

Say you have this classes:

```ruby
class User < ActiveRecord::Base
  extend FriendlyId
  friendly_id :name, :use => [:slugged, :finders]
end

class SpecificUser < User
end
```

In order to find by slug:
```ruby
specific_user = SpecificUser.find "jon-snow"
```

We need to explicitly define the use of friendly_id finder plugin inside ```SpecificUser```

```ruby
class SpecificUser < User
  friendly_id :name, :use => [:finders]
end
```

This is because each class has its own Friendly_id configuration and is not inherited.
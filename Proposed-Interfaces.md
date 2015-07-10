> Note: These are theoretical, and a distinct difference from the current Service Object approach.

## Object Interface

```ruby
obj = Hydra::PCDM::Object.new
member = Hydra::PCDM::Object.new
member.pcdm_object? # => true
member.pcdm_collection? # => false
obj.members = [member]
obj.members # => [member]
obj.child_objects # => [member]
obj.child_collections # => []

collection = Hydra::PCDM::Collection.new
collection.pcdm_object? # => false
collection.pcdm_collection? # => true
obj.members += [collection]
obj.members # => [member, collection]
obj.child_objects # => [member]
obj.child_collections # => [collection]

obj.child_collections = []
obj.members # => [member]
obj.child_collections # => []
obj.child_objects # => [member]

obj.child_collections = [member] # => ActiveFedora::AssociationTypeMismatch (can't assign an object to collections setter)
obj.child_objects = [collection] # => ActiveFedora::AssociationTypeMismatch (can't assign a collAection to objects setter)

member.members = [obj] # => ActiveFedora::AssociationTypeMismatch (can't assign an ancestor)
member.child_objects = [obj] # => can't assign ancestor
member.child_collections = [obj] # => can't assign ancestor

# Remove item from list
obj.child_collections.delete(member)
obj.members # => [member]

obj.child_objects.delete(member)
obj.members # => []

obj.members = [member]
obj.members.delete(member)
obj.members # => []
```
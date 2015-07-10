> Note: These are theoretical, and a distinct difference from the current Service Object approach.

## Collection Interface

```ruby
parent = Hydra::PCDM::Collection.new
obj = Hydra::PCDM::Object.new
obj.pcdm_object? # => true
obj.pcdm_collection? # => false
parent.members = [obj]
parent.members # => [obj]
parent.child_objects # => [obj]
parent.child_collections # => []

collection = Hydra::PCDM::Collection.new
collection.pcdm_object? # => false
collection.pcdm_collection? # => true
parent.members += [collection]
parent.members # => [obj, collection]
parent.member_ids # => [obj.id, collection.id]
parent.child_objects # => [obj]
parent.child_objects_ids # => [obj.id]
parent.child_collections # => [collection]
parent.child_collections_ids # => [collection.id]

parent.child_collections = []
parent.members # => [obj]
parent.child_collections # => []
parent.child_objects # => [obj]

parent.child_collections = [obj] # => ActiveFedora::AssociationTypeMismatch (can't assign an object to collections setter)
parent.child_objects = [collection] # => ActiveFedora::AssociationTypeMismatch (can't assign a collAection to objects setter)

obj.members = [parent] # => ActiveFedora::AssociationTypeMismatch (can't assign an ancestor)
obj.child_objects = [parent] # => can't assign ancestor
obj.child_collections = [parent] # => can't assign ancestor

# Remove item from list
parent.child_collections.delete(obj)
parent.members # => [obj]

parent.child_objects.delete(obj)
parent.members # => []

parent.members = [obj]
parent.members.delete(obj)
parent.members # => []
```
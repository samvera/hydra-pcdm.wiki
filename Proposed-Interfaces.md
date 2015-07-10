> Note: These are theoretical, and a distinct difference from the current Service Object approach.

**Reference:** https://github.com/projecthydra-labs/hydra-pcdm/pull/126/files

### Defining an aggregation with multiple filters...

```ruby
aggregates :members, predicate: RDFVocabularies::PCDMTerms.hasMember,
           class_name: "ActiveFedora::Base"

filters_association :members, as: :child_objects, condition: :pcdm_object?
filters_association :members, as: :child_collections,
                    condition: :pcdm_collection?
```

The magic of filters and validations...
* filter_association keys in on :members to know that the filter applies the the :members aggregation
* class where aggregates is defined must define the :condition methods  (e.g. pcdm_object? and pcdm_collection?)
* class where aggregates is defined must override create_reflection method and add name of reflection class that will setup the association class that performs the validation (NOTE: right now there is only Hydra::PCDM::Reflection which sets up the association_class to Hydra::PCDM::Association)
* write association class (e.g., Hydra::PCDM::Association) for handling the members and filters validation (e.g. Hydra::PCDM::Association) 
 
NOTE: Magic (TBD) will happen in the association class or somewhere else that will validate the filter :condition (e.g., pcdm_object?) when the as: filter method (e.g. child_objects=) is called


### Using an aggregation with multiple filters...

##### create an instance of the object holding the aggregation (e.g. Hydra::PCDM::Collection, Hydra::PCDM::Object)
```ruby
col1 = Hydra::PCDM::Collection.new
obj2 = Hydra::PCDM::Object.new
```

##### validation of object type
```ruby
col1.pcdm_collection?  # => true
col1.pcdm_object?      # => false

obj1.pcdm_collection?  # => false
obj1.pcdm_object?      # => true
```

##### update the aggregation without filtering

```ruby
parent_col.members = [obj1,col1]   # => [obj1,col1]
parent_col.members << obj2         # => [obj1,col1,obj2]
parent_col.members << col2         # => [obj1,col1,obj2,col2]
parent_col.members += [col3,obj3]  # => [obj1,col1,obj2,col2,col3,obj3]

parent_obj.members = [obj1,obj2]   # => [obj1,obj2]
parent_obj.members << obj3         # => [obj1,obj2,obj3]
parent_obj.members += [obj4,obj5]  # => [obj1,obj2,obj3,obj4,obj5]
```

##### retrieve from the aggregation without filtering
```ruby
parent_col.members    # => [obj1,col1,obj2,col2,col3,obj3]
parent_col.member_ids # => [obj1.id,col1.id,obj2.id,col2.id,col3.id,obj3.id]


parent_obj.members # => [obj1,obj2,obj3,obj4,obj5]
```

##### update the aggregation with filtering

###### Examples that PASS filter validation
```ruby
parent_obj.child_collections = [col1,col2,col3]  # => [col1,col2,col3]
parent_col.child_collections << col4             # => [col1,col2,col3,col4]
parent_col.child_collections += [col5,col6]      # => [col1,col2,col3,col4,col5,col6]

parent_col.child_objects = [col1,col2,col3]      # => [col1,col2,col3]
parent_col.child_objects << col4                 # => [col1,col2,col3,col4]
parent_col.child_objects += [col5,col6]          # => [col1,col2,col3,col4,col5,col6]

parent_obj.child_objects = [obj1,obj2,obj3]      # => [obj1,obj2,obj3]
parent_obj.child_objects << obj4                 # => [obj1,obj2,obj3,obj4]
parent_obj.child_objects += [obj5,obj6]          # => [obj1,obj2,obj3,obj4,obj5,obj6]
```

###### Examples that FAIL filter validation
```ruby
parent_col.members = ["foo"]            # => raise ActiveFedora::AssociationTypeMismatch.new "String is not a PCDM object or collection."
parent_col.members << "foo"             # => raise ActiveFedora::AssociationTypeMismatch.new "String is not a PCDM object or collection."
parent_col.members += ["foo"]           # => raise ActiveFedora::AssociationTypeMismatch.new "String is not a PCDM object or collection."

parent_col.child_collections = ["foo"]  # => raise ActiveFedora::AssociationTypeMismatch.new "String is not a PCDM collection."
parent_col.child_collections = [obj1]   # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Object is not a PCDM collection."
parent_col.child_collections << obj4    # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Object is not a PCDM collection."
parent_col.child_collections += [obj5]  # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Object is not a PCDM collection."

parent_col.child_objects = ["foo"]      # => raise ActiveFedora::AssociationTypeMismatch.new "String is not a PCDM object."
parent_col.child_objects = [col1]       # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Collection is not a PCDM object."
parent_col.child_objects << col4        # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Collection is not a PCDM object."
parent_col.child_objects += [col5]      # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Collection is not a PCDM object."

parent_obj.child_objects = ["foo"]      # => raise ActiveFedora::AssociationTypeMismatch.new "String  is not a PCDM object."
parent_obj.child_objects = [col1]       # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Collection is not a PCDM object."
parent_obj.child_objects << col4        # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Collection is not a PCDM object."
parent_obj.child_objects += [col5]      # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Collection is not a PCDM object."
```

###### Examples that FAIL ancestor validation
```ruby
parent_col.child_collections = [parent_col]  # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Collection is an ancestor and can't be set as a member

parent_col.child_collections = [col1]
col1.child_collections = [parent_col]        # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Collection is an ancestor and can't be set as a member

parent_obj.child_objects = [parent_obj]      # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Object is an ancestor and can't be set as a member

parent_obj.child_objects = [obj1]
obj1.child_objects = [parent_obj]            # => raise ActiveFedora::AssociationTypeMismatch.new "Hydra::PCDM::Object is an ancestor and can't be set as a member
```

##### retrieve from the aggregation with filtering
```ruby
# setup
parent_col.members = [col1,col2,col3,obj1,obj2,obj3]

# retrieve
parent_col.child_collections     # => [col1,col2,col3]
parent_col.child_collections_ids # => [col1.id,col2.id,col3.id]

parent_col.child_objects         # => [obj1,obj2,obj3]
parent_col.child_objects_ids     # => [obj1.id,obj2.id,obj3.id]

# setup
parent_obj.members = [obj1,obj2,obj3]

parent_obj.child_objects         # => [obj1,obj2,obj3]
parent_obj.child_objects_ids     # => [obj1.id,obj2.id,obj3.id]
```


##### Remove item from aggregation without filtering
```ruby
# setup
parent_col.members = [col1,col2,col3,obj1,obj2,obj3]  # => [col1,col2,col3,obj1,obj2,obj3]

# remove
parent_col.members.delete(col2)              # => col2
parent_col.members                           # => [col1,col3,obj1,obj2,obj3]
parent_col.members.delete(obj1)              # => obj1
parent_col.members                           # => [col1,col3,obj2,obj3]

parent_col.members = []
parent_col.child_collections                 # => []
parent_col.child_objects                     # => []
parent_col.members                           # => []

# setup
parent_obj.members = [obj1,obj2,obj3]  # => [obj1,obj2,obj3]

# remove
parent_obj.members.delete(obj1)              # => obj1
parent_obj.members                           # => [obj2,obj3]

parent_obj.members = []
parent_obj.child_objects                     # => []
parent_obj.members                           # => []
```

##### Remove item from aggregation with filtering
```ruby
# setup
parent_col.members = [col1,col2,col3,obj1,obj2,obj3]  # => [col1,col2,col3,obj1,obj2,obj3]

# remove
parent_col.child_collections.delete(col2)    # => col2
parent_col.child_collections                 # => [col1,col3]
parent_col.child_objects                     # => [obj1,obj2,obj3]
parent_col.members                           # => [col1,col3,obj1,obj2,obj3]

# setup
parent_col.members = [col1,col2,col3,obj1,obj2,obj3]  # => [col1,col2,col3,obj1,obj2,obj3]

# remove
parent_col.child_collections = []
parent_col.child_collections                 # => []
parent_col.child_objects                     # => [obj1,obj2,obj3]
parent_col.members                           # => [obj1,obj2,obj3]

# setup
parent_col.members = [col1,col2,col3,obj1,obj2,obj3]  # => [col1,col2,col3,obj1,obj2,obj3]

# remove
parent_col.child_objects.delete(obj1)        # => obj1
parent_col.child_collections                 # => [col1,col2,col3]
parent_col.child_objects                     # => [obj2,obj3]
parent_col.members                           # => [col1,col2,col3,obj2,obj3]

# setup
parent_col.members = [col1,col2,col3,obj1,obj2,obj3]  # => [col1,col2,col3,obj1,obj2,obj3]

# remove
parent_col.child_objects = []
parent_col.child_collections                 # => [col1,col2,col3]
parent_col.child_objects                     # => []
parent_col.members                           # => [col1,col2,col3]

# setup
parent_obj.members = [obj1,obj2,obj3]        # => [obj1,obj2,obj3]

# remove
parent_obj.child_objects.delete(obj1)        # => obj1
parent_obj.child_objects                     # => [obj2,obj3]
parent_obj.members                           # => [obj2,obj3]

# setup
parent_obj.members = [obj1,obj2,obj3]        # => [obj1,obj2,obj3]

# remove
parent_obj.child_objects = []
parent_obj.child_objects                     # => []
parent_obj.members                           # => []
```

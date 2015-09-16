# Goals
* Start the Rails console and run code interactively in the console
* Define an ActiveFedora model class for Book objects 
* Create Book objects that use your Book model class
* See how an object has been indexed into Solr
* See how and where objects and metadata are stored in Fedora
* Set indexers to manage how your metadata is indexed into Solr
* Re-index objects into Solr (update the Solr index based on any changes to an object)

# Explanation
We are going to create a 'Book' object.  This object will have a set of RDF statements which will describe the properties of the book.

Once you've created an object and saved it in Fedora, you also want to be able to search for it in Solr.  ActiveFedora makes it easy to get your metadata into Solr and manage if/when/how your metadata is indexed. 

# Steps

### Step 1: Create a Collection model
Create a new file at `app/models/collection.rb`. We'll paste in this code:

```ruby
class Collection < ActiveFedora::Base   
  include Hydra::PCDM::CollectionBehavior 
  property :title, predicate: ::RDF::DC.title, multiple: false
end
```

This class extends from ActiveFedora::Base the abstract class which all ActiveFedora models should descend.  It includes Hydra::PCDM::CollectionBehavior to use the PCDM behaviors for collections.  The code says, create one property called title, which will be expressed in RDF using the Dublin Core RDF title predicate.  Since multiple is set to false, there may only be one title on each Book.

### Step 2: Create a Book model
Create a new file at `app/models/book.rb`. We'll paste in this code:

```ruby
class Book < ActiveFedora::Base
  include Hydra::PCDM::ObjectBehavior 
  property :title, predicate: ::RDF::DC.title, multiple: false
  property :author, predicate: ::RDF::DC.creator, multiple: false
  property :abstract, predicate: ::RDF::DC.abstract, multiple: false
end
```

This class extends from ActiveFedora::Base the abstract class which all ActiveFedora models should descend.  It includes Hydra::PCDM::ObjectBehavior to use the PCDM behaviors for objects.  The code says, create one property called title, which will be expressed in RDF using the Dublin Core RDF title predicate.  Since multiple is set to false, there may only be one title on each Book.   Author is similar, except it uses the Dublin Core RDF 'creator' predicate.

### Step 3: Start the Rails console

Let's take a look at how this class works.  We'll start the rails console by typing 

```bash
$> rails console
```

(Or you can abbreviate this as ```rails c```.)

You should see something like `Loading development environment (Rails 4.2.0)`.  Now you're in a "[REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop)", or *interactive ruby console* that has all of your Rails application's code and configuration loaded. 

### Step 4: In the console, create a Collection pcdm-collection

Let's create a new Collection instance. I've shown the expected output after each command:

```text
col = Collection.new(id: 'col-1')
ActiveFedora: loading fedora config from /Users/elr37/Documents/__DEVELOPMENT__/__SUFIA_SPRINT/2015-09-04/hydra-pcdm-demo/config/fedora.yml
ActiveFedora: loading solr config from /Users/elr37/Documents/__DEVELOPMENT__/__SUFIA_SPRINT/2015-09-04/hydra-pcdm-demo/config/solr.yml
Attempted to init base path `dev`, but it already exists
=> #<Collection id: "col-1", title: nil, head_id: nil, tail_id: nil>
col.title = "Books by Tolstoy"
=> "Books by Tolstoy"
col.save
=> true
puts col.resource.dump(:ttl)

<http://127.0.0.1:8983/fedora/rest/dev/col-1> a <http://www.w3.org/ns/ldp#RDFSource>,
     <http://www.w3.org/ns/ldp#Container>,
     <http://www.jcp.org/jcr/nt/1.0folder>,
     <http://www.jcp.org/jcr/nt/1.0hierarchyNode>,
     <http://www.jcp.org/jcr/nt/1.0base>,
     <http://www.jcp.org/jcr/mix/1.0created>,
     <http://pcdm.org/models#Collection>,
     <http://fedora.info/definitions/v4/repository#Container>,
     <http://fedora.info/definitions/v4/repository#Resource>,
     <http://www.jcp.org/jcr/mix/1.0lastModified>,
     <http://www.jcp.org/jcr/mix/1.0referenceable>;
   <http://purl.org/dc/terms/title> "Books by Tolstoy";
   <http://fedora.info/definitions/v4/repository#created> "2015-09-12T18:55:38.579Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#createdBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#exportsAs> <http://127.0.0.1:8983/fedora/rest/dev/col-1/fcr:export?format=jcr/xml>;
   <http://fedora.info/definitions/v4/repository#hasParent> <http://127.0.0.1:8983/fedora/rest/dev>;
   <http://fedora.info/definitions/v4/repository#lastModified> "2015-09-12T18:55:38.579Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#lastModifiedBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#mixinTypes> "ns003:Collection",
     "fedora:Container",
     "fedora:Resource";
   <http://fedora.info/definitions/v4/repository#primaryType> "nt:folder";
   <http://fedora.info/definitions/v4/repository#writable> true;
   <info:fedora/fedora-system:def/model#hasModel> "Collection" .

<http://127.0.0.1:8983/fedora/rest/dev/col-1/fcr:export?format=jcr/xml> <http://purl.org/dc/elements/1.1/format> <http://fedora.info/definitions/v4/repository#jcr/xml> .
=> nil
```

We've created a new Book object in the repository.  You can see that it has a URI (Fedora Commons persistence identifier) of 'http://127.0.0.1:8983/fedora/rest/dev/test-1' (default username/password  `fedoraAdmin/fedoraAdmin`).  Because you set title and author you can see they are also stored in the RDF graph.  We can use those values by calling their accessors.

```text
col.title
 => "Books by Tolstoy"
```

Finally we'll get the Fedora URI and the abbreviated version (`id`) of the object:

```text
col.uri
=> #<RDF::URI:0x3fc6d63f0854 URI:http://127.0.0.1:8983/fedora/rest/dev/col-1>
col.id
=> "col-1"
```

Validate PCDM model type:

```
col.pcdm_collection?
=> true
col.pcdm_object?
=> false
```

Reference: How to retrieve a saved Collection?

```
col = Collection.find("col-1")
```

NOTE: This is useful if you have to take a break from the tutorial and want to get the objects back.  You can't use new twice with the same id.

### Step 5: In the console, create a Book pcdm-object

Let's create a new Book instance. I've shown the expected output after each command:

```text
b = Book.new(id: 'test-1')
=> #<Book id: "test-1", title: nil, author: nil, head_id: nil, tail_id: nil>
b.title = "Anna Karenina"
=> "Anna Karenina"
b.author = "Tolstoy, Leo"
=> "Tolstoy, Leo"
b.abstract = "Considered by some to be the greatest novel ever written, Anna Karenina is Tolstoy's classic tale of love and adultery set against the backdrop of high society in Moscow and Saint Petersburg."
b.save
=> true
puts b.resource.dump(:ttl)

<http://127.0.0.1:8983/fedora/rest/dev/test-1> a <http://www.w3.org/ns/ldp#RDFSource>,
     <http://www.w3.org/ns/ldp#Container>,
     <http://www.jcp.org/jcr/nt/1.0folder>,
     <http://www.jcp.org/jcr/nt/1.0hierarchyNode>,
     <http://www.jcp.org/jcr/nt/1.0base>,
     <http://www.jcp.org/jcr/mix/1.0created>,
     <http://fedora.info/definitions/v4/repository#Container>,
     <http://fedora.info/definitions/v4/repository#Resource>,
     <http://pcdm.org/models#Object>,
     <http://www.jcp.org/jcr/mix/1.0lastModified>,
     <http://www.jcp.org/jcr/mix/1.0referenceable>;
   <http://purl.org/dc/terms/title> "Anna Karenina";
   <http://fedora.info/definitions/v4/repository#created> "2015-09-12T20:51:20.337Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#createdBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#exportsAs> <http://127.0.0.1:8983/fedora/rest/dev/test-1/fcr:export?format=jcr/xml>;
   <http://fedora.info/definitions/v4/repository#hasParent> <http://127.0.0.1:8983/fedora/rest/dev>;
   <http://fedora.info/definitions/v4/repository#lastModified> "2015-09-12T20:51:20.337Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#lastModifiedBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#mixinTypes> "fedora:Container",
     "fedora:Resource",
     "ns003:Object";
   <http://fedora.info/definitions/v4/repository#primaryType> "nt:folder";
   <http://fedora.info/definitions/v4/repository#writable> true;
   <http://purl.org/dc/terms/creator> "Tolstoy, Leo";
   <info:fedora/fedora-system:def/model#hasModel> "Book" .

<http://127.0.0.1:8983/fedora/rest/dev/test-1/fcr:export?format=jcr/xml> <http://purl.org/dc/elements/1.1/format> <http://fedora.info/definitions/v4/repository#jcr/xml> .
=> nil
```

We've created a new Book object in the repository.  You can see that it has a URI (Fedora Commons persistence identifier) of 'http://127.0.0.1:8983/fedora/rest/dev/test-1' (default username/password  `fedoraAdmin/fedoraAdmin`).  Because you set title and author you can see they are also stored in the RDF graph.  We can use those values by calling their accessors.

```text
b.author
=> "Tolstoy, Leo"
b.title
=> "Anna Karenina"
b.abstract
=> "Considered by some to be the greatest novel ever written, Anna Karenina is Tolstoy's classic tale of love and adultery set against the backdrop of high society in Moscow and Saint Petersburg."
```

Finally we'll get the Fedora URI and the abbreviated version (`id`) of the object:

```text
b.uri
=> "http://127.0.0.1:8983/fedora/rest/dev/test-1"
b.id
=> "test-1"
```

Validate PCDM model type:

```
b.pcdm_collection?
=> false
b.pcdm_object?
=> true
```

Reference: How to retrieve a saved Book?

```
b = Book.find("test-1")
```

NOTE: This is useful if you have to take a break from the tutorial and want to get the objects back.  You can't use new twice with the same id.

### Step 6: In the console, add Book to Collection

Add the book into the collection (both created in previous steps):

```
col.child_objects << b
=> [#<Book id: "test-1", title: "Anna Karenina", author: "Tolstoy, Leo", head_id: nil, tail_id: nil>]
```

See the list of all Books in the Collection:
```
col.child_objects
=> [#<Book id: "test-1", title: "Anna Karenina", author: "Tolstoy, Leo", head_id: nil, tail_id: nil>]
```

There are several other methods that can be used to add a pcdm-object to a pcdm-collection.  They are shown here for reference.

```
# FOR REFERENCE ONLY
col.child_objects = [b1, b2, b3]
col.child_objects += [b4, b5]
col.child_objects << b6
```

See [[Aggregations API Documentation]] for more information.

### Step 7: See what your Collection looks like in Fedora and Solr

If we go to the URI of your collection in a browser; i.e. [http://127.0.0.1:8983/fedora/rest/dev/col-1](http://127.0.0.1:8983/fedora/rest/dev/col-1), we should see what it looks like in Fedora.  In the properties section you should see the attributes we set:

![screen shot 2015-09-12](https://cloud.githubusercontent.com/assets/6855473/9824679/6264ca06-589c-11e5-823c-3c63842a7379.png)

Let's also see that this book has been ingested into the Solr search index. If you followed the example and used test-1 for your book's ID, the solr page will be [[http://localhost:8983/solr/select?q=test-1]] - the generic pattern looks like this: [[http://localhost:8983/solr/select?q=XXX]] and replace the `XXX` with the `id` from your console session. The page should look like the sample below.  Note that, at this point, the title and author have not been indexed in solr.  You only get fields like `system_create_dtsi`, `system_modified_dtsi`, `id`, `object_profile_ssm`, and `has_model_ssim`.  In the next step we will modify our Book model to add the book metadata to the solr document.

```xml
<?xml version="1.0"?>
<response>
  <lst name="responseHeader">
    <int name="status">0</int>
    <int name="QTime">27</int>
    <lst name="params">
      <str name="q">col-1</str>
    </lst>
  </lst>
  <result name="response" numFound="1" start="0" maxScore="0.0010456265">
    <doc>
      <date name="system_create_dtsi">2015-09-12T20:51:20Z</date>
      <date name="system_modified_dtsi">2015-09-12T20:59:59Z</date>
      <str name="active_fedora_model_ssi">Collection</str>
      <arr name="has_model_ssim">
        <str>Collection</str>
      </arr>
      <str name="id">col-1</str>
      <arr name="object_profile_ssm">
        <str>
          {"id":"col-1","title":"Books by Tolstoy","head_id":null,"tail_id":null}
        </str>
      </arr>
      <long name="_version_">1492211308347523072</long>
      <date name="timestamp">2015-09-12T19:26:10.916Z</date>
      <float name="score">0.0010456265</float>
    </doc>
  </result>
  <lst name="facet_counts">
    <lst name="facet_queries"/>
    <lst name="facet_fields">
      <lst name="active_fedora_model_ssi">
        <int name="Collection">1</int>
      </lst>
      <lst name="subject_sim"/>
    </lst>
    <lst name="facet_dates"/>
    <lst name="facet_ranges"/>
    <lst name="facet_intervals"/>
  </lst>
  <lst name="spellcheck">
    <lst name="suggestions">
      <bool name="correctlySpelled">true</bool>
    </lst>
  </lst>
</response>
```

### Step 8: See what your Book looks like in Fedora and Solr

If we go to the URI of your object in a browser; i.e. [http://127.0.0.1:8983/fedora/rest/dev/test-1](http://127.0.0.1:8983/fedora/rest/dev/test-1), we should see what it looks like in Fedora.  In the properties section you should see the attributes we set:

![screen shot 2015-09-12](https://cloud.githubusercontent.com/assets/6855473/9908626/8a7c99fa-5c62-11e5-9cf6-95e487d075c2.png)

Let's also see that this book has been ingested into the Solr search index. If you followed the example and used test-1 for your book's ID, the solr page will be [[http://localhost:8983/solr/select?q=test-1]] - the generic pattern looks like this: [[http://localhost:8983/solr/select?q=XXX]] and replace the `XXX` with the `id` from your console session. The page should look like the sample below.  Note that, at this point, the title and author have not been indexed in solr.  You only get fields like `system_create_dtsi`, `system_modified_dtsi`, `id`, `object_profile_ssm`, and `has_model_ssim`.  In the next step we will modify our Book model to add the book metadata to the solr document.

```xml
<?xml version="1.0"?>
<response>
  <lst name="responseHeader">
    <int name="status">0</int>
    <int name="QTime">27</int>
    <lst name="params">
      <str name="q">test-1</str>
    </lst>
  </lst>
  <result name="response" numFound="1" start="0" maxScore="0.0010456265">
    <doc>
      <date name="system_create_dtsi">2015-09-12T20:51:20Z</date>
      <date name="system_modified_dtsi">2015-09-12T20:59:59Z</date>
      <str name="active_fedora_model_ssi">Book</str>
      <arr name="has_model_ssim">
        <str>Book</str>
      </arr>
      <str name="id">test-1</str>
      <arr name="object_profile_ssm">
        <str>
          {"id":"test-1","title":"Anna Karenina","author":"Tolstoy, Leo","head_id":null,"tail_id":null}
        </str>
      </arr>
      <long name="_version_">1492211308347523072</long>
      <date name="timestamp">2015-09-12T19:26:10.916Z</date>
      <float name="score">0.0010456265</float>
    </doc>
  </result>
  <lst name="facet_counts">
    <lst name="facet_queries"/>
    <lst name="facet_fields">
      <lst name="active_fedora_model_ssi">
        <int name="Book">1</int>
      </lst>
      <lst name="subject_sim"/>
    </lst>
    <lst name="facet_dates"/>
    <lst name="facet_ranges"/>
    <lst name="facet_intervals"/>
  </lst>
  <lst name="spellcheck">
    <lst name="suggestions">
      <bool name="correctlySpelled">true</bool>
    </lst>
  </lst>
</response>
```

### Step 9: In the console, see how your Collection and Book metadata are indexed into Solr

The to_solr method is what generates the solr document for your objects.  To see the full solr document for the book we created, call:

```text
col.to_solr
=> {"system_create_dtsi"=>"2015-09-12T18:55:38Z", "system_modified_dtsi"=>"2015-09-12T18:55:38Z", "active_fedora_model_ssi"=>"Collection", "has_model_ssim"=>["Collection"], :id=>"col-1", "object_profile_ssm"=>"{\"id\":\"col-1\",\"title\":\"Books by Tolstoy\",\"head_id\":\"col-1/members/069d9892-f6e8-4582-a5af-165532f0eb10\",\"tail_id\":\"col-1/members/069d9892-f6e8-4582-a5af-165532f0eb10\"}", "first_ssim"=>["col-1/members/069d9892-f6e8-4582-a5af-165532f0eb10"], "last_ssim"=>["col-1/members/069d9892-f6e8-4582-a5af-165532f0eb10"], "child_object_ids_ssim"=>["test-1"], "member_ids_ssim"=>["test-1"], "child_collection_ids_ssim"=>[]}

b.to_solr
=> {"system_create_dtsi"=>"2015-09-12T20:51:20Z", "system_modified_dtsi"=>"2015-09-12T20:59:59Z", "active_fedora_model_ssi"=>"Book", "has_model_ssim"=>["Book"], :id=>"test-1", "object_profile_ssm"=>"{\"id\":\"test-1\",\"title\":\"Anna Karenina\",\"author\":\"Tolstoy, Leo\",\"abstract\":\"Considered by some to be the greatest novel ever written, Anna Karenina is Tolstoy's classic tale of love and adultery set against the backdrop of high society in Moscow and Saint Petersburg.\",\"head_id\":null,\"tail_id\":null}"}
```

As you can see, the the author and title values are not indexed (excluding `object_profile_ssm`).

Once you're done, exit the console by typing ```exit```

### Step 10: Change how your Collection and Book metadata are indexed into Solr

To make the Collection model index title, you need to reopen `app/models/collection.rb` and change the class to look like this:

```ruby
class Collection < ActiveFedora::Base   
  include Hydra::PCDM::CollectionBehavior 
  property :title, predicate: ::RDF::DC.title, multiple: false do |index|
    index.as :stored_searchable
  end
end
```

To make the Book model index the author, title, and abstract fields, you need to reopen `app/models/book.rb` and change the class to look like this:

```ruby
class Book < ActiveFedora::Base
  include Hydra::PCDM::ObjectBehavior 
  property :title, predicate: ::RDF::DC.title, multiple: false do |index|
    index.as :stored_searchable
  end
  property :author, predicate: ::RDF::DC.creator, multiple: false do |index|
    index.as :stored_searchable
  end
  property :abstract, predicate: ::RDF::DC.abstract, multiple: false do |index|
    index.as :stored_searchable
  end
end
```

**Note:** Because we have made changes to our Ruby code that we want to use, we need to restart the Rails console so that it will reload all of the code, including our latest changes.

Now, **restart the rails console** and we can load the object we previously created:

```text
col = Collection.find("col-1")
=> #<Collection id: "col-1", title: "Books by Tolstoy", head_id: nil, tail_id: nil>
b = Book.find("test-1")
=> #<Book id: "test-1", title: "Anna Karenina", author: "Tolstoy, Leo", abstract: "Considered by some to be the greatest novel ever written, Anna Karenina is Tolstoy's classic tale of love and adultery set against the backdrop of high society in Moscow and Saint Petersburg.">
```

Check and see that to_solr includes the title and author fields.

```text
c.to_solr
=> {"system_create_dtsi"=>"2015-09-16T13:18:40Z", "system_modified_dtsi"=>"2015-09-16T13:21:09Z", "active_fedora_model_ssi"=>"Collection", "has_model_ssim"=>["Collection"], :id=>"col-1", "object_profile_ssm"=>"{\"id\":\"col-1\",\"title\":\"Books by Tolstoy\",\"head_id\":null,\"tail_id\":null}", "title_tesim"=>["Books by Tolstoy"], "child_object_ids_ssim"=>["test-1"], "member_ids_ssim"=>["test-1"], "child_collection_ids_ssim"=>[]}
b.to_solr
=> {"system_create_dtsi"=>"2015-09-16T13:20:17Z", "system_modified_dtsi"=>"2015-09-16T13:21:09Z", "active_fedora_model_ssi"=>"Book", "has_model_ssim"=>["Book"], :id=>"test-1", "object_profile_ssm"=>"{\"id\":\"test-1\",\"title\":\"Anna Karenina\",\"author\":\"Tolstoy, Leo\",\"abstract\":\"Considered by some to be the greatest novel ever written, Anna Karenina is Tolstoy's classic tale of love and adultery set against the backdrop of high society in Moscow and Saint Petersburg.\",\"head_id\":null,\"tail_id\":null}", "title_tesim"=>["Anna Karenina"], "author_tesim"=>["Tolstoy, Leo"], "abstract_tesim"=>["Considered by some to be the greatest novel ever written, Anna Karenina is Tolstoy's classic tale of love and adultery set against the backdrop of high society in Moscow and Saint Petersburg."], "child_object_ids_ssim"=>[]}
```

Now when you call `.to_solr` on a Book it returns a solr document with fields named `title_tesim` and `author_tesim` that contain your title and author values.  Those are the field names that we will add to Blacklight's queries in [[Lesson: Make Blacklight Return Search Results]].


### Step 11: Re-index objects in Solr

Now we'll call the ```update_index``` method, which republishes the Solr document using the changes we've made.

```text
col.update_index
=> {"responseHeader"=>{"status"=>0, "QTime"=>13}}
b.update_index
=> {"responseHeader"=>{"status"=>0, "QTime"=>10}} 
```

If you refresh the document result from solr ([[http://localhost:8983/solr/select?q=col-1]]) you should see that the title field has been added to the solr_document:

```xml
<arr name="title_tesim">
    <str>Books by Tolstoy</str>
</arr>
```

If you refresh the document result from solr ([[http://localhost:8983/solr/select?q=test-1]]) you should see that the index.as fields have been added to the solr_document:

```xml
<arr name="title_tesim">
    <str>Anna Karenina</str>
</arr>
<arr name="author_tesim">
    <str>Tolstoy, Leo</str>
</arr>
<arr name="abstract_tesim">
    <str>Considered by some to be the greatest novel ever written, Anna Karenina is Tolstoy's classic tale of love and adultery set against the backdrop of high society in Moscow and Saint Petersburg.</str>
</arr>
```

**Aside:** The strange suffixes on the field names are provided by [solrizer](http://github.com/projecthydra/solrizer). You can read about them in the [solrizer documentaton](https://github.com/projecthydra/hydra-head/wiki/Solr-Schema). In short, the **_tesim** suffix tells Solr to treat the values as _**t**ext_ in the _**e**nglish_ language that should be _**s**tored_, _**i**ndexed_ and allowed to be _**m**ultivalued_. This _tesim suffix is a useful catch-all that gets your searches working predictably with minimal fuss. As you encounter cases where you need to index your content in more nuanced ways, there are ways to change these suffixes in order to achieve different results in Solr.

#### Why don't the Collection and Book show up in Blacklight?

Now your object is indexed properly, but it **won't show up in Blacklight's search results** until you've turned off access controls and added the appropriate fields to Blacklight's queries.

### Step 8: Commit your changes

Now that we've got our model working, it's a great time to commit to git:

```text
git add .
git commit -m "Create collection and book models using PCDM"
```

# Next Step
Go on to [[Lesson: Make Blacklight Return Search Results]] or return to the [[Dive into Hydra PCDM]] page.

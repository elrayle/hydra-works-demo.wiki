## Welcome to the hydra-works-demo wiki!

This is a completed version of the rails app created by the [Dive into Hydra-Works](https://github.com/projecthydra-labs/hydra-works/wiki/Dive-into-Hydra-Works) tutorial.

As part of Hydra Connect 2015, there was a session titled Under the Hood of Hydra-Works and PCDM.  Part of that session discussed the different kinds of LDP containers and gave examples of code to create each kind.  

The classes for the containers are in this rails app under directory `app/models/under_the_hood`.  The following are basic directions for how to use those classes to explore LDP containers in Fedora.

### Object to be Contained

__Model Code:__ `app/models/under_the_hood/page.rb` - `UnderTheHood::Page`
```
module UnderTheHood
  class Page < ActiveFedora::Base
    property :page_number, 
             predicate: ::RDF::URI.new('http://opaquenamespace.org/hydra/pageNumber'), 
             multiple: false
  end
end
```

Run the following code to create a page to include in the various containers.  We create only one page and re-use it in all the containers.

```
page = UnderTheHood::Page.new(id: 'pg-21')
page.save
```

### Basic Containers

__Model Code:__ `app/models/under_the_hood/book_basic.rb` - `UnderTheHood::BookBasic`
```
module UnderTheHood
  class BookBasic < ActiveFedora::Base
    # create a basic container
    contains :page, class_name: 'ActiveFedora::Base'
  end
end
```

I did not have luck creating a working model for basic containers.  You can see the model code I tried to use in `book_basic.rb`.  The code I tried to use put the page in the container is...

```
page = UnderTheHood::Page.find('pg-21')
bbook = UnderTheHood::BookBasic.new(id: 'bb-21')
bbook.page = page
bbook.save
```

When I save bbook, I get an error...

```
NoMethodError: undefined method `serialize!' for #<UnderTheHood::Page id: "pg-21", page_number: nil>
```

### Direct Container

__Model Code:__ `app/models/under_the_hood/book_direct.rb` - `UnderTheHood::BookDirect`
```
# create a direct container
module UnderTheHood
  class BookDirect < ActiveFedora::Base
    directly_contains :pages, 
                      has_member_relation: ::RDF::DC.hasPart, 
                      class_name: 'ActiveFedora::Base'
  end
end
```

Code to add page...
```
page = UnderTheHood::Page.find('pg-21')
dbook = UnderTheHood::BookDirect.new(id: 'bd-21')
dbook.pages << page
dbook.save
```

View dbook in Fedora at: [http://127.0.0.1:8983/fedora/rest/dev/bd-21]

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/elrayle/hydra-works-demo/images/fedora_bd-21.png)

#### Observations:

* predicate for pages is ldp:contains with link to /bd-21/pages 

Click link to /bd-21/pages under ldp:contains

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/elrayle/hydra-works-demo/images/fedora_bd-21_pages.png)

/bi-21/pages is the DirectContainer and has predicates...

* hasModel ActiveFedora::DirectContainer
* defines predicate to use for ldp:hasMemberRelationship - DC.hasPart (because we set it in the definition of the container)
* _Should see the page, but don't.  Not sure why._


### Indirect Container

__Model Code:__ `app/models/under_the_hood/book_indirect.rb` - `UnderTheHood::BookIndirect`
```
# create an indirect container via active-fedora gem
module UnderTheHood
  class BookIndirect < ActiveFedora::Base
    indirectly_contains :pages, 
                        has_member_relation: ::RDF::Vocab::ORE.aggregates,
                        inserted_content_relation: ::RDF::Vocab::ORE.proxyFor, 
                        class_name: 'ActiveFedora::Base',
                        through: 'ActiveFedora::Aggregation::Proxy', foreign_key: :target
                        # type_validator: ::Validators::PCDMObjectValidator
  end
end
```

Code to add page...
```
page = UnderTheHood::Page.find('pg-21')
ibook = UnderTheHood::BookIndirect.new(id: 'bi-21')
ibook.pages << page
ibook.save
```

View ibook in Fedora at: [http://127.0.0.1:8983/fedora/rest/dev/bi-21]

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/elrayle/hydra-works-demo/images/fedora_bi-21.png)

#### Observations:

* predicate for pages is ldp:contains with link to /bi-21/pages
* predicate aggregates has link to pg-21 object

Click link to /bi-21/pages under ldp:contains

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/elrayle/hydra-works-demo/images/fedora_bi-21_pages.png)

/bi-21/pages is the IndirectContainer and has predicates...

* hasModel ActiveFedora::IndirectContainer
* defines predicate to use for ldp:hasMemberRelationship - ORE.aggregates
* defines predicate to use for ldp:insertedContainerRelationship - ORE.proxyFor
* ldp:contains has link /bi-21/pages/_UUID_

Click link to /bi-21/pages/_UUID_ under ldp:contains

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/elrayle/hydra-works-demo/images/fedora_bi-21_pages_UUID.png)

/bi-21/pages/_UUID_ is the proxy that gets automatically created under the IndirectContainer each time a new page is added.

* model is ActiveFedora::Aggregation::Proxy
* predicate proxyFor points to page pg-21


### Aggregation Container

__Model Code:__ `app/models/under_the_hood/book_aggregation.rb` - `UnderTheHood::BookAggregation`
```
# create an ORE aggregation indirect container via activefedora-aggregations gem
module UnderTheHood
  class BookAggregation < ActiveFedora::Base
    aggregates :pages, 
               predicate: Hydra::PCDM::Vocab::PCDMTerms.hasMember, 
               class_name: 'ActiveFedora::Base'
               # type_validator: type_validator
  end
end
```

Code to add page...
```
page = UnderTheHood::Page.find('pg-21')
abook = UnderTheHood::BookAggregation.new(id: 'ba-21')
abook.pages << page
abook.save
```

View abook in Fedora at: [http://127.0.0.1:8983/fedora/rest/dev/ba-21]

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/elrayle/hydra-works-demo/images/fedora_ba-21.png)

Observations:

* predicate for pages is ldp:contains with link to /ba-21/pages
* predicate PCDM.hasMember is a subclass or ORE.aggregates and has link to pg-21 object
* predicate first is IANA.first and points to proxy of first resource in the list
* predicate last is IANA.last and points to proxy of last resource in the list

Click link to /ba-21/pages under ldp:contains

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/elrayle/hydra-works-demo/images/fedora_ba-21_pages.png)

/ba-21/pages is the IndirectContainer and has predicates...

* hasModel ActiveFedora::IndirectContainer
* defines predicate to use for ldp:hasMemberRelationship - PCDM.hasMembers (subclass of ORE.aggregates)
* defines predicate to use for ldp:insertedContainerRelationship - ORE.proxyFor
* ldp:contains has link /ba-21/pages/_UUID_

Click link to /ba-21/pages/_UUID_ under ldp:contains

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/elrayle/hydra-works-demo/images/fedora_ba-21_pages_UUID.png)

/ba-21/pages/_UUID_ is the proxy that gets automatically created under the IndirectContainer each time a new page is added.

* model is ActiveFedora::Aggregation::Proxy
* predicate proxyFor points to page pg-21
* predicate proxyIn points to ba-21
* predicate next is IANA.next and points to proxy of next resource in the list  (NOT SHOWN)
* predicate prev is IANA.prev and points to proxy of prev resource in the list  (NOT SHOWN)

_NOTE: prev and next are not in the proxy because there is only one resource in the container._


Create a second book and see next and prev added.

```
page2 = UnderTheHood::Page.new(id: 'pg-22')
page2.save

abook = UnderTheHood::BookAggregation.find('ba-21')
abook << page2
abook.save
```

The proxy for pg-21 will have a next predicate.  The proxy for pg-22 will have a prev predicate.

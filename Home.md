## Welcome to the hydra-works-demo wiki!

This is a completed version of the rails app created by the [Dive into Hydra-Works](https://github.com/projecthydra-labs/hydra-works/wiki/Dive-into-Hydra-Works) tutorial.

As part of Hydra Connect 2015, there was a session titled Under the Hood of Hydra-Works and PCDM.  Part of that session discussed the different kinds of LDP containers and gave examples of code to create each kind.  

The classes for the containers are in this rails app under directory `app/models/under_the_hood`.  The following are basic directions for how to use those classes to explore LDP containers in Fedora.

### Object to be Contained

__Model Code:__ `app/models/under_the_hood/page.rb` - `UnderTheHood::Page`

Run the following code to create a page to include in the various containers.  We create only one page and re-use it in all the containers.

```
page = UnderTheHood::Page.new(id: 'pg-21')
page.save
```

### Basic Containers

__Model Code:__ `app/models/under_the_hood/book_basic.rb` - `UnderTheHood::BookBasic`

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

Code to add page...
```
page = UnderTheHood::Page.find('pg-21')
dbook = UnderTheHood::BookDirect.new(id: 'bd-21')
dbook.pages << page
dbook.save
```

View dbook in Fedora at: [http://127.0.0.1:8983/fedora/rest/dev/bd-21]

Observations:

### Indirect Container

__Model Code:__ `app/models/under_the_hood/book_indirect.rb` - `UnderTheHood::BookIndirect`

Code to add page...
```
page = UnderTheHood::Page.find('pg-21')
ibook = UnderTheHood::BookIndirect.new(id: 'bi-21')
ibook.pages << page
ibook.save
```

View ibook in Fedora at: [http://127.0.0.1:8983/fedora/rest/dev/bi-21]

Observations:

### Aggregation Container

__Model Code:__ `app/models/under_the_hood/book_aggregation.rb` - `UnderTheHood::BookAggregation`

Code to add page...
```
page = UnderTheHood::Page.find('pg-21')
abook = UnderTheHood::BookAggregation.new(id: 'ba-21')
abook.pages << page
abook.save
```

View abook in Fedora at: [http://127.0.0.1:8983/fedora/rest/dev/ba-21]

Observations:



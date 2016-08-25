## Understanding Hecks

### Hecks Databases
Hexagonal architecture moves the domain to the center of your programming world.  This means that how you persist the data can be an afterthought.  Once a domain is well tested and in-line with your product vision, you can adapt your database to the Domain.  Hecks makes it fairly easy to use Active Record to connect to your database.

#### In-Memory "Mock" Database
By default, hexagons use a super-fast in-memory adapter.  This adapter is fast!  In fact it is preferred to utilize this default adapter during tests to completely avoid stubbing and mocking calls to the database.  See testing below.

#### ActiveRecord SQL Database
Here we'll have some notes on generating an activerecord database adapter for you hexagon.

### Queries and Commands
Hecks provides a separate api for reading (Queries) and performing operations (Commands) on the database.  For example, when generating a CRUD interface, `CUD` are commands and `R` is a query.

### Testing
No stubbing, no mocking!  Blazingly fast tests because Hexagons always talk to the in-memory database by default.

```
module Ph2::Domain::Pizzas
  describe UseCases::Create do
    it 'creates a pizza' do
      pizza_attributes = { name: "White Pizza", toppings: ['garlic', 'chicken'] }
      UseCases::Create.new(args: pizza_attributes).call
      expect(Queries::Read.new.run(id: 1).name).to == "White Pizza"
    end
  end
end
```



## Developing with Hexagons and Rails
### 1. Create a PizzaHexagon Gem
### 2. Hook up to Rails Resources

## Domain Driven Design Key Concepts
* Aggregates
* Entities
* Values
* Repositories
* Commands

## Hexagonal Architecture Key Concepts
* Hexagon
* Ports (driver and driven)
* Port Adapters
* Mock Database (in-memory)

## Features
* Supports CRUD Commands out of the box
*

## Ports
  Ports and adapters are used to organize services that may be provided by your hexagons, such as a web server that supports crud operations on your Domain Modules.
### User Commands (Driver)
  The "native" port of your Hexagon uses Commands that operate with real Domain objects
### Data (Driven)
  By default your hexagon uses a mock database or in-memory repository to persist aggregates

## Adapters
  Adapters fall into two categories, those that can drive a domain and those that are driven by the domain.  Hecks allows you to generate driving adapters like HTTP, JSON, and Validator, as well as driven adapters like SQL, Couch, and SQLDummy(an in memory repository).

### Driving Adapters
#### HTTP
  An http server that provides CRUD access to your Heckson modules.
#### JSON
  An http server that provides CRUD access to your Heckson modules.
#### Validations
  This adapter will provide a client with human friendly feedback when trying to call commands
### Driven Adapters
#### SQL
  Implemented with Active Record, this adapter allows you to persist your aggregates to a SQL database
#### CouchDB
  An object store adapter.  Save your aggregates as object graphs

## How to Meditate

### Method:

Pay attention and relax

### Notes:

Everything happens in the moment
"The moment" is another way of saying "Now".

You are seeing, hearing, smelling, tasting, and breathing right now.
Thoughts are a signal that you are not in the moment.

Pay attention and relax. In the moment, everything is the truth as it is.
Future thinking brings fear, Past thinking brings regret.

So Just right now, what is the truth?
In the morning, it is bright. In the evening, it is dark.

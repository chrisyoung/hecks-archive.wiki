# Why?
We want to work with people who know their shit to build software that is helpful.

# Common Vernacular

Further, we want to collaborate with Domain experts to develop and model a common language that describes business processes in non ambiguous manner.  In DDD they call this common language, the "Ubiquitous Language".  It is called this because the language being modeled should be commonly understood by the people working with it.

I wish good ideas didn't have names.  As soon as we hear a name we think, "that's probably bullshit".  Or it's "too hard".  But no matter what we think about a good idea it is still a good idea. "Pizza", for instance, is a good idea.  Here's the way I might talk about a pizza and I bet you might too:

```
Me: I would like to order a pizza with pineapple and ham

Pizza Guy: We have a Hawaiian pizza with those toppings, would you like that?

M: What does that cost?

P: $10.00

M: Can I add Onion to that?

P: Sure, toppings are $1 extra.

M: Okay, add onions.

P: Will that be all?

M: Yes, thanks.
```

That is not bullshit.  That is all about Pizza.  

## You're Diving me Crazy!

Collaborate with Domain experts to develop and model a common language that describes business processes in non ambiguous manner.  

Work with people who know their shit to build software that is helpful.

In this case I will be the pizza domain expert.  I have made pizza, I have eaten pizza, I have purchased pizza, I have burned the shit out of the roof of my mouth with pizza, etc.

* A pizza has a name, like "Hawaiian"
* A pizza has many toppings, like, "Pineapple", "Ham", and "Onion"
* A added topping has a price, like, $1
* A pizza has a price, like, $10

In the interest of keeping the most simple of domains so that the surrounding detail of hexagonal architecture can be more clearly understood without getting confounded with the Domain.  That being said, here is an even simpler description of a pizza

* A pizza has a name, like "Hawaiaan"
* A pizza has many toppings
* A topping has a name, like "Pepperoni"

Here's how we could draw that in UML:
```
     ┌─────────┐
     │  Pizza  │ 
     │  -----  │ 
     │   Name  │ 
     └─────────┘ 
          *     
          ┃     
          ▼     
     ┌─────────┐ 
     │ Topping │ 
     │ ------- │ 
     │  Name   │
     └─────────┘
```

## Jargon
Here's some further things we can say from a DDD Perspective:

* A pizza is an entity
* A topping is a value object
* A pizza is an aggregate head

We could draw that like this:
```
          ┌─────Pizzas Aggregate──┐ 
          │                       │ 
          │       ┌────────┐      │ 
          │       │  Pizza │      │ 
          │  ◎────│  ----- │      │ 
          │       │  Name  │      │ 
          │       └────────┘      │ 
          │            *          │ 
          │            ┃          │ 
          │            ▼          │ 
          │       ┌───── ───┐     │ 
          │       │ Topping │     │ 
          │       │ ------- │     │ 
          │       │ Name    │     │ 
          │       └─────────┘     │ 
          │                       │ 
          └───────────────────────┘ 
                  ◎── = Aggregate Head
```

* A hexagon wraps the domain

```
┌─────────────────────────Hexagon────────────────────────────┐
│ ┌───────────────────────────────────────────────────────┐  │
│ │  ┌─────────────────Pizzas Aggregate────────────────┐  │  │
│ │  │                                                 │  │  │
│ │  │                   ┌────────┐                    │  │  │
│ │  │                   │ Pizza  │                    │  │  │
│ │  │              ◎────│ -----  │                    │  │  │
│ │  │                   │  Name  │                    │  │  │
│ │  │                   └────────┘                    │  │  │
│ │  │                        *                        │  │  │
│ │  │                        ┃                        │  │  │
│ │  │                        ▼                        │  │  │
│ │  │                   ┌────────┐                    │  │  │
│ │  │                   │Topping │                    │  │  │
│ │  │                   │------- │                    │  │  │
│ │  │                   │  Name  │                    │  │  │
│ │  │                   └────────┘                    │  │  │
│ │  │                                                 │  │  │
│ │  │  * A Pizza is the head of the Pizzas aggregate  │  │  │
│ │  │  * A Pizza is an entity                         │  │  │
│ │  │  * A Pizza has a name                           │  │  │
│ │  │  * A Pizza has many Toppings                    │  │  │
│ │  │  * A Topping is a value object                  │  │  │
│ │  │  * A Topping has a name                         │  │  │
│ │  └─────────────────────────────────────────────────┘  │  │
│ └───────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
                                         ◎── = Aggregate Head
```





# Domain Driven Design
[Domain Driven Design](http://domainlanguage.com/ddd/reference/)

# Hexagonal Architecture
[Hexagonal Architecture](http://alistair.cockburn.us/Hexagonal+architecture)

# Domain Driven Hexagons (of pure love)
* Domains make it meaningful (Business Language is self sustaining and resolvable)
* Hexagons make it portable and pluggable (think containers).

# Hecks Databases
Hexagonal architecture moves the domain to the center of your programming world.  This means that how you persist the data can be an afterthought.  Once a domain is well tested and in-line with your product vision, you can adapt your database to the Domain.  Hecks makes it fairly easy to use Active Record to connect to your database.

## In-Memory "Mock" Database
By default, hexagons use a super-fast in-memory adapter.  This adapter is fast!  In fact it is preferred to utilize this default adapter during tests to completely avoid stubbing and mocking calls to the database.  See testing below.

## ActiveRecord SQL Database
Here we'll have some notes on generating an activerecord database adapter for you hexagon.

# Queries and Commands
Hecks provides a separate api for reading (Queries) and performing operations (Commands) on the database.  For example, when generating a CRUD interface, `CUD` are commands and `R` is a query.

# Testing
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

# Developing with Hexagons and Rails
## 1. Create a PizzaHexagon Gem
## 2. Hook up to Rails Resources

# Domain Driven Design Key Concepts
* Aggregates
* Entities
* Values
* Repositories
* Commands

# Hexagonal Architecture Key Concepts
* Hexagon
* Ports (driver and driven)
* Port Adapters
* Mock Database (in-memory)

# Features
* Supports CRUD Commands out of the box

# Ports
  Ports and adapters are used to organize services that may be provided by your hexagons, such as a web server that supports crud operations on your Domain Modules.
## User Commands (Driver)
  The "native" port of your Hexagon uses Commands that operate with real Domain objects
## Data (Driven)
  By default your hexagon uses a mock database or in-memory repository to persist aggregates

# Adapters
  Adapters fall into two categories, those that can drive a domain and those that are driven by the domain.  Hecks allows you to generate driving adapters like HTTP, JSON, and Validator, as well as driven adapters like SQL, Couch, and SQLDummy(an in memory repository).

## Driving Adapters
### HTTP
  An http server that provides CRUD access to your Heckson modules.
### JSON
  An http server that provides CRUD access to your Heckson modules.
### Validations
  This adapter will provide a client with human friendly feedback when trying to call commands
## Driven Adapters
### Events
  Clients can listen to this port and respond to important domain events like aggreagate lifecycle changes
### SQL
  Implemented with Active Record, this adapter allows you to persist your aggregates to a SQL database
### CouchDB
  An object store adapter.  Save your aggregates as object graphs
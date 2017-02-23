## Concepts for building your Domain
The Hecks Domain Builder uses a small subset of patterns used in Domain Driven design.  Here's a very brief overview of those patterns and the implications of using them to describe your domain

### Aggregates
An aggregate has a head entity (see entities below).  All operations must be done on the head.  For instance, to operate on order items, we must access them through a specific Order object which is the head of the Orders aggregate.

### Domain modules
Domain modules are synonyms for aggregates in Hecks.

### Value Objects
Value objects do not have any continuation or identity.  They can be freely copied or referenced in a domain without worrying about the value changing under your nose.  A person's age could be considered a value object.  If a 21 year old person ages a year we replace the value with 22.

### Entities
An entity has conntinuance and life cycyle and keeps a unique, unchanging identifier to reference it.  A Person is usually considered an entity.  A Person defined as having a name, age, gender can change all three attributes without changing entity.

### Repositories
A repository is used in the domain to manage lifecycles of entities and their values

### Commands
Interacting with your domain is done through command objects.

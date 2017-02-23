## Hecks Adapters
Hecks adapters will work generated domains to provide services.  This has the benefit of keeping domain logic completely seperated from implementations.  These concepts borrow heavily from those expressed in Hexagonal

### Application
The Hecks application give immediate access to all the commands available for your domain.  

### Events
The Events adapter can be used to listen for life cycle events as they occur in your Domain.  You can supply listeners and respond to these events how you see fit.  

### Logger
The logger will write the results of all commands to a log file (TBD)

### Memory Database
This is the default database used by the Hecks Application.  It is super fast and can be used in tests without mocking.  In production you'll be more likely to use a file-based repository.  See the documentation for the hecks application to see how to use different databases.

### Resource Server
This server provides access to all the commands in your domain.  Because it uses the Application adapter, you get CRUD commands out of the box.

## Hecks Packages
You can use hecks to package your domain and make it easy to deploy using Docker or Lambda.  
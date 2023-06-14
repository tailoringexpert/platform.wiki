Tailoringexpert is a multi tenant plattform to create easily, fast and reproduceable requirement documentation based on a general requirement catalog on a limited set of parameters, which characterize the specific project. 

## Features
- multi-tenant capable
  - only a limited number of interfaces are need to be implemented per tenant
- uses open source libraries to create PDF and Excel files
- REST interface provides rels to use to implement your own frontend

## Front-end
The frontend is separated from the platform to allow any user of the platform to use and implement their own frontend.
It is also available on [github](https://github.com/tailoringexpert/web)

## Tenant example
A demo tenant example can be found at [demo](https://github.com/tailoringexpert/demo).
This includes modules for
- demo implementation of tenant-specific interfaces
- liquibase database configuration
- help system
- web assets, e.g. images
- templates to be used for document creation
- base requirements catalog
- integration testing

## Related links
- [dependencies](https://github.com/tailoringexpert/dependencies)
- [tenant demo](https://github.com/tailoringexpert/demo)
- [web](https://github.com/tailoringexpert/web)

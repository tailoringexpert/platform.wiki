Interfaces that have to be implemented by a tenant are annotated with
> @TenantInterface

## Overview
![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/feature/tenant_interface_diagrams/src/site/arc42/plantuml/core/TenantInterfaces.plantuml "platform tenant interfaces")

## catalog

![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/tenant_interface_diagrams/src/site/arc42/plantuml/core/catalog/TenantInterfaces.plantuml "catalog tenant interfaces")

### DocumentService
Interface for providing generated document files of base catalogs.


## requirement
![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/tenant_interface_diagrams/src/site/arc42/plantuml/core/requirement/TenantInterfaces.plantuml "requirement tenant interfaces")

### RequirementModifiablePredicate
Predicate to indicate that a tailoring requirement is modifable. This means deletable and editable.


## screeningsheet
![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/tenant_interface_diagrams/src/site/arc42/plantuml/core/screeningsheet/TenantInterfaces.plantuml "screebingsheet tenant interfaces")

### ScreeningSheetParameterProvider
Interface for providing data given in tenant screeningsheet.

### SelectionVectorProvider
Interface for calculating a selectionvector based on provided parameters.

## tailoring
![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/tenant_interface_diagrams/src/site/arc42/plantuml/core/tailoring/TenantInterfaces.plantuml "screebingsheet tenant interfaces")

### DocumentService
Interface for providing generated document files of tailorings.

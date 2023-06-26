Interfaces that have to be implemented by a tenant are annotated with
> @TenantInterface

## Overview
![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/develop/src/site/arc42/plantuml/core/TenantInterfaces.plantuml "platform tenant interfaces")

## catalog

![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/develop/src/site/arc42/plantuml/core/catalog/TenantInterfaces.plantuml "catalog tenant interfaces")

### DocumentService
Interface for providing generated document files of base catalogs.

An implemenation example can be found as [DemoDocumentService.java](https://github.com/tailoringexpert/demo/blob/develop/tailoringexpert-demo-core/src/main/java/eu/tailoringexpert/demo/catalog/DemoDocumentService.java)

## requirement
![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/develop/src/site/arc42/plantuml/core/requirement/TenantInterfaces.plantuml "requirement tenant interfaces")

### RequirementModifiablePredicate
Predicate to indicate that a tailoring requirement is modifable. This means deletable and editable.
This is an optional interface. If not implemented by tenant, default implementation [DefaultRequirementModifiablePredicate.java](https://github.com/tailoringexpert/platform/blob/develop/tailoringexpert-core/src/main/java/eu/tailoringexpert/demo/requirement/DefaultRequirementModifiablePredicate.java) will be used.


## screeningsheet
![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/develop/src/site/arc42/plantuml/core/screeningsheet/TenantInterfaces.plantuml "screeningsheet tenant interfaces")

### ScreeningSheetParameterProvider
Interface for providing data given in tenant screeningsheet.
An implemenation example can be found as [ScreeningSheetParameterProvider.java](https://github.com/tailoringexpert/demo/blob/develop/tailoringexpert-demo-core/src/main/java/eu/tailoringexpert/demo/screeningsheet/ScreeningSheetParameterProvider.java)

### SelectionVectorProvider
Interface for calculating a selectionvector based on provided parameters.
An implemenation example can be found as [DemoSelectionVectorProvider.java](https://github.com/tailoringexpert/demo/blob/develop/tailoringexpert-demo-core/src/main/java/eu/tailoringexpert/demo/screeningsheet/DemoSelectionVectorProvider.java)

## tailoring
![alternative text](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/tailoringexpert/plattform/develop/src/site/arc42/plantuml/core/tailoring/TenantInterfaces.plantuml "screeningsheet tenant interfaces")

### DocumentService
Interface for providing generated document files of tailorings.
An implemenation example can be found as [DemoDocumentService.java](https://github.com/tailoringexpert/demo/blob/develop/tailoringexpert-demo-core/src/main/java/eu/tailoringexpert/demo/tailoring/DemoDocumentService.java)
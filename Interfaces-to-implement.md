Interfaces that have to be implemented by a tenant are annotated with
> @TenantInterface

## eu.tailoringexpert.catalog

## CatalogService
This interface is used for management of base requirement catalogs of a tenant

## DocumentService
Interface for providing generated document files of base catalogs.


## eu.tailoringexpert.tailoring

### RequirementModifiablePredicate
Predicate to indicate that a tailoring requirement is modifable. This means deletable and editable.

### ScreeningSheetParameterProvider
Interface for providing data given in tenant screeningsheet.

### SelectionVectorProvider
Interface for calculating a selectionvector based on provided parameters.

### DocumentService
Interface for providing generated document files of tailorings.

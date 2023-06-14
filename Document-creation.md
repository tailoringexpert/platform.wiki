Document will be created using
- [thymleaf](https://www.thymeleaf.org/)
- [openhtmltopdf](https://github.com/danfickle/openhtmltopdf)

Therefore each tenant has to provide at least _thymleaf templates_ for
- generating the base requirements catalog
- tailoring requirements catalog
- comparision between automatic inital tailoring and current state of tailioring
- compliance matrix

In addition, templates are treated as catalog version specific, so they must be stored in a directory with the same name as the catalog version.

## Template naming conventions
To create the documents, you need to follow naming conventions.

### Base requirements catalog
The base requirements catalog contains all possible requirements with all restrictions and selection criteria.
The file has to be named 
> basecatalog.html

### Tailoring requirements catalog
> tailoringcatalog.html

### Tailoring diff document
> comparision.html

### Compliance matrix
> cm.html

### Base DRD catalog
> basedrd.html

### DRD (optional)
> drd.html


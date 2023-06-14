A base requirements catalog contains all requirements that should be considered for a project tailoring. The format of a catalog to be imported into the platform is JSON

## Identifier

## Phase
A requirement can be assigned to none, one or more phases. In traditional space projects theses are

#### Attributes

Phases are a simple list of strings.

### json

#### Schema

#### Example
```json
[ "ZERO", "A", "B", "C", "D", "E", "F" ]
```

## DRD
A requirement could reference none, one or more DRDs. 

### Attributes

| Attribute    | Description                                                              |
|--------------|:-------------------------------------------------------------------------|
| number       | will be used to identify html template to include in document generation |
| title        | Could be used as title in requirements catalog                           |
| deliveryDate | Point in time, when delivery of documented is requested                  |
| action       | what to be performed                                                     |





A DRD is defined by its number. This is important, because the information will be used for creating a tailoring DRD document.

### json
#### Schema


#### Example
```json
{
  "number" : "02.01",
  "title" : "Product Assurance Plan",
  "deliveryDate" : "PRR; SRR; PDR; CDR",
  "action" : "AC"
}
```

## Logo

### json

#### Schema
```json
```
#### Example
```json
```


## Reference

### json

#### Schema
```json
```
#### Example
```json
```

## Complete Schema
```json
{
  "title": "catalog",
  "description": "Auto generated JSON schema based on the 'catalog' file",
  "type": "object",
  "properties": {
    "toc": {
      "type": "object",
      "properties": {
        "number": {
          "type": "string"
        },
        "requirements": {
          "type": "null"
        },
        "chapters": {
          "type": "array",
          "items": {
            "properties": {
              "number": {
                "type": "string"
              },
              "requirements": {
                "type": "array",
                "items": {
                  "properties": {
                    "reference": {
                      "type": "object",
                      "properties": {
                        "issue": {
                          "type": "null"
                        },
                        "releaseDate": {
                          "type": "null"
                        },
                        "logo": {
                          "type": "object",
                          "properties": {
                            "name": {
                              "type": "string"
                            },
                            "url": {
                              "type": "null"
                            }
                          }
                        },
                        "text": {
                          "type": "string"
                        },
                        "changed": {
                          "type": "boolean"
                        }
                      }
                    },
                    "drds": {
                      "type": "null"
                    },
                    "identifiers": {
                      "type": "array",
                      "items": {
                        "properties": {
                          "level": {
                            "type": "number"
                          },
                          "type": {
                            "type": "string"
                          },
                          "limitations": {
                            "type": "null"
                          }
                        }
                      }
                    },
                    "text": {
                      "type": "string"
                    },
                    "position": {
                      "type": "string"
                    },
                    "phases": {
                      "type": "array",
                      "items": {}
                    }
                  }
                }
              },
              "chapters": {
                "type": "null"
              },
              "name": {
                "type": "string"
              },
              "position": {
                "type": "number"
              }
            }
          }
        },
        "name": {
          "type": "string"
        },
        "position": {
          "type": "number"
        }
      }
    },
    "version": {
      "type": "string"
    }
  }
}
```
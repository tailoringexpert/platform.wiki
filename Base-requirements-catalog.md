A base requirements catalog contains all requirements that should be considered for a project tailoring. The format of a catalog to be imported into the platform is JSON

## Schema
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
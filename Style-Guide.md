## Colours
\#931a1d  
\#c1deea  
\#e11f26  

## Spelling
1. UUID is always capitalized, in every instance but in direct database queries (the way SQL standard vs PostgreSQL handles capitalization)
# API
## Error Handling
If a query returns nothing. Normally you return the error. But here we return the null object. They ask for an object within certain conditions, we give them all the objects within those conditions: null
```go
return nil, errors.New("No resources found")
```
```go
c.IndentedJSON(http.StatusNotFound, object)
```
## Endpoints Semantics
- There should be no public access to an INSERT query. All insert's need to go through a deduplication check
- Endpoints should be singular if it can only return a single resource, otherwise, it should be plural
`/person` doesn't make sense but `/person/123` does
`/persons` is used to query a group of persons
- POST is more complicated. Instead of differentiating between a single insert or a bulk insert, expect an array of objects at a plural endpoint `/persons`
```json
{
  "rows":[
    {
      "rowContentFieldName": "rowContentFieldValue"
    },
    {
      "rowContentFieldName": "rowContentFieldValue"
    }
  ]
}
```
# Database
- Table names are singular (person not persons or people)
- Table names are lowercase (campaign not CAMPAIGN)
- spaces are used with underscore not casing or not hyphen (hello_world not helloWorld or not hello-world)
# Naming Semantics + Boilerplate 
`route/table.go`
```go
func HandleGetTableByUUID(c *gin.Content){
  //Connection
  //validate Request
  //Logic
  tables, err := GetTablesByyUUID(connPool, UUID)
  if err != nil {
    if err.Error() == "No resources found" {
      c.IndentedJSON(http.StatusNotFound, campaign)
      log.Println(err)
      return
    }
    c.IndentedJSON(http.StatusBadRequest, campaign)
    log.Println(err)    
    return
  }
  c.IndentedJSON(http.StatusOK, *campaigns)
}

func GetTableByUUID(connPool *pgxpool.Pool UUID string) (*[]models.Table, error){
}
```
## Notes
- Logs after the return
- We return the err unless the resource wasn't found see [Error Handling](#error-handling)[Error Handling](#Error Handling]


# Return value
```JSON
[
  {
    "UUID":"value",
  },
  {
    "UUID":"value",
  },
  {
  }
    "UUID":"value",
]
```
# Routes
## GET /table
## POST /table
something something don't give insert access something something make sure you only accept array of objects
```JSON
{
  "rows":[
    {
      "UUID":"value",
    },
    {
      "UUID":"value",
    },    
  ]
}
```
# Error Handling
## Resource Not Found
If a query returns nothing. Normally you return the error. But here we return the null object. They ask for an object within certain conditions, we give them all the objects within those conditions: null
```go
return nil, errors.New("No resources found")
```
Then we handle it like this. Notice we return the object not the error unlike other cases
```go
c.IndentedJSON(http.StatusNotFound, object)
```
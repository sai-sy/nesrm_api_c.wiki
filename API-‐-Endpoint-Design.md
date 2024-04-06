# Naming Semantics
`route/table.go`
```go
func HandleGetTablesByUUID(c *gin.Content){
  //Connection
  //validate Request
  //Logic
  tables, err := GetTablesByyUUID(connPool, UUID)
  if err != nil {
    log.Println(err)
    c.IndentedJSON(http.StatusBadRequest, campaigns)
    return
  }
  c.IndentedJSON(http.StatusOK, *campaigns)
}

func GetTablesByUUID(connPool *pgxpool.Pool UUID string) (*[]models.Table, error){
}
```
Notice how we use "tables" instead of "table". That is because each request will return a slice/array of objects. Always an array. Semantically, we expect an array back. 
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
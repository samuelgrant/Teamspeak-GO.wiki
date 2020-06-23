## Remarks
Find and return a users information using their Database ID

**Notes:**
1. Active sessions will be nil, you can use ActiveClients() to see if they have an active session

## Signature
### Params
| Name | Type | Description | 
| ---- | ---- | ----------- |
| cldbid | int64| Target users database ID |


### Returns
| Type | Description | 
| ---- | ----------- |
| *status | Query Response |
| User | User struct |
| error | |

```golang
type User struct {
    // Database ID
    Cldbid int64

    // Unique TS ID
    Cluid string

    // Last Connection
    LastConnected string
    LastIP        string

    ActiveSessionIds []int64
    Nickname         string
}
```

## Example
```golang
qres, members, err := client.UserFindByDbId(cldbid)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
  
```

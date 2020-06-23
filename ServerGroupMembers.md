## Remarks
List the clients/users who belong to a specific server group

## Signature
### Params
| Name | Type | Description | 
| ---- | ---- | ----------- |
| sgid | int64| Target server group ID |


### Returns
| Type | Description | 
| ---- | ----------- |
| *status| Query Response |
| *[]User| An array of server group members (see below) |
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
qres, members, err := client.ServerGroupMembers(sgid)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
  
```

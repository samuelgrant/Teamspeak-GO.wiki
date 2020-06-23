## Remarks
Kicks all connected clients belonging to a user

**Notes:**
1. Kicks the user from the server

## Signature
### Params
| Name | Type | Description | 
| ---- | ---- | ----------- |
| cldbid | int64| Target users database ID |
| msg | string | Kick reason message|


### Returns
| Type | Description | 
| ---- | ----------- |
| *status| Non-standard Query Response (See Below) |
| error | |

```golang
type status struct {
    Code int64 = -1
    Message string = fmt.Sprintf("Failed to kick CLID %v \n%v\n%v", clid, qres1, err)
}
```
**qres.IsSuccess() Will Return False!**

## Example
```golang
qres, err := client.UserKickClients(cldbid, msg)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
  
```

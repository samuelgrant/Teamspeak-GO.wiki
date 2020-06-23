## Remarks
Delete a user from the database

**Notes:**
1. By deleting a user's and giving them a normal privilege key, you can use this function to remove a user's custom keyset(s)

2. The targets clients will be kicked from the server before their account is deleted

## Signature
### Params
| Name | Type | Description | 
| ---- | ---- | ----------- |
| cldbid | int64| Target user's client database ID |


### Returns
| Type | Description | 
| ---- | ----------- |
| *status| Query Response |
| error | |

## Example
```golang
qres, members, err := client.UserDelete(cldbid)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
  
```

## Remarks
Deletes a server group

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| sgid | int64 | The server group ID of the group to be deleted

### Returns
| Type | Description | 
| ---- | ----------- |
| *status| QueryResponse |
| error | |

## Example
```golang
qres, groups, err := client.ServerGroupDel(15)
if err != nil || !qres.IsSuccess {
  // Handle error or rejected server query 
}
  
```
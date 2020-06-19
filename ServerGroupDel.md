## Remarks
Deletes a server group

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| sgid | int | The server group ID of the group to be deleted
| newName | string | **[Unique]**: The desired name of the server group|

### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `servergroupcopy ssgid=%v tsgid=0 name=%v type=%v` server query |
| error | |

## Example
```golang
res, groups, err := client.ServerGroupDel(15)
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```
## Remarks
Clones a server group and its permissions. The new group will have a new name
* **Do not escape the channel name as it will be done within the function**
* **ssgid - Is the param for the group that will be cloned**

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| ssgid | int | The server group ID of the group to be copied
| newName | string | **[Unique]**: The desired name of the server group|

### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `servergroupcopy ssgid=%v tsgid=0 name=%v type=%v` server query |
| int | The ID of the server group (Returns -1 if the group could not be created) |
| error | |

## Example
```golang
res, groups, err := client.ServerGroupCopy(15, "Unescaped channel name")
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```
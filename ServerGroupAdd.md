## Remarks
Creates a server group with a given name
* **Do not escape the channel name as it will be done within the function**

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | string | **[Unique]**: The desired name of the server group|

### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `servergroupadd name=%v` server query |
| int | The ID of the server group (Returns -1 if the group could not be created) |
| error | |

## Example
```golang
res, groups, err := client.ServerGroupAdd("Unescaped channel name")
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```
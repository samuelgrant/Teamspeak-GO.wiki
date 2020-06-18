## Remarks
Returns the list of server groups that a client belongs to


## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| cliddb | int | The client database ID of the user in question |

### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `servergroupsbyclientid cldbid=%v` server query |
| *[]ServerGroup | List of server groups that the client belongs to |
| error | |

## Example
```golang
res, groups, err := client.ServerGroupsByClientDbId(token)
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```
## Remarks
Revokes a server group from a client/user


## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| sgid | int64 | The targets server group ID |
| cldbid | int64 | The targets user database ID |

### Returns
| Type | Description | 
| ---- | ----------- |
| *status | Query Response |
| error | |

## Example
```golang
qres, err := client.ServerGroupsRevokeClient(sgid, cldbid)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
```

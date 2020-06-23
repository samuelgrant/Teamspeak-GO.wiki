## Remarks
Adds a server group to a client/user


## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| sgid | int64 | The targets server group ID |
| cldbid | int64 | The targets users database ID |

### Returns
| Type | Description | 
| ---- | ----------- |
| *status | Query Response |
| error | |

## Example
```golang
qres, err := client.ServerGroupsAddClient(sgid, cldbid)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
```

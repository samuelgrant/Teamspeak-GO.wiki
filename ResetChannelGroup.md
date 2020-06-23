## Remarks
Reset a user/client's channel group to the **guest** group.

**Notes:**
1. The user will be assigned the first group with the type 'Normal' and the name 'Guest'


## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| cid  | int64 | The target channel ID |
| cldbid | int64 | The client database ID |

### Returns
| Type | Description | 
| ---- | ----------- |
| *status | Query Response |
| error | |


## Example
```golang
qres, err := client.ResetChannelGroup()
if err != nil || !qres.IsSuccess(cid, cldbid) {
  // Handle error or rejected server query 
}
```

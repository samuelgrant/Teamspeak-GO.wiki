## Remarks
Changes the channel group for a user/client

**Notes:**
1. A user has one channel group per channel, these must be set one at a time

2. If the user is not assigned a channel group, they will inherit the rights of the guest group

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| cgid | int64 | The desired channel group ID |
| cid  | int64 | The target channel ID |
| cldbid | int64 | The client database ID |

### Returns
| Type | Description | 
| ---- | ----------- |
| *status | Query Response |
| error | |


## Example
```golang
qres, err := client.SetChannelGroup()
if err != nil || !qres.IsSuccess(cgid, cid, cldbid) {
  // Handle error or rejected server query 
}
```

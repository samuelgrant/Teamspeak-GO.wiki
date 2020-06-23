## Remarks
Stops a virtual server

**Notes:**
1. Connected clients will be disconnected


## Signature
### Params
| Name | Type  | Description |
| ---- | ----- | ----------- |
| sid  | int64 | Server ID for the target virtual server |

### Returns
| Type | Description | 
| ---- | ----------- |
| *status| Query Response |
| error | |

## Example
```golang
qres, err := client.ServerStop(sid)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
  
```

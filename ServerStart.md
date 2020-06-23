## Remarks
Starts a virtual server making it available for client connections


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
qres, err := client.ServerStart(sid)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
  
```

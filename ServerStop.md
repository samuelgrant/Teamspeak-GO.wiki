## Remarks
Stops a virtual server

* **Connected clients will be disconnected**


## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| sid  | int  | Server ID for the target virtual server |

### Returns
| Type | Description | 
| ---- | ----------- |
| *status| Query response |
| error | |

## Example
```golang
qres, err := client.ServerStop(sid)
if err != nil || !res.IsSuccess() {
  // Handle error or rejected server query 
}
  
```

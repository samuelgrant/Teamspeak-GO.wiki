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
| *QueryResponse | TeamSpeaks response to the `serverstop sid=%v` server query |
| error | |

## Example
```golang
res, err := client.Stop(sid)
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```

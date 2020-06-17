## Remarks
Starts a virtual server making it available for client connections


## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| sid  | int  | Server ID for the target virtual server |

### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `serverstart sid=%v` server query |
| error | |

## Example
```golang
res, err := client.Start(sid)
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```

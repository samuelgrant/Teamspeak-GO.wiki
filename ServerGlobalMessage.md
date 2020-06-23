## Remarks
Send a global message to the selected server

**Notes:**
1. Do not encode the message string, this is done inside the function

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| msg | string | The message to be sent in the global text channel of the selected server |
### Returns
| Type | Description | 
| ---- | ----------- |
| *status | Query Response |
| error | |

## Example
```golang
qres, err := client.ServerGlobalMessage("Unescaped message string")
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
```

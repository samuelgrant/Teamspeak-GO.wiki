## Remarks
Send a global message to the selected server

* **DO NOT: Encode the message string, this is done inside the function**

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| msg | string | The message to be sent in the global text channel of the selected server |
### Returns
| Type | Description | 
| ---- | ----------- |
| *status | QueryResponse |
| error | |

## Example
```golang
res, err := client.ServerGlobalMessage("Unescaped message string")
if err != nil || !res.IsSuccess() {
  // Handle error or rejected server query 
}
  
```

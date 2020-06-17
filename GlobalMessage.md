## Remarks
Send a global message to the [selected server](https://github.com/samuelgrant/Teamspeak-GO/wiki/Use-(Select-a-Virtual-Server))

* **DO NOT: Encode the message string, this is done inside the function**

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| msg | string | The message to be sent in the global text channel of the selected server |
### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `globalmessage msg=%v` server query |
| error | |

## Example
```golang
res, err := client.GlobalMessage("Unescaped message string")
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```

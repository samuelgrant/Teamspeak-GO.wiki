## Remarks
End the server query session with the TeamSpeak server and close the TCP connection.

## Signature
### Params
n/a

### Returns
| Type | Description | 
| ---- | ----------- |
| error | |

## Example
```golang
  err := client.Disconnect()
  if err != nil {
    // Handle errors that occurred when trying to disconnect from the server.
    // You can probably just use os.Exit(1)
  }
```

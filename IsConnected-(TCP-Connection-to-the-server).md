## Remarks
Checks if the library has an open TCP connection to a TeamSpeak server

* **This function may not work as expected, if you have issues please open a [Git Issue](../issues/new)**

## Signature
### Params
n/a
### Returns
| Type | Description | 
| ---- | ----------- |
| bool| Result of pinging the server |

## Example
```golang
  res := client.IsConnected()
  if !res {
    // Code to be executed if IsConnected() returns false
  }
```

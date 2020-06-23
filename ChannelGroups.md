## Remarks
Returns a list of template, query and normal channel groups

**Notes:**
1. Query and Template group types cannot be given to normal clients

## Signature
### Params
N/A

### Returns
| Type | Description | 
| ---- | ----------- |
| *status | Query Response |
| []ChannelGroup | Template, query and normal channel groups on the virtual server (see below) |
| error | |

```golang
const (
    TemplateGroup GroupType = 0
    RegularGroup  GroupType = 1
    QueryGroup    GroupType = 2
)

type ChannelGroup struct {
    Id   int64
    Name string
    Type GroupType
}
```

## Example
```golang
qres, groups,  err := client.ChannelGroups()
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
```

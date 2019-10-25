# GET /nodes

GET a list of all public nodes.

### HTTP Request

``` 
GET https://api.farmlab.team/nodes/
```

### Request parameters

Do not supply request params with this method.

### Required request headers

| Name | Value |
|:-----|:------|
| Authorization | -Token- |

### Optional request headers

| Name | Value |
|:-----|:------|
| accept | application/json |

### Request body

Do not supply a body with this method.

### Example

##### Request

``` 
GET https://api.farmlab.team/nodes
```

##### Response

``` json
[
  {
    "status": true,
    "allowPublicStats": true,
    "_id": "5dac6817b97a6629ec4ec805",
    "label": "Development Node Alfa",
    "liveSince": "2019-10-20T13:58:47.025Z",
    "__v": 0
  },
  {
    "status": true,
    "allowPublicStats": true,
    "_id": "53hu208eefa6629ec4ec9906",
    "label": "Development Node Beta",
    "liveSince": "2019-23-20T13:58:47.025Z",
    "__v": 0
  },
  ...
]
```

### Remarks

None


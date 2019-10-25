# GET /nodes

GET the details of a node.

### HTTP Request

``` 
GET https://api.farmlab.team/nodes/:id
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
GET https://api.farmlab.team/nodes/5dac6817b97a6629ec4ec805
```

##### Response

``` json
{
  "sensors": {
    "airtemp": [],
    "watertemp": [],
    "lightstr": [],
    "airhumidity": [],
    "waterph": []
  },
  "actuators": {
    "lightint": {
      "value": -1,
      "lastChange": "2019-10-20T13:58:47.025Z"
    },
    "flowpump": {
      "value": -1,
      "lastChange": "2019-10-20T13:58:47.025Z"
    },
    "foodpump": {
      "value": -1,
      "lastChange": "2019-10-20T13:58:47.025Z"
    }
  },
  "status": true,
  "allowPublicStats": true,
  "members": [
    "5da9f9d8385cce1829a663bb"
  ],
  "actions": [],
  "_id": "5dac6817b97a6629ec4ec805",
  "label": "Development Node Alfa",
  "macAddress": "AA:AA:AA:AA:AA:AA",
  "liveSince": "2019-10-20T13:58:47.025Z",
  "__v": 0
}
```

### Remarks

None


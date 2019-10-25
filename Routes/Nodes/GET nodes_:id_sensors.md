# GET /nodes

GET the details and sensor readings of a node.

### HTTP Request

``` 
GET https://api.farmlab.team/nodes/:id/sensors
```

### Optional Request parameters

| Name | Value | Default |
|:-----|:------|:--------|
| limit | number | 50 |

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
GET https://api.farmlab.team/nodes/5dac6817b97a6629ec4ec805/sensors?limit=2
```

##### Response

``` json
{
  "sensors": {
    "airtemp": [...],
    "watertemp": [...],
    "lightstr": [
      {
        "value": 2300,
        "timestamp": "2019-10-21T07:55:34.824Z"
      },
      {
        "value": 2300,
        "timestamp": "2019-10-21T07:50:15.946Z"
      }
    ],
    "airhumidity": [...],
    "waterph": [...]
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
    {
      "_id": "5da9f9d8385cce1829a663bb",
      "firstname": "Administrator",
      "lastname": "Global"
    }
  ],
  "_id": "5dac6817b97a6629ec4ec805",
  "label": "Development Node Alfa",
  "liveSince": "2019-10-20T13:58:47.025Z"
}
```

### Remarks

None


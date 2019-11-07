# GET /nodes/public

GET a list of all public nodes.

### HTTP Request

``` 
GET https://api.farmlab.team/nodes/public
```

### Request parameters

Do not supply request parameters with this method.

### Optional request headers

| Name | Value |
|:-----|:------|
| Accept | application/json |

### Request body

Do not supply a body with this method.

### Example

##### Request

``` 
GET https://api.farmlab.team/nodes/public
```

##### Response

``` json
[
    {
        "sensors": {
            "airtemp": {
                "value": 13.5,
                "history": [
                    {
                        "value": 13.5,
                        "timestamp": "2019-11-07T17:35:24.200Z"
                    },
                    {
                        "value": 10.8,
                        "timestamp": "2019-11-07T17:30:24.189Z"
                    },
                    {
                        "value": 1,
                        "timestamp": "2019-11-07T17:25:24.175Z"
                    }
                ],
                "timestamp": "2019-11-07T17:35:24.200Z"
            },
            "watertemp": {
                "value": 14.5,
                "history": [
                    {
                        "value": 14.5,
                        "timestamp": "2019-11-07T17:35:24.202Z"
                    },
                    {
                        "value": 17.2,
                        "timestamp": "2019-11-07T17:30:24.187Z"
                    },
                    {
                        "value": 20.5,
                        "timestamp": "2019-11-07T17:25:24.179Z"
                    }
                ],
                "lastChange": "2019-11-07T13:57:41.103Z",
                "timestamp": "2019-11-07T17:35:24.202Z"
            },
            "lightstr": {
                "value": 3529,
                "history": [
                    {
                        "value": 3529,
                        "timestamp": "2019-11-07T17:35:24.206Z"
                    },
                    {
                        "value": 7701,
                        "timestamp": "2019-11-07T17:30:24.192Z"
                    },
                    {
                        "value": 1608,
                        "timestamp": "2019-11-07T17:25:24.177Z"
                    }
                ],
                "timestamp": "2019-11-07T17:35:24.206Z"
            },
            "airhumidity": {
                "value": 41.5,
                "history": [
                    {
                        "value": 41.5,
                        "timestamp": "2019-11-07T17:35:24.208Z"
                    },
                    {
                        "value": 8,
                        "timestamp": "2019-11-07T17:30:24.195Z"
                    },
                    {
                        "value": 36.1,
                        "timestamp": "2019-11-07T17:25:24.183Z"
                    }
                ],
                "timestamp": "2019-11-07T17:35:24.208Z"
            },
            "waterph": {
                "value": 13.9,
                "history": [
                    {
                        "value": 13.9,
                        "timestamp": "2019-11-07T17:35:24.204Z"
                    },
                    {
                        "value": 9.8,
                        "timestamp": "2019-11-07T17:30:24.191Z"
                    },
                    {
                        "value": 6.8,
                        "timestamp": "2019-11-07T17:25:24.181Z"
                    }
                ],
                "timestamp": "2019-11-07T17:35:24.204Z"
            }
        },
        "actuators": {
            "lightint": {
                "value": -1,
                "history": [],
                "timestamp": "2019-11-07T13:57:41.103Z"
            },
            "flowpump": {
                "value": -1,
                "history": [],
                "timestamp": "2019-11-07T13:57:41.103Z"
            },
            "foodpump": {
                "value": -1,
                "history": [],
                "timestamp": "2019-11-07T13:57:41.103Z"
            }
        },
        "status": true,
        "allowPublicStats": true,
        "actions": [],
        "_id": "5dc422d53b1e220014ad3a6b",
        "label": "Development Node Alfa",
        "macAddress": "AA:AA:AA:AA:AA:AA",
        "liveSince": "2019-11-07T13:57:41.103Z"
    }
]
```

### Remarks

This only returns nodes where the allowPublicStats flag is set to true. No authorization required.
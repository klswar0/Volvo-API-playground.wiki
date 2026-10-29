# Location API

## GET /location/v1/vehicles/{vin}/location
scopes: openid, location:read
Description: Get the location of a vehicle.
Headers:
- Authorization: Bearer {access_token}
- Accept: application/json
- vcc-api-key: {api_key}
response:
```
{
  "status": 200,
  "operationId": "1cdc92db-019c-41a0-99d4-4ac297cf446e",
  "data": {
    "type": "Feature",
    "properties": {
      "heading": "129",
      "timestamp": "2023-06-19T09:29:49Z"
    },
    "geometry": {
      "type": "Point",
      "coordinates": [11.968305241889837, 57.68877828654959, 0.0]
    }
  }
}
```
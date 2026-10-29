# Energy API

## Reused terms

### Auth header
- ***authorization*** access token generated through OAuth2
- ***vcc-api-key*** your API key
- ***Accept*** application/json or */*

## Get energy capabilities
### GET: /energy/v2/vehicles/{VIN}/capabilities
> This endpoint returns the energy capabilities supported by the vehicle.

Scopes: `openid`, `energy:capability:read`

It needs ***auth header*** and VIN (PATH).

```json
{
  "getEnergyState": {
    "isSupported": <bool>,
    "batteryChargeLevel": {
      "isSupported": <bool>
    },
    "electricRange": {
      "isSupported": <bool>
    },
    "chargerConnectionStatus": {
      "isSupported": <bool>
    },
    "chargingSystemStatus": {
      "isSupported": <bool>
    },
    "chargingType": {
      "isSupported": <bool>
    },
    "chargerPowerStatus": {
      "isSupported": <bool>
    },
    "estimatedChargingTimeToTargetBatteryChargeLevel": {
      "isSupported": <bool>
    },
    "targetBatteryChargeLevel": {
      "isSupported": <bool>
    },
    "chargingCurrentLimit": {
      "isSupported": <bool>
    },
    "chargingPower": {
      "isSupported": <bool>
    }
  }
}
```

## Get energy state
### GET: /energy/v2/vehicles/{VIN}/state
> This endpoint returns the latest energy state of the vehicle.

Scopes: `openid`, `energy:state:read`

It needs ***auth header*** and VIN (PATH).

```json
{
  "batteryChargeLevel": {
    "status": "OK",
    "value": <number>,
    "unit": "percentage",
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "electricRange": {
    "status": "OK",
    "value": <number>,
    "unit": "km",
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "chargerConnectionStatus": {
    "status": "OK",
    "value": <str>,
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "chargingStatus": {
    "status": "OK",
    "value": <str>,
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "chargingType": {
    "status": "OK",
    "value": <str>,
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "chargerPowerStatus": {
    "status": "OK",
    "value": <str>,
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "estimatedChargingTimeToTargetBatteryChargeLevel": {
    "status": "OK",
    "value": <number>,
    "unit": "minutes",
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "chargingCurrentLimit": {
    "status": "OK",
    "value": <number>,
    "unit": "ampere",
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "targetBatteryChargeLevel": {
    "status": "OK",
    "value": <number>,
    "unit": "percentage",
    "updatedAt": "2026-07-06T20:32:17.170Z"
  },
  "chargingPower": {
    "status": "OK",
    "value": <number>,
    "unit": "watts",
    "updatedAt": "2026-07-06T20:32:17.170Z"
  }
}
```

If a property is not supported, its response is:

```json
{
  "status": "ERROR",
  "code": "PROPERTY_NOT_FOUND",
  "message": "No valid value could be found for the requested property"
}
```

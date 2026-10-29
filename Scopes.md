# Scopes
Scopes are like permission. They give access to stuff

Scopes list:

```
"openid",
"conve:battery_charge_level","conve:brake_status","conve:climatization_start_stop","conve:command_accessibility","conve:commands","conve:connectivity_status","conve:diagnostics_engine_status","conve:diagnostics_workshop","conve:doors_status","conve:engine_start_stop","conve:engine_status","conve:environment","conve:fuel_status","conve:honk_flash","conve:lock","conve:lock_status","conve:navigation","conve:odometer_status","conve:trip_statistics","conve:tyre_status","conve:unlock","conve:vehicle_relation","conve:warnings","conve:windows_status",
"location:read",
"energy:capability:read", "energy:state:read"
```

### which scope do I need ?
You can see them in the official or mine docs beside the endpoint information 

## Limitations 
- Oauth2 doesn’t check scopes 

## Editing scopes for an api key:
- dashboard
- api call (see internal index ADD LINK)

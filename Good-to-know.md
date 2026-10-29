# Built in api keys:
* vcc_api_key
* all_values
* vcc_api_key_Oauth2

These are regenerated on every startup

# Forcing an Invoice status 
In all POST endpoints the response contains an invoice that can be force by setting an attribute `nextInvoice` to that invoice (see invoice options in docs)
Note: you have to use the API endpoint to set that or create scenario with it

# How to know If the car is sensus or AAOS?
You can do a `commands` endpoint ( ADD link) and check if lock-with-reduced-guard is present (not the 1:1 value) then it is a AAOS 

# Want to test and expire the OAuth2 token for your API key?
You can use the endpoint `POST /internal/oauth2/expire` to expire the OAuth2

# The dashboard isn’t readable
Try the new dashboard there is a button for it
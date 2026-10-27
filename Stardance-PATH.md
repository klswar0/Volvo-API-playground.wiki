# Stardance tutorial

Hi if you reading this it mostly likely you come from stardance page.

This page should make you easier how to use and test my dev tool.

If you have any question make a comment on stardance on contact me on slack

# Paths you can take:
- [**easy**](https://github.com/klswar0/Volvo-API-playground/wiki/Stardance-PATH#easy) if you don't feel very good at checking something like this
(it could mean you don't test everything)
- [**medium**](https://github.com/klswar0/Volvo-API-playground/wiki/Stardance-PATH#medium)  if you know around coding 
- [**hard**](https://github.com/klswar0/Volvo-API-playground/wiki/Stardance-PATH#hard) skip this page and go to testing!

# EASY


1. Use the compare app
 - to use it you need to create account in Volvo developer portal
 - this App will show the difference in responses between demo car and this 
 <img width="250" height="320" alt="Screenshot 2026-09-05 at 11 03 18" src="https://github.com/user-attachments/assets/f544856c-d464-4f69-9188-9ec77e288012" />

 - you need the create API application ( don't publish it)

<img width="750" height="450" alt="Screenshot 2026-09-05 at 11 03 58" src="https://github.com/user-attachments/assets/e1ed99bb-dd12-4538-ae67-117463184647" />

 - when you created registered your app you need to copy somewhere your API key

 - now you need to generate your access token SAVE IT

<img width="750" height="450" alt="Screenshot 2026-09-05 at 11 07 25" src="https://github.com/user-attachments/assets/8c3c4fd4-42a3-494c-931f-ff4e0d9128d0" />

 - Now you can go to [compare app](https://compareplay.kls.hackclub.app)

2. look thru the dashboard
 - you can click go to it manually or use the button in compare app

(one of the api keys: vcc_api_key)

3. See the modified example app
[modified project](https://github.com/klswar0/developer-portal-api-samples/tree/main/connected-vehicle-fetch-sample)
 - you need a npm 
 - focus on example app and not OAuth2 example

You can go to the MEDIUM path 

# MEDIUM

1. look thru the dashboard file
 - self explanatory ( example api key: vcc_api_key)
2. read thru the wiki
3. create a terminal app that uses Volvo API using docs and test it using my app
 - Here you have an example from me (it's not the prettiest but works. I think)
I wrote it fast and I think without going with any shortcuts or anything it should be easy to understand

```python
import requests
base_url = "http://127.0.0.1:8000/connected-vehicle/v2/" #"https://playground.kls.hackclub.app/"
API_KEY = "all_values"
TOKEN = ""
headers = {
    "Authorization": f"Bearer {TOKEN}",
    "vcc-api-key": API_KEY
    }
content_type = {"Content-Type":"application/json"}
VIN=[]


def main():
    response = requests.get(base_url + "vehicles", headers=headers)
    if response.status_code == 200:
        data = response.json()
        for vehicle in data['data']:
            VIN.append(vehicle['vin'])
        print("VINs retrieved successfully:")
        print(VIN)
    else:
        print(f"Failed to retrieve vehicles. Status code: {response.status_code}")
        raise Exception("Error retrieving vehicles")
    response = requests.get(base_url + f"vehicles/{VIN[0]}/engine-status", headers=headers)
    if response.status_code == 200:
        engine_status = response.json()['data']['engineStatus']['value']
        print(f"Engine status for VIN {VIN[0]}: {engine_status}")
    else:
        print(f"Failed to retrieve engine status. Status code: {response.status_code}")
        raise Exception("Error retrieving engine status")
    if engine_status == "STOPPED":
        print(f"Do you want to start the engine for VIN {VIN[0]}? (yes/no)")
        user_input = input()
        if user_input == "yes":
            response = requests.post(base_url + f"vehicles/{VIN[0]}/commands/engine-start", headers=headers|content_type,json={'runtimeMinutes': 1})
            if response.status_code == 200:
                print(f"Engine started for VIN {VIN[0]}")
            else:
                print(f"Failed to start engine. Status code: {response.status_code}")
                raise Exception("Error starting engine")
    elif engine_status == "RUNNING":
        print(f"Do you want to stop the engine for VIN {VIN[0]}? (yes/no)")
        user_input = input()
        if user_input == "yes":
            response = requests.post(base_url + f"vehicles/{VIN[0]}/commands/engine-stop", headers=headers|content_type)
            if response.status_code == 200:
                print(f"Engine stopped for VIN {VIN[0]}")
            else:
                print(f"Failed to stop engine. Status code: {response.status_code}")
                raise Exception("Error stopping engine")
    response = requests.get(base_url + f"vehicles/{VIN[0]}/engine-status", headers=headers)
    if response.status_code == 200:
        engine_status = response.json()['data']['engineStatus']['value']
        print(f"Engine status for VIN {VIN[0]}: {engine_status}")
    else:
        print(f"Failed to retrieve engine status. Status code: {response.status_code}")
        raise Exception("Error retrieving engine status")
    
main()
```



# HARD
Like I said go and use it!

***


MAY the stardance FORCE be with YOU

> [!NOTE]
> An additional server if main is down
> [URL](http://frog01.mikr.us:21185)
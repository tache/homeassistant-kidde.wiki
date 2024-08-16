The following lines of code are for command-line calls to the KIDDE servers, used to get the raw JSON. They filter out PII, but make sure to remove it before posting if you cut that out. 

Substitute the `kidde-online-username` and `kidde-online-password` for your online/app credentials 


```bash
#!/bin/sh

kidde_username="kidde-online-username"
kidde_password="kidde-online-password"
local_timezone="America/New_York"

echo " KIDDE Username: ${kidde_username}"
echo " KIDDE Password: ${kidde_password}"
echo "Local Time Zone: ${local_timezone}"

COOKIE_SESSION=$(openssl rand -hex 20)
echo " COOKIE_SESSION: ${COOKIE_SESSION}"

# ----------------------------------------

# Step 1 - Get the AUTHENTICATION TOKEN

ACCESS_TOKEN=$(curl -s -S --location 'https://api.homesafe.kidde.com/api/v4/auth/login' \
--header 'homeboy-app-platform: android' \
--header 'homeboy-app-version: 4.0.12' \
--header 'homeboy-app-platform-version: 12' \
--header 'homeboy-app-brand: google' \
--header 'homeboy-app-device: sdk_gphone64_x86_64' \
--header 'homeboy-app: com.kidde.android.monitor1' \
--header 'user-agent: com.kidde.android.monitor1/4.0.12' \
--header 'content-type: application/json; charset=UTF-8' \
--header "Cookie: session=$COOKIE_SESSION" \
--data-raw "{
    \"email\": \"${kidde_username}\",
    \"password\": \"${kidde_password}\",
    \"timezone\": \"${local_timezone}\"
}"  | jq  '.access_token' | tr -d '"') 

echo "   ACCESS_TOKEN: ${ACCESS_TOKEN}"

# ----------------------------------------

# Step 2 - Get the LOCATION INFORMATION

DEVICE_LOCATION=$(curl -s -S --location --request GET 'https://api.homesafe.kidde.com/api/v4/location' \
--header 'homeboy-app-platform: android' \
--header 'homeboy-app-version: 4.0.12' \
--header 'homeboy-app-platform-version: 12' \
--header 'homeboy-app-brand: google' \
--header 'homeboy-app-device: sdk_gphone64_x86_64' \
--header 'homeboy-app: com.kidde.android.monitor1' \
--header 'user-agent: com.kidde.android.monitor1/4.0.12' \
--header "homeboy-auth: $ACCESS_TOKEN" \
--header 'content-type: application/json; charset=UTF-8' \
--header "Cookie: session=$COOKIE_SESSION" \
--data-raw "{
    \"email\": \"${kidde_username}\",
    \"password\": \"${kidde_password}\",
    \"timezone\": \"${local_timezone}\"
}"  | jq  '.[].id' )

echo "DEVICE_LOCATION: ${DEVICE_LOCATION}"

# ----------------------------------------

# Step 3 - Get the DEVICE(S) INFOMRATION

curl -s -S --location --request GET "https://api.homesafe.kidde.com/api/v4/location/$DEVICE_LOCATION/device" \
--header 'homeboy-app-platform: android' \
--header 'homeboy-app-version: 4.0.12' \
--header 'homeboy-app-platform-version: 12' \
--header 'homeboy-app-brand: google' \
--header 'homeboy-app-device: sdk_gphone64_x86_64' \
--header 'homeboy-app: com.kidde.android.monitor1' \
--header 'user-agent: com.kidde.android.monitor1/4.0.12' \
--header "homeboy-auth: $ACCESS_TOKEN" \
--header 'content-type: application/json; charset=UTF-8' \
--header "Cookie: session=$COOKIE_SESSION" \
--data-raw "{
    \"email\": \"${kidde_username}\",
    \"password\": \"${kidde_password}\",
    \"timezone\": \"${local_timezone}\"
}" | python -m json.tool | grep -vE '\"id'\|'serial_number'\|'location_id'\|'announcement'\|'label'\|'instance_id'\|'ssid'  

exit

```
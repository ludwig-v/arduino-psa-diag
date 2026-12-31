##  NEA2020 - OTA (Over-The-Air) Update

### Step 1 - Unlock VSM (New BSI)

>\>752:652

| Command | Detail |
|--|--|
| 2703 | Unlocking service for coding |
| 2704 XXXXXXXX | Unlocking response for coding - XXXXXXXX = KEY - Must be given within 5 seconds after seed generation |

>:C6E2:03:03

### Step 2 - Start OTA update on VSM
| Command | Detail |
|--|--|
| 3101061001 | Start OTA update |

*Expected answer: 710106100200*

| Command | Detail |
|--|--|
| 22 DB57 | OTA Current mode |

---

### IVI / BSRF Zones Description

| Zone | Detail | Example | Decoded |
|--|--|--|--|
| F181 | Application Software Identification (ASCII Encoded) | 010A393639353637353038300001 | 9695675080 |
| F182 | Application Data Identification (ASCII Encoded) | 010A393639353136393938300001 | 9695169980 |
| F191 | ECU Hardware Number (ASCII Encoded) | 010A39383434333538303830 | 9844358080 |

---

### Step 3 - Unlock BSRF (New BTA)

>\>77C:67C

| Command | Detail |
|--|--|
| 2703 | Unlocking service for coding |
| 2704 XXXXXXXX | Unlocking response for coding - XXXXXXXX = KEY - Must be given within 5 seconds after seed generation |

>:B7A9:03:03

### Step 4 - Send WIFI settings to BSRF

| Command | Detail |
|--|--|
| 2E F020 45423D6124567A2F4B7644562B7155207B6A45546D44494147424F585F7373696403 | Write WIFI settings |

Decoded (expected) default WIFI settings:

| SSID | Password ( Take care of the space before { ) | Type |
|--|--|--|
| DIAGBOX_ssid | EB=a$Vz/KvDV+qU {jETm | WPA2-PSK |

Wifi password is limited by design to 21 characters and Wifi SSID to 12 characters

*Expected answer: 6EF020, returning 7F2278 during connection process*

### Step 5 - OTA Update Started, monitoring the progress

| Command | Detail |
|--|--|
| 22 F021 | WIFI AP connection state |
| 22 F022 | WIFI Internet connection state |
| 22 F023 | Download status |
| 22 F024 | Installation status |

#### Observed values

*Observed on one car only: Peugeot 308 P5 (2022), BSRF software 1.19.1.22.50.25. Other versions may answer differently.*

| Zone | Answer | Observed when |
|--|--|--|
| F021 / F022 | 7F2222 | Before F020 is written |
| F021 | 62F02101 | Right after F020 is written, connecting |
| F021 | 62F02102 | 17 to 29 seconds later with Internet access, 44 to 57 seconds later **without** |
| F022 | 62F02200 | No Internet access (yet) |
| F022 | 62F02201 | Internet access works, 21 to 33 seconds after F020 is written |
| F023 | 62F02304000000000000000000 | No download |
| F024 | 62F02403000000 | No installation |

F021 also returned *00* or *04* before *02* on an access point that never gave the car Internet access. Use **F022** to know if the connection works.

#### Notes

- A [copy of the Peugeot 308 service manual](https://www.peu308.com/audio_amp_navigation_amp_telematics_amp_telephone_amp_multimedia_updating_procedure_software_update_via_ota_over_the_air_without_the_diagnostic_tool-883.html) gives the same limits: SSID 1 to 12 characters, password 8 to 21 characters. Only full length values (12 and 21) were tested here, how shorter ones must be padded in F020 is unknown
- Zone F020 can't be read back (*7F2231*)
- Keep the BSRF diagnostic session open with Keep-Alive (*3E00*): WIFI disconnects about 8 seconds after it stops (measured without Internet access)
- WIFI connects without Steps 1 and 2, they are not needed to test the connection
- After Step 2, VSM zone DB57 changed from *00* to *01*. It was still *01* 13 minutes later and back to *00* the next morning
- A successful answer to Step 2 doesn't mean that an update is available: no update was offered and F023 / F024 never changed

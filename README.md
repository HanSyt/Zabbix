# Zabbix Templates
Used by my Zabbix 7.0 implementation

## Fritzbox 7490
Probably can be used bij other Fritzboxes as well, checks external IP and traffic

<img width="1462" height="857" alt="image" src="https://github.com/user-attachments/assets/4bcb903c-1595-4c0a-b9fb-d8d84629d4bd" />


## Omada ER605
Used by SNMP, works also with EAP (Wifi access points). Probably with switches too, but I do not have switches from TP-Link - Omada. No other templates are necessary and Linux by SNMP can be removed.

<img width="1723" height="699" alt="image" src="https://github.com/user-attachments/assets/71039b6d-21c4-4b68-8cbe-c56843efee1a" />


## Canary
A host for use with dump UPS. It checks up to 5 other host preferably connected to the grid (no POE in the Omada system)
When all the hosts are gone it assumes that the grid has gone and after 20 minutes send an trigger to a action in:
ALERTS/Actions/Trigger Actions;

<img width="1713" height="296" alt="image" src="https://github.com/user-attachments/assets/5a943749-da9b-4ebc-ae28-8e92a2ba3b35" />

Be aware that if you run Zabbix in a docker container, that docker host should be shutdown last!

## Fronius DataLogger IG-TL4.0
Reads data from the dataloggers api and returns current, daily, yearly and all time Solar Energy harvested by the Fronius Inverter.
Be aware, the template assumes your Inverter is unit [1]. Eventually change the macro to match your Inerter index.

<img width="1047" height="308" alt="image" src="https://github.com/user-attachments/assets/81585fb5-17e0-4995-b3af-7face6135c3e" />
<img width="1320" height="902" alt="image" src="https://github.com/user-attachments/assets/9cca03cb-915e-4fef-8291-bd826087cf48" />

Added Efficiency Calculation
<img width="264" height="214" alt="image" src="https://github.com/user-attachments/assets/72427c97-47fe-408e-8e1c-aa430d40339b" />



## HomeWizard
These templates have their own repo at:
https://github.com/HanSyt/HomeWizard 
<img width="1051" height="732" alt="image" src="https://github.com/user-attachments/assets/36e04e4a-81cd-4e4a-a18e-3a06576a3762" />

## HP MFP M234sdw
This printer wasn't supported in Zabbix and generic SNMP was not very helpfull. It is SNMP

<img width="1250" height="869" alt="image" src="https://github.com/user-attachments/assets/efbb4295-c648-492d-bcc8-4222751fed01" />

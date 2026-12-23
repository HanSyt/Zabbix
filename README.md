## Zabbix Templates
Used by my Zabbix 7.0 implementation

# Fritzbox 7490
Probably can be used bij other Fritzboxes as well, checks external IP and traffic

# Omada ER605
Used by SNMP, some modifications to the Linux by SNMP template

# Canary
A host for use with dump UPS. It checks up to 5 other host preferably connected to the grid (no POE in the Omada system)
When all the hosts are gone it assumes that the grid has gone and after 20 minutes send an trigger to a action in:
ALERTS/Actions/Trigger Actions;

<img width="1713" height="296" alt="image" src="https://github.com/user-attachments/assets/5a943749-da9b-4ebc-ae28-8e92a2ba3b35" />

Be aware that if you run Zabbix in a docker container, that docker host should be shutdown last!

# Fronius DataLogger IG-TL4.0
Reads data from the dataloggers api and returns current, daily, yearly and all time Solar Energy harvested by the Fronius Inverter

# HomeWizard
These template have their own repo at:
https://github.com/HanSyt/HomeWizard 

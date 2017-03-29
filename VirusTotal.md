# McAfee DXL - VirusTotal

![Alt text](https://cloud.githubusercontent.com/assets/24607076/24403798/665814c0-13b6-11e7-8e41-57137cd27ffd.png "Structure")

## Intro
[VirusTotal](https://www.virustotal.com) aggregates many antivirus products and online scan engines to check for possibles files and URLs threats.
VirusTotal's Public API lets you upload and scan files, submit and scan URLs, access finished scan reports and make automatic comments on URLs and samples without the need of using the HTML website interface.
 
## Setup
To get an API key to use with the VirusTotal Add-on, you’ll need to set up a free account on [VirusTotal](https://www.virustotal.com) and define the **VIRUS_TOTAL_API_KEY** variable inside the Add-on script.

```
VIRUS_TOTAL_API_KEY = ''
```
OpenDXL Framework [link](https://github.com/opendxl-community/OpenDXL-Framework)
  
## Instructions
 
1.  Set the variables SERVICE_INPUT, TOPIC_INPUT and WRAPPER inside the script rxservice.py

```clj
SERVICE_INPUT = "/url"
TOPIC_INPUT = SERVICE_INPUT + "/reputation"
FILTER = "clean"
WRAPPER = "virustotal"
```

2.  run **rxservice**
 
>python rxservice.py


3.  run **txquery -t TOPIC -p PAYLOAD**

>python txquery.py -t /url/reputation -p github.com
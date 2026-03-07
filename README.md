# Splunk Threat Hunting Dashboard – BOTSv3 Dataset

## Project Overview

This project demonstrates threat hunting and security analysis using Splunk SIEM and the BOTSv3 dataset. Network traffic logs were analyzed to identify IP addresses with unusually high activity frequency, which may indicate suspicious or malicious behavior.

Custom SPL queries were developed and integrated into an interactive Splunk dashboard with input tokens, allowing dynamic filtering by IP address, MAC address, geographic location, and activity frequency.

Screenshots include annotations explaining investigation workflow and threat identification.

---

## Objectives

• Analyze network traffic logs using Splunk SIEM  
• Identify high-frequency IP addresses as potential indicators of compromise  
• Enrich log data with geographic information  
• Develop SPL queries for threat hunting  
• Create an interactive investigation dashboard  
• Demonstrate SOC analyst investigation methodology  

---

## Environment

• SIEM Platform: Splunk Enterprise  
• Dataset: BOTSv3 (Boss of the SOC v3)  
• Log Type: Network traffic logs (stream:ip)  
• Operating System: Ubuntu Server  
• Virtualization: VMware  

---

## Base SPL Query

This query identifies the most active source IP addresses and enriches them with geographic data.

```spl
index=botsv3 earliest=0 sourcetype="stream:ip" (src_mac=* AND dest_mac=)
| stats latest(_time) as _time count by src_ip src_mac
| sort - count
| iplocation src_ip
| search Country=
| head 10
| table _time src_ip src_mac count Country
```
### Query Function

• Counts frequency of activity per IP address  
• Identifies most active systems  
• Enriches results with geographic data  
• Prioritizes investigation targets  

High-frequency IP addresses may indicate:

• Network scanning  
• Brute-force activity  
• Compromised systems  
• Command-and-control communication  

---

## Dashboard Tokenized Query

The dashboard uses input tokens to dynamically filter investigation results.

```spl
index=botsv3 earliest=0 sourcetype="stream:ip" (src_mac=$mac_token$ AND dest_mac=*) src_ip=$ip_token$
| stats latest(_time) as _time count by src_ip src_mac
| sort - count
| iplocation src_ip
| search Country="$country_token$" AND count > $count_token$
| table _time src_ip src_mac count Country
```
### Token Functionality

• `$ip_token$` → Filter by IP address  
• `$mac_token$` → Filter by MAC address  
• `$country_token$` → Filter by country  
• `$count_token$` → Filter by activity threshold  

This allows analysts to perform targeted threat investigations without modifying queries manually.

---

## Dashboard Features

• Interactive investigation filters  
• IP activity frequency analysis  
• Geographic enrichment  
• Device identification using MAC address  
• Prioritized threat visibility  

---

## Investigation Workflow

1. Ingest network traffic logs into Splunk  
2. Aggregate events by IP and MAC address  
3. Identify high-frequency IP addresses  
4. Enrich results using geographic data  
5. Filter results using dashboard inputs  
6. Investigate potentially suspicious systems  

---

## Investigation Result

The analysis identified a device generating significantly higher activity than others in the dataset. By filtering for devices with activity counts greater than 100 and limiting the results to the top 10 using the `head 10` command, a device with the IP address **104.128.69.207** and MAC address **06:E3:CC:18:AA:33** was identified with a total activity count of **210**.

The activity was observed at approximately **2:48 PM on August 20, 2018** within the dataset. Using the `iplocation` command in Splunk, the IP address was enriched with geographic information and was found to originate from the **United States**. The unusually high number of events associated with this device made it stand out as potentially suspicious and a candidate for further investigation.

While the BOTSv3 dataset is simulated, this analysis demonstrates how security analysts can use Splunk dashboards and SPL queries to quickly identify abnormal network activity and prioritize devices that may require deeper investigation.

---

## Skills Demonstrated

• SIEM log analysis  
• Threat hunting methodology  
• SPL query development  
• Dashboard creation in Splunk  
• Geographic enrichment using iplocation  
• Dynamic filtering using dashboard tokens  
• Security investigation workflow  
• IOC identification  

---

## Project Files

`queries.txt` – SPL queries used for threat hunting

`macros.txt` – Dashboard filtering macro documentation

`dashboard.xml` – Exported Splunk dashboard configuration

`screenshots/` – Annotated dashboard and query screenshots  

---

## Screenshots

`dashboard-annoted.png` - Annotated screenshot showing dashboard filters, activity table, and investigation workflow

`spl-query.png` - Shows the SPL query used to analyze network traffic and identify suspicious IP activity

`investigation-results.png` - Displays IP addresses sorted by event frequency to highlight potentially suspicious systems

---

## Security Note

This project uses the BOTSv3 simulated dataset. No real production systems were analyzed.

---

## Author

Syed Naser

Cybersecurity Portfolio Project  
Splunk SIEM Threat Hunting Lab

---

## References

This project was created as a hands-on learning exercise using the BOTSv3 dataset and educational cybersecurity resources.

• BOTSv3 Dataset – Boss of the SOC v3  
• Splunk Documentation  
• Splunk Dashboard Tutorial – Tech With Juno

YouTube Tutorial:
https://www.youtube.com/watch?v=5U8FSgc47Js

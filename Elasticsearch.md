**Starting Elasticsearch**  

When starting Elasticsearch for the first time, security features are enabled and configured by default.  

`[Info]  Starting Elasticsearch ...`  

The password for the `elastic` user and the enrollment token for Kibana are output to your terminal.  
Check out the two minimized PowerShell windows.

Copy the **password** for the `elastic` user and the **enrollment token**.  

![First-Start-Elasticsearch](https://github.com/evild3ad/MemProcFS-Analyzer/blob/36c582c1811b5915b24f060c394efdf65ca0712b/Screenshots/Wiki/Elasticsearch/Starting-Elasticsearch.png)  
**Fig 1:** Starting Elasticsearch for the first time

`[Info]  Starting Kibana ...`  

Click the generated link to open Kibana in your browser and enter the enrollment token, which is valid for 30 minutes.

![First-Start-Kibana](https://github.com/evild3ad/MemProcFS-Analyzer/blob/ea904f71e3d5b511a628e05d8beeb1440ef5b732/Screenshots/Wiki/Elasticsearch/Starting-Kibana.png)  
**Fig 2:** Starting Kibana for the first time  

![Configure-Elastic](https://github.com/evild3ad/MemProcFS-Analyzer/blob/7d7f6e0b8c69b18b8abc99e4fb394ac5b4866069/Screenshots/Wiki/Elasticsearch/Configure-Elastic.png)  
**Fig 3:** Configure Elastic to get started &#8594; Paste enrollment token from terminal and click on 'Configure Elastic'

`[Info]  Importing JSON data to Elasticsearch [approx. 1-5 min] ...`  

![ELK-Import](https://github.com/evild3ad/MemProcFS-Analyzer/blob/4f375d45c0f93047f5e94636e8f5f6ebb2d31c7d/Screenshots/Wiki/Elasticsearch/ELK-Import.png)  
**Fig 4:** Please enter your Elastic credentials to start importing JSON data

![mp_timeline](https://github.com/evild3ad/MemProcFS-Analyzer/blob/b0f27e37859807af5e0f4f45585ce1ad7a4509e3/Screenshots/Wiki/Elasticsearch/mp_timeline.png)  
**Fig 5:** Discover MemProcFS Timeline

![Dashboards](https://github.com/evild3ad/MemProcFS-Analyzer/blob/93b63762e9dfa6ec0d65a153676087f209c7dc38/Screenshots/Wiki/Elasticsearch/Dashboards.png)  
**Fig 6:** MemProcFS Dashboards

Happy ELK Hunting!
<br/>
<br/>
**Last updated: 2022-08-06**  
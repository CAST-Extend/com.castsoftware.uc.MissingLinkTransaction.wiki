Welcome to the com.castsoftware.uc.MissingLinkTransaction wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use Bat File](#Bat)  
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Bug Fix List](#Bug)
- [Release Notes](#RN)
- [Version](#VR)

## **Introduction**

This extension has 2 queries which gathers important data related to transaction flows and this saves lot of time for AIAs who are investigating Transaction correctness.
* Query 1 :  List Transactions reaching Data functions
* Query 2 :  Missing link Help query
* Query 3 :  Coverage by Artifact Type


<a name="situation"></a>
##  In what situation should you install this extension?
Query 1: During validation of transactions, you can use the data of this query to check if there is any missing link to Data Entities.

Query 2 : During validation of empty transactions, if you want to understand where the flows are ending currently you can use this output to validate the flow from that end point


<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.5

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
**Source preparation and analysis configuration instructions**

FP supported license key to be used

Recommended to thoroughly validate DLMs to avoid unwanted links

<a name="Analysis"></a>
### Analysis processing
The extension will generate an Excel report with data containing output of these 2 queries in 2 separate sheets


<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "Execute" tab of CMS in "Reports and Logs" section with  a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?
Use of the Query 1  :  Using this query we can list all the transactions along with their data functions. We can utilize the data in 2 ways during investigation :
   1. If some transaction is ending in data function and you were not expecting that , you can validate them.
   2. If some transactions are not listed in this output , you can validate them.

Use of the Query 2 : The query lists all the end points of the transactions (both data and Non data end points). We can utilize the data in 3 ways during investigation 
   1. If some transaction is ending in a specific end point and you were not expecting that , you can validate
   2. If some transactions are not listed in this output , you can validate them
   3. If some transactions are ending in a specific layer (e.x, Data access layer) and it is not going to DB, you can validate the flow on enlighten to confirm if this is a missing link or source code or unsupported frame work
<a name="Bat"></a>
## How to use Bat File
If we forgot to use the extension during analysis/snapshot time, in that situation we can use the bat tool to get the same output.
Points to check before using bat tool.
1. Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "castsoftware.uc.MissingLinkTransaction".
2. In this folder "onboarding.bat" file available. 
3. Right click and open in notepad++.
4. Provide the required details and then execute it.
<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement

<a name="VR"></a>
## Versions
Version 1.0.2 Added Bat tool file 
Version 1.0.3 Updated Report name 

<a name="Bug"></a>
# Bug Fix List
1. Version 1.0.3 Updated Report name
2. Query taking more time which executing the extension run time. We received updated query from R&D and modified ub extension also.(Version 1.0.4)

<a name="RN"></a>
##  Release Notes 
Version 1.0.4 Query Modified received from R&D
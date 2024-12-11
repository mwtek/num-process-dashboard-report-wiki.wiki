The dashboard reporting process can be used by data integration centers (DIC) to automatically generate aggregated data in a self-defined regular time sequence using the [Dashboard Data Processor](https://github.com/mwtek/dashboarddataprocessor) (DDP) installed at the site and to transfer the generated data file (JSON) via the data sharing framework (DSF) to the connected health research platform (HRP), which in turn enters the data into the central NUM dashboard. 

Translated with DeepL.com (free version) 
The infrastructure and communication messages on which the process is based can be seen in the following figure. The organizations use the [Data Sharing Framework (DSF)](https://dsf.dev) for deployment and execution of the process.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dashboardreport-v1.0.x.x-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="figures/dashboardreport-v1.0.x.x-light.svg">
  <img alt="Dashboard Report: Process Figure" src="figures/dashboardreport-v1.0.x.x-light.svg">
</picture>

In the following descriptions, it is important to distinguish between the *DSF FHIR server* and the *DIC FHIR store*. The DSF FHIR server contains all the FHIR resources of the DSF required for the process flow and the DIC FHIR store contains the FHIR resources (i.e. the actual data). 

To operate the Dashboard Report Process Plugin (DRPP) described here, the Dashboard Data Processor (DDP) must be installed on the DIC as a separate component of the DIC infrastructure. The DDP is connected to the DIC FHIR store and extracts aggregated data in accordance with the NUM Dashboard Data Set description.

The DRPP launches the "DIC Send Process" according to a definable schedule, see "DIC Autostart Process". The first step in the "DIC Send Process" is to retrieve aggregated data from the DDP (as a JSON data file) and store it as a report on the local DSF-FHIR. Within an optional user task, the specified site user is requested by email to view and approve the generated JSON file. The send process terminates if no approval is granted. Otherwise, the "HRP Dashboard Receive Process" is triggered at the HRP site, which extracts the aggregated data from the report and transfers it to the NUM Dashboard. The process of the sending site is informed whether the integration of the data into the NUM dashboard was successful. Responsible users at the location are informed by email about the success or termination of the respective sending process.

The report process in `v1.0.x.x` is composed of 3 different subprocesses:


## Report: Autostart Process

The report **autostart process** can be used by a DIC to automatically trigger the creation and sending of a data delivery produced by the Dashboard-Data-Processor (DDP) to a HRP on a recurring basis. The report **autostart process** is optional and can be switched on and off. It consists of the following tasks:

- Select an optional first execution time (e.g. at 04:00 a.m.).
- Start the send process once a week (e.g. every 7 days). The first execution of the send process takes place immediatly after starting the autostart process if no first exection time is set.


## Report: Send Process

The report **send process** is used at a DIC to create and send a DDP data delivery report to a HRP. This subprocess performs the following steps:

- Select a HRP target based on process input, environment variable or allow-list search (precedence in this order)
- Create the report by scheduling the installed DDP connected to the local RD FHIR store.
- Provide the report on the local DSF FHIR server for the HRP.
- Receive and store a receipt whether the HRP was able to successful or erroneous download the report from the local DSF FHIR server.
- If configured: Notification of the DIC via e-mail about the receipt and the corresponding link for access of the provided report. An error message is sent if errors occur.

## Report: Receive Process

The report **receive process** is used at a HRP to download and store a CDS implementation progess report from a DIC. This subprocess performs the following steps:

- Download a report from a DIC DSF FHIR server.
- Store the report on the local DSF FHIR server.
- If configured: Notification of the HRP via e-mail about retrieval and storage of the report and the corresponding link for access. An error message is sent if errors occur.
- Send a receipt whether the HRP was able to successfully or erroneous download the report from the DIC DSF FHIR server.


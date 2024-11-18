This page lists FHIR resources that can be used to prepare the HRP DSF FHIR server as well as to start/stop the report autostart process and to start the report send process at a DIC. The following needs to be known beforehand:

- The DIC identifier of the local organization

It is important to differentiate between the *DSF FHIR server* and the *CDS FHIR store*. The DSF FHIR server contains all FHIR resources of the DSF needed for process flow and the CDS FHIR store contains the FHIR resources  (i.e. the actual data) on which the report is based. These are two different FHIR servers.


## HRP: Prepare DSF FHIR Server

The HRP DSF FHIR server needs to be prepared with the search Bundle on which the report should be based.

To send the search Bundle resource to the HRP DSF FHIR server, the following cURL command could be used:

```shell
curl -X PUT \
--cert client-certificate.pem \
--key client-certificate_private-key.pem \
-H "Accept: application/fhir+xml" -H "Content-Type: application/fhir+xml" \
-d @search-bundle.xml \
https://<dsf-fhir-base-url>/fhir/Bundle?identifier=http://medizininformatik-initiative.de/fhir/CodeSystem/report|search-bundle
```

*Notice: On Windows you need to remove the `\` multi-line command seperators.*

The individual parts of the command have the following meaning:

* `search-bundle-v1.1.xml` contains the corresponding search Bundle resource that can be found [here](https://github.com/medizininformatik-initiative/mii-process-report/blob/v1.1.0.0/src/test/resources/fhir/Bundle/search-bundle-v1.1.xml). This search Bundle is based on the repository [kds-report](https://github.com/medizininformatik-initiative/kds-report).
* `client-certificate.pem` contains your client-certificate
* `client-certificate_private-key.pem` contains the private-key belonging to your client-certificate
* `<dsf-fhir-base-url>` needs to be replaced with the base url of your DSF FHIR server


## DIC: Start Send Process

### DSF FHIR Server Frontend

The start/stop report autostart process and the report send process can be started in the DSF FHIR server frontend by accessing the following urls and opening the correspondig draft Task resource (`<dsf-fhir-base-url>` needs to be replaced with the base url of your DSF FHIR server):

**Report Send Process:**

[https://`<dsf-fhir-base-url>`/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportSend/1.1/reportSendStart](https://dsf-fhir-base-url/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportSend/1.1/reportSendStart)

**Report Start Autostart Process:**

[https://`<dsf-fhir-base-url>`/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportAutostart/1.1/reportAutostartStart](https://dsf-fhir-base-url/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportAutostart/1.1/reportAutostartStart)

**Report Stop Autostart Process:**

[https://`<dsf-fhir-base-url>`/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportAutostart/1.1/reportAutostartStop](https://dsf-fhir-base-url/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportAutostart/1.1/reportAutostartStop)
This page lists FHIR resources that can be used at the DIC to start/stop the DIC Autostart Process and to start the DIC Send Process. 

## Start/Stop of DIC processes
DIC processes can be started in the DSF FHIR server frontend by accessing the following urls and opening the correspondig draft Task resource (`<dsf-fhir-base-url>` needs to be replaced with the base url of your DSF FHIR server):

**Start DIC Autostart Process:**
[https://`<dsf-fhir-base-url>`/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportAutostart/1.1/reportAutostartStart](https://dsf-fhir-base-url/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportAutostart/1.1/reportAutostartStart)

**Stop DIC Autostart Process:**
[https://`<dsf-fhir-base-url>`/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportAutostart/1.1/reportAutostartStop](https://dsf-fhir-base-url/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportAutostart/1.1/reportAutostartStop)

**Start DIC Send Process:**
[https://`<dsf-fhir-base-url>`/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportSend/1.1/reportSendStart](https://dsf-fhir-base-url/fhir/Task?status=draft&identifier=http://dsf.dev/sid/task-identifier|http://medizininformatik-initiative.de/bpe/Process/reportSend/1.1/reportSendStart)
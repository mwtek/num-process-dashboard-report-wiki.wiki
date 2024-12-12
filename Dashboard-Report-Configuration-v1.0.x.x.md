The **Dashboard Report** process has to be configured using the following mandatory environment variables. Add this environment variables to the `/opt/bpe/docker-compose.yml` file of your BPE.

## DIC Mandatory Dashboard Report

### DE_NETZWERK_UNIVERSITAETSMEDIZIN_DASHBOARD_REPORT_DDP_DIC_HRP_IDENTIFIER
- **Property:** de.netzwerk.universitätsmedizin.dashboard.report.ddp.dic.hrp.identifier
- **Required:** Yes
- **Processes:** netzwerk-universitaetsmedizinde_reportSend
- **Description:** Target-Identifier where to send report
- **Fixed value:** `ukbonn.de`

### DE_NETZWERK_UNIVERSITAETSMEDIZIN_DASHBOARD_REPORT_DDP_APPROVAL
- **Property:** de.netzwerk.universitaetsmedizin.dashboard.report.ddp.approval
- **Required:** Yes
- **Processes:** netzwerk-universitaetsmedizinde_reportSend
- **Description:** Set to `true` if you want to review your data before sending out to HRP, if you want to have everything automated you can skip approval with setting it to `false`
- **Example:** `false`

### DE_NETZWERK_UNIVERSITAETSMEDIZIN_DASHBOARD_REPORT_DDP_TIMEOUT
- **Property:** de.netzwerk.universitaetsmedizin.dashboard.report.ddp.timeout
- **Required:** Yes
- **Processes:** netzwerk-universitaetsmedizinde_reportSend
- **Description:** Timeout for DDP-Process, if generating data takes to long the send-process will end
- **Example:** `PT4H` timer duration is 4 hours, see [Timer Duration](https://docs.camunda.org/manual/7.22/reference/bpmn20/events/timer-events/#time-duration)

### DE_NETZWERK_UNIVERSITAETSMEDIZIN_DASHBOARD_REPORT_DDP_URL
- **Property:** de.netzwerk.universitaetsmedizin.dashboard.report.ddp.url
- **Required:** Yes
- **Processes:** netzwerk-universitaetsmedizinde_reportSend
- **Description:** URL to your local installed DDP-Endpoint
- **Example:** `http://mein.krankenhaus.de:9091/createJson`

### DE_NETZWERK_UNIVERSITAETSMEDIZIN_DASHBOARD_REPORT_DDP_USER
- **Property:** de.netzwerk.universitaetsmedizin.dashboard.report.ddp.user
- **Required:** Yes
- **Processes:** medizininformatik-initiativede_reportSend
- **Description:** Username for authentication at local DDP-Endpoint
- **Example:** `user`

### DE_NETZWERK_UNIVERSITAETSMEDIZIN_DASHBOARD_REPORT_DDP_PASSWORD
- **Property:** de.netzwerk.universitaetsmedizin.dashboard.report.ddp.password
- **Required:** Yes
- **Processes:** netzwerk-universitaetsmedizinde_reportSend
- **Description:** Password for authentication at local DDP-Endpoint
- **Example:** `pwd`

### DE_NETZWERK_UNIVERSITAETSMEDIZIN_DASHBOARD_REPORT_BACKEND_URL
- **Property:** de.netzwerk.universitaetsmedizin.dashboard.report.backend.url
- **Required:** Yes
- **Processes:** netzwerk-universitaetsmedizinde_reportSend
- **Description:** NUM-Dashboard-Rest-Endpoint
- **Fixed Value:** `https://numdashboard.ukbonn.de`
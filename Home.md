Issue	503 Service Unavailable (Failed to connect to endpoint: [N7Vmacore4Http20NamedPipeServiceSpecE:0x00007f03d0024a40] _serverNamespace = / action = Allow _pipeName =/var/run/vmware/vpxd-webserver-pipe)

vpxd dies on vcenter and Webclient will not work.
Cause	This issue occurs due to a large amount of events collected on vCenter Server filling the database and fail vCenter Server.
Resolution	To resolve this issue, find and resolve the issue causing the events to be created. After this is done, the events tables must be truncated.
 
To find the ESX host that is generating the events:
 
Connect to vCenter Server Appliance through the console or using an SSH session and root credentials.
Enable the shell by running this command:

shell.set --enabled true
 
To enter the shell, type shell and press Enter.
Navigate to /opt/vmware/vpostgres/current/bin by running this command:

cd /opt/vmware/vpostgres/current/bin
 
Run this command to log in to the vCenter Server Appliance database.

./psql -d VCDB -U postgres
 
Run this query to determine the source of the events:

Postgres 6.0 :- 
SELECT COUNT(EVENT_ID) AS NUMEVENTS, EVENT_TYPE, USERNAME FROM VPX_EVENT GROUP BY EVENT_TYPE, USERNAME ORDER BY NUMEVENTS DESC LIMIT 10;

Postgres 6.5:- 
SELECT COUNT(EVENT_ID) AS NUMEVENTS, EVENT_TYPE, USERNAME FROM VPXV_EVENT_ALL GROUP BY EVENT_TYPE, USERNAME ORDER BY NUMEVENTS DESC LIMIT 10;

SQL 6.0/6.5 :- 
SELECT COUNT(EVENT_ID) AS NUMEVENTS, EVENT_TYPE, USERNAME FROM VPX_EVENT GROUP BY EVENT_TYPE, USERNAME ORDER BY NUMEVENTS DESC

You see output similar to:
VCDB=# SELECT COUNT(EVENT_ID) AS NUMEVENTS, EVENT_TYPE, USERNAME FROM VPXV_EVENT_ALL GROUP BY EVENT_TYPE, USERNAME ORDER BY NUMEVENTS DESC LIMIT 10;
 numevents |                 event_type                  | username
-----------+---------------------------------------------+-----------
   1525202 | vim.event.UserLogoutSessionEvent            | dcui
   1525194 | vim.event.UserLoginSessionEvent             | dcui
   1045190 | vim.event.UserLoginSessionEvent             | admin
   1044844 | vim.event.UserLogoutSessionEvent            | admin
    876862 | vim.event.UserLoginSessionEvent             | esxiadmin
    876767 | vim.event.UserLogoutSessionEvent            | esxiadmin
    389905 | com.vmware.vc.vsan.DatastoreNoCapacityEvent |
    354204 | vim.event.DatastoreCapacityIncreasedEvent   |
    326750 | vim.event.HostSubSpecificationUpdateEvent   |
    179973 | vim.event.UserLoginSessionEvent             | root
(10 rows)
stop the VPXD Service and take a snapshot of the vCenter.
 vCenter 6.5 Appliance DB Structer is different , so to Truncate the event 1st 20 tables use below for VCSA 6.5 , if still space is not free keeping going for next tables .
VCDB=# TRUNCATE TABLE vpx_event_1 CASCADE;
VCDB=# TRUNCATE TABLE vpx_event_2 CASCADE;

     10.  vCenter 6.0 Apliance follow the below command to clear it.
VCDB=# TRUNCATE TABLE VPXV_EVENT_ALL CASCADE;
      11.Exit the vCenter Server Appliance database by running this command:
\q

      12. Verify the space is reclaimed by running the df -h command.
      13. Start the Vpxd Service again or reboot the PSC once PSC is back reboot the VCSA.

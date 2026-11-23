---
id: webengine-oracle-hadr
---

# Enabling HADR support for Oracle

WebEngine supports connectivity to Oracle databases that use High Availability Disaster Recovery (HADR). Oracle provides several HADR solutions:

- Oracle Data Guard
- Oracle Active Data Guard
- Oracle Real Application Clusters (RAC)
- Oracle RAC One Node
- Oracle GoldenGate

You can use your preferred Oracle HADR solution provided it meets the database connectivity requirements of WebEngine and directs new connections to the active database after a switchover or failover.

!!! important
    - WebEngine HADR support is validated with Oracle Data Guard in a primary and physical-standby configuration. Other Oracle HADR solutions and configurations are not independently validated with WebEngine.
    - The Java Database Connectivity (JDBC) connection descriptor controls only how WebEngine retries and fails over connections. Data Guard performs the role transition.
    - Existing sessions are not migrated. WebEngine reconnects only when the active database service is available.

## Configuring the WebEngine JDBC URL

1. Build the JDBC URL for your Oracle HADR configuration. The following example shows the two-address connection descriptor that was tested with WebEngine and Oracle Data Guard:

    ```ini
    jdbc:oracle:thin:@
      (DESCRIPTION=(CONNECT_TIMEOUT=15)(RETRY_COUNT=20)(RETRY_DELAY=5)
        (ADDRESS_LIST=(LOAD_BALANCE=off)(FAILOVER=on)
          (ADDRESS=(PROTOCOL=TCP)(HOST=<PRIMARY_HOST>)(PORT=1521))
          (ADDRESS=(PROTOCOL=TCP)(HOST=<STANDBY_HOST>)(PORT=1521))
        )(CONNECT_DATA=(SERVICE_NAME=<PDB_SERVICE_NAME>))
      )
    ```

    Set the following parameters in the descriptor:

    - `CONNECT_TIMEOUT=15`: Sets the connection timeout, in seconds, for each address connection attempt.
    - `RETRY_COUNT=20`: Sets the number of connection retries.
    - `RETRY_DELAY=5`: Sets the delay between retries, in seconds.
    - `LOAD_BALANCE=off`: Evaluates addresses in the order listed rather than selecting one randomly.
    - `FAILOVER=on`: Enables connect-time failover across the addresses in `ADDRESS_LIST` when a connection attempt to an address fails. The target database must be active and provide the requested service.
    - `HOST=<PRIMARY_HOST>`: Specifies the host name of the primary database.
    - `HOST=<STANDBY_HOST>`: Specifies the host name of the standby database.
    - `PORT=1521`: Specifies the listener port of each database host. The example uses the default Oracle listener port on both hosts. If your listeners use a different port, replace `1521` in both `ADDRESS` entries.
    - `SERVICE_NAME=<PDB_SERVICE_NAME>`: Specifies the service name of the application pluggable database (PDB), for example, `ORCL1PDB`. Do not use the system identifier (SID) of the root container database (CDB).

    !!! note
        `RETRY_COUNT` and `RETRY_DELAY` control connection retry behavior only. They do not initiate a database switchover or failover.

2. Add the JDBC URL to your WebEngine deployment configuration, such as `values.yaml` or a `ConfigMap`. For example:

    ```yaml
    configuration:
      webEngine:
        . . .
        dbDomainProperties:
          ....
          community.DbType: oracle
          community.DbUrl: jdbc:oracle:thin:@(DESCRIPTION=(CONNECT_TIMEOUT=15)(RETRY_COUNT=20)(RETRY_DELAY=5)(ADDRESS_LIST=(LOAD_BALANCE=off)(FAILOVER=on)(ADDRESS=(PROTOCOL=TCP)(HOST=<PRIMARY_HOST>)(PORT=1521))(ADDRESS=(PROTOCOL=TCP)(HOST=<STANDBY_HOST>)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=<PDB_SERVICE_NAME>)))
          ....
    ```

    !!!note
        - Configure `DbType` and `DbUrl` for each of the six domains: `release`, `community`, `customization`, `jcr`, `feedback`, and `likeminds`.
        - Enter the JDBC URL on a single line, with no spaces or line breaks.

3. Apply the configuration:

    ```bash
    helm upgrade <release-name> hcl-dx/dx-deployment -f values.yaml
    ```

???+ info "Related information"
    - [Oracle AI Database High Availability](https://www.oracle.com/database/high-availability/){target="_blank"}
    - [Oracle AI Database Data Guard Concepts and Administration, 26ai](https://docs.oracle.com/en/database/oracle/oracle-database/26/sbydb/){target="_blank"}
    - [Real Application Clusters Administration and Deployment Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/racad/){target="_blank"}
    - [Troubleshooting Oracle Data Guard](https://docs.oracle.com/en/database/oracle/oracle-database/26/dgbkr/troubleshooting-oracle-data-guard.html){target="_blank"}
    - [Database Net Services Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/netag/){target="_blank"}
    - [Oracle Maximum Availability Architecture](https://www.oracle.com/database/maximum-availability-architecture/){target="_blank"}

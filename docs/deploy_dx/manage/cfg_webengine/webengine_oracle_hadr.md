---
id: webengine-oracle-hadr
---

# Oracle Data Guard HADR Support for WebEngine

## Oracle High Availability and Disaster Recovery (HADR)

WebEngine supports connectivity to Oracle databases configured for high availability and disaster recovery (HADR). Oracle provides several HADR solutions, including Oracle Data Guard, Oracle Active Data Guard, Oracle Real Application Clusters (RAC), Oracle RAC One Node, and Oracle GoldenGate. Customers can use their preferred Oracle HADR solution if it meets WebEngine's database connectivity requirements and directs new connections to the active database after a switchover or failover.

WebEngine HADR validation has been performed with Oracle Data Guard in a primary/physical-standby configuration. Other Oracle HADR solutions and configurations have not been independently validated with WebEngine.

The tested Data Guard configuration used a two-address JDBC connection descriptor. The descriptor provides connection retry/failover behavior; it does not perform a Data Guard role transition or migrate existing sessions. Role changes are performed by Data Guard, and the active database service must be available for WebEngine to reconnect.

## WebEngine JDBC URL Setup

The tested JDBC URL uses the Oracle Net connection descriptor below. Replace the host and service placeholders with the values for your deployment. The test used service name `ORCL1PDB` and port `1521` on both hosts.

```ini
jdbc:oracle:thin:@
  (DESCRIPTION=(CONNECT_TIMEOUT=15)(RETRY_COUNT=20)(RETRY_DELAY=5)
    (ADDRESS_LIST=(LOAD_BALANCE=off)(FAILOVER=on)
      (ADDRESS=(PROTOCOL=TCP)(HOST=<PRIMARY_HOST>)(PORT=1521))
      (ADDRESS=(PROTOCOL=TCP)(HOST=<STANDBY_HOST>)(PORT=1521))
    )(CONNECT_DATA=(SERVICE_NAME=<PDB_SERVICE_NAME>))
  )
```

### Updating WebEngine Helm / Properties File

Add the generated JDBC URL to your WebEngine deployment configuration, such as `values.yaml` or a `ConfigMap`.

### TNS Descriptor Settings

- `LOAD_BALANCE=off`: Evaluates addresses in the order listed rather than selecting one randomly.
- `FAILOVER=on`: Enables connect-time failover across addresses in `ADDRESS_LIST` when a connection attempt to an address fails. The target database must be active and provide the requested service.
- `CONNECT_TIMEOUT=15`: Sets the connection timeout used for an address connection attempt.
- `RETRY_COUNT=20` / `RETRY_DELAY=5`: The tested descriptor sets the retry count to 20 and the delay between retries to 5 seconds. These settings control connection retry behavior; they do not initiate a database switchover or failover.
- `SERVICE_NAME=<PDB_SERVICE_NAME>`: Specifies the application Pluggable Database service (for example, `ORCL1PDB`). Do not use the root CDB SID.

## External Documentation

- [Oracle AI Database High Availability](https://www.oracle.com/database/high-availability/)
- [Oracle Data Guard Concepts and Administration (26ai)](https://docs.oracle.com/en/database/oracle/oracle-database/26/sbydb/)
- [Oracle RAC Administration and Deployment Guide (26ai)](https://docs.oracle.com/en/database/oracle/oracle-database/26/racad/)
- [Oracle Data Guard Broker troubleshooting (26ai)](https://docs.oracle.com/en/database/oracle/oracle-database/26/dgbkr/troubleshooting-oracle-data-guard.html)
- [Oracle Net Services Administrator's Guide (26ai)](https://docs.oracle.com/en/database/oracle/oracle-database/26/netag/)
- [Oracle Maximum Availability Architecture](https://www.oracle.com/database/maximum-availability-architecture/)

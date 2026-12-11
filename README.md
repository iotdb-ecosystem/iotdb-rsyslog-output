# rsyslog output module

This module sends SQL statements from rsyslog to a server over REST. Each action selects either the Tree or Table data model and uses the corresponding REST endpoint.

## Configuration

The required `server`, `db`, `columns`, `uid`, `pwd`, and `template` parameters are shared. The `timeout` parameter is optional; its default is 5000 milliseconds, and accepted values range from 100 to 600000 milliseconds. The default model is `table`.

For the Table model, configure a table name and column definitions:

```rainerscript
module(load="omiotdb")

template(name="tableWrite" type="string" option.sql="on"
    string="\"device-01\":23.4*:*:INSERT INTO telemetry(time, device_id, value) VALUES (1735689600000, '*1*', *2*)")

action(type="omiotdb"
    server="https://example.invalid"
    db="sensors"
    table="telemetry"
    columns="device_id STRING TAG,value DOUBLE FIELD"
    uid="configured-user"
    pwd="secret-from-manager"
    template="tableWrite")
```

For the Tree model, set `model="tree"`, use a database path and a device path below it, and define measurements as comma-separated `name:type` pairs:

```rainerscript
template(name="treeWrite" type="string" option.sql="on"
    string="*:*:INSERT INTO root.sensors.device_01(timestamp, temperature) VALUES (NOW(), 23.4)")

action(type="omiotdb"
    server="https://example.invalid"
    db="root.sensors"
    model="tree"
    device="root.sensors.device_01"
    columns="temperature:DOUBLE"
    uid="configured-user"
    pwd="secret-from-manager"
    template="treeWrite")
```

The Tree model accepts `BOOLEAN`, `INT32`, `INT64`, `FLOAT`, `DOUBLE`, and `TEXT` measurement types. The module creates the configured database and schema once per worker. Table actions create the database and table; Tree actions create the database and each configured measurement.

The template must render `*:*:` followed by one SQL statement. Double-quoted fields before the delimiter can be referenced as `*1*`, `*2*`, and so on. String values should be placed inside SQL quotes; apostrophes in substituted values are escaped. The `*time_local_to_ts_N*` placeholder converts a quoted Apache access-log timestamp in `dd/Mon/yyyy:HH:mm:ss +zzzz` format.

Table actions send requests to `/rest/table/v1/nonQuery`; Tree actions use `/rest/v2/nonQuery`. Replace the credential placeholders through the deployment's secret mechanism and configure TLS for production. The module sends one HTTP request per message and does not batch writes.

## Build and test

The source targets the rsyslog 8.x output-module API. Install the rsyslog development headers and libcurl development files, add `omiotdb` to the rsyslog source tree, register the directory in the build configuration, regenerate the build system, and configure the new module. Run the helper tests with:

```sh
make -C plugins/omiotdb check
```

The helper tests use a mocked HTTP transport and do not require a running server. `tests/smoke_rsyslog.py` is an optional live Table-model smoke test and requires a disposable server plus `IOTDB_URL`, `IOTDB_USER`, `IOTDB_PASSWORD`, `RSYSLOGD`, and `RSYSLOG_MODULE_DIR` environment variables.

## Provenance

This project is the Apache IoTDB counterpart of [`mxmkeep/rsyslog-omtaos`](https://github.com/mxmkeep/rsyslog-omtaos), a TDengine sink integration. Upstream is licensed under Apache-2.0; any upstream code adapted for IoTDB remains under that license. Attribution is recorded in [NOTICE](NOTICE).

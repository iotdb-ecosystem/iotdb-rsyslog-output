# rsyslog 输出模块

该模块通过 REST 将 rsyslog 消息转换成 SQL 语句发送到服务端。每个 action 可选择树模型或表模型，并使用对应的 REST 接口。

## 配置

`server`、`db`、`columns`、`uid`、`pwd` 和 `template` 为两种模型共用的必填参数。`timeout` 可选，默认 5000 毫秒，范围为 100 至 600000 毫秒。未配置 `model` 时使用 `table`。

表模型需要配置表名和列定义：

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

树模型需设置 `model="tree"`，`db` 使用数据库路径，`device` 使用该路径下的设备路径；`columns` 使用逗号分隔的 `名称:类型` 测量项：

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

树模型测量类型支持 `BOOLEAN`、`INT32`、`INT64`、`FLOAT`、`DOUBLE` 和 `TEXT`。模块会在每个 worker 首次处理事务时创建所配置的数据库和 schema。表模型 action 创建数据库与表；树模型 action 创建数据库和各个测量项。

模板渲染结果必须包含 `*:*:`，其后为一条 SQL 语句。分隔符前的双引号字段可通过 `*1*`、`*2*` 等占位符引用。字符串值需放在 SQL 引号内，替换值中的单引号会转义。`*time_local_to_ts_N*` 可将格式为 `dd/Mon/yyyy:HH:mm:ss +zzzz` 的带引号访问日志时间转换为时间戳。

表模型 action 调用 `/rest/table/v1/nonQuery`，树模型 action 调用 `/rest/v2/nonQuery`。请通过部署环境的密钥管理机制替换凭据占位符，并在生产环境启用 TLS。模块每条消息发送一个 HTTP 请求，不执行批量写入。

## 构建与测试

源码面向 rsyslog 8.x 输出模块 API。安装 rsyslog 开发头文件和 libcurl 开发文件，将 `omiotdb` 加入 rsyslog 源码树并注册到构建配置，重新生成构建系统后启用该模块。使用以下命令运行 helper 测试：

```sh
make -C plugins/omiotdb check
```

helper 测试使用模拟 HTTP transport，无需运行中的服务端。`tests/smoke_rsyslog.py` 是可选的表模型在线冒烟测试，需要使用独立测试服务，并设置 `IOTDB_URL`、`IOTDB_USER`、`IOTDB_PASSWORD`、`RSYSLOGD` 和 `RSYSLOG_MODULE_DIR` 环境变量。

## 上游来源

本项目是 [`mxmkeep/rsyslog-omtaos`](https://github.com/mxmkeep/rsyslog-omtaos) 的 Apache IoTDB 对应实现，该上游是面向 TDengine 的可观测集成。上游采用 Apache-2.0 协议，本项目改编自上游的部分沿用该协议，署名见 [NOTICE](NOTICE)。

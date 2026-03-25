# Bosun 监控告警系统入门讲义

> **适用对象**：运维工程师、SRE、DevOps 初学者
>
> **前置知识**：了解基本的 Linux 操作、时间序列数据库概念、Docker 基础
>
> **官方文档**：https://bosun.org

---

## 目录

- [第一章 Bosun 概述](#第一章-bosun-概述)
- [第二章 核心架构与组件](#第二章-核心架构与组件)
- [第三章 环境搭建 — Docker 快速启动](#第三章-环境搭建--docker-快速启动)
- [第四章 系统配置 (bosun.toml)](#第四章-系统配置-bosuntoml)
- [第五章 定义文件 — 告警、模板与通知](#第五章-定义文件--告警模板与通知)
- [第六章 表达式语言基础](#第六章-表达式语言基础)
- [第七章 创建你的第一个告警](#第七章-创建你的第一个告警)
- [第八章 模板系统详解](#第八章-模板系统详解)
- [第九章 通知机制](#第九章-通知机制)
- [第十章 Web UI 使用指南](#第十章-web-ui-使用指南)
- [第十一章 scollector 数据采集](#第十一章-scollector-数据采集)
- [第十二章 高级特性](#第十二章-高级特性)
- [第十三章 生产环境最佳实践](#第十三章-生产环境最佳实践)
- [附录 A 常用表达式函数速查表](#附录-a-常用表达式函数速查表)
- [附录 B 常见问题排查](#附录-b-常见问题排查)

---

## 第一章 Bosun 概述

### 1.1 什么是 Bosun

Bosun 是由 **Stack Overflow** 团队开源的一款**监控与告警系统**，采用 MIT 协议。它专注于**告警逻辑的定义与管理**，通过自带的表达式语言让用户能够灵活地编写告警规则，并在历史数据上进行测试后再上线。

### 1.2 Bosun 的核心优势

| 优势 | 说明 |
|------|------|
| **强大的表达式语言** | 支持丰富的数学、聚合、逻辑操作，可对时序数据进行复杂的条件判断 |
| **告警规则可测试** | 可以在历史数据上回溯测试告警规则，上线前验证准确性 |
| **多数据源支持** | 支持 OpenTSDB、Graphite、InfluxDB、Elasticsearch、Prometheus、Azure Monitor、CloudWatch |
| **丰富的模板系统** | 基于 Go template，告警通知内容可高度定制，支持内嵌图表 |
| **Web UI** | 提供完整的可视化界面：仪表盘、规则编辑器、图表、表达式编辑器 |
| **分层告警** | 支持 Warning / Critical 两级告警，以及 Unknown 状态检测 |
| **告警去重与收敛** | 只在严重级别升高时才发送通知，避免告警风暴 |

### 1.3 Bosun vs 其他告警系统

| 特性 | Bosun | Prometheus Alertmanager | Grafana Alerting |
|------|-------|------------------------|------------------|
| 独立表达式语言 | 是 | 基于 PromQL | 基于数据源查询 |
| 历史数据回溯测试 | 是 | 否 | 有限支持 |
| 多数据源 | 是 | 仅 Prometheus | 是 |
| 内置数据采集 | scollector | Exporters | 无 |
| 模板定制能力 | 非常强 | 有限 | 中等 |

---

## 第二章 核心架构与组件

### 2.1 架构总览

```
┌─────────────┐     ┌──────────────┐     ┌──────────────────┐
│ scollector  │────▶│   Bosun      │────▶│  Notifications   │
│ (数据采集)   │     │  (告警引擎)   │     │ (Email/HTTP/...) │
└─────────────┘     └──────┬───────┘     └──────────────────┘
                           │
                    ┌──────▼───────┐
                    │   TSDB       │
                    │ (OpenTSDB /  │
                    │  InfluxDB /  │
                    │  Prometheus) │
                    └──────────────┘
                           │
                    ┌──────▼───────┐
                    │   Redis /    │
                    │   Ledis      │
                    │ (状态存储)    │
                    └──────────────┘
```

### 2.2 核心组件说明

#### Bosun Server（核心告警引擎）

- 接收来自 scollector 的数据并转发到 TSDB
- 定期执行告警规则检查
- 管理告警状态（触发、升级、降级、关闭）
- 提供 Web UI 和 REST API
- 默认监听端口 **8070**

#### scollector（数据采集器）

- Bosun 配套的数据采集代理
- 自动采集操作系统指标（CPU、内存、磁盘、网络等）
- 支持自定义采集器（Custom Collectors）
- 以压缩 JSON 格式通过 REST API 推送数据

#### TSDB（时间序列数据库）

- 存储所有时序指标数据
- 支持 OpenTSDB（默认）、InfluxDB、Graphite、Prometheus 等

#### Redis / Ledis（状态存储）

- 存储告警状态、事件历史、静默规则等运行时数据
- 生产环境推荐使用 Redis

### 2.3 数据流转过程

```
1. scollector 采集主机指标
       │
       ▼
2. 数据发送到 Bosun Server（HTTP POST）
       │
       ▼
3. Bosun 将数据转发到 TSDB 存储
       │
       ▼
4. Bosun 定期（默认 5 分钟）执行告警规则
       │
       ▼
5. 表达式引擎从 TSDB 查询数据并计算
       │
       ▼
6. 如果触发条件为真 → 创建/更新 Incident
       │
       ▼
7. 如果严重级别升高 → 发送通知
```

---

## 第三章 环境搭建 — Docker 快速启动

### 3.1 前置条件

- Docker 已安装并运行
- Docker Compose（如果从源码构建）
- 至少 2GB 可用内存

### 3.2 方式一：Docker Hub 快速启动

```bash
docker run -d \
  -p 4242:4242 \
  -p 8070:8070 \
  --name bosun \
  stackexchange/bosun
```

等待约 30 秒后，访问 http://localhost:8070 即可看到 Bosun 界面。

> **说明**：
> - 端口 8070：Bosun Web UI
> - 端口 4242：OpenTSDB UI
> - 该镜像包含 HBase/OpenTSDB、Bosun、scollector

### 3.3 方式二：从 GitHub 源码构建（推荐获取最新版本）

```bash
# 克隆仓库
git clone https://github.com/bosun-monitor/bosun.git
cd bosun/docker

# 使用 Docker Compose 启动
docker-compose up -d
```

这会启动三个容器：
1. **OpenTSDB + HBase** — 时间序列数据库
2. **Redis** — Bosun 状态存储
3. **Bosun + scollector + TSDBrelay** — 核心服务

### 3.4 验证部署

1. 打开浏览器访问 http://localhost:8070
2. 点击 **Items** 标签页，查看是否有指标数据
3. 如果看到 `os.cpu`、`os.mem.total` 等指标，说明部署成功

### 3.5 验证 OpenTSDB

访问 http://localhost:4242 可以直接查看 OpenTSDB 的 Web 界面。

---

## 第四章 系统配置 (bosun.toml)

自 0.5.0 版本起，Bosun 配置分为两个文件：

| 文件 | 用途 | 修改后是否需要重启 |
|------|------|-------------------|
| `bosun.toml` | 系统级配置 | **需要重启** |
| 定义文件（由 `RuleFilePath` 指定） | 告警、模板、通知等 | **不需要重启** |

### 4.1 最小化配置示例

```toml
# bosun.toml — 最小化配置

# HTTP 监听地址
HTTPListen = ":8070"

# 告警检查频率（默认 5 分钟）
CheckFrequency = "5m"

# 默认执行间隔倍数
DefaultRunEvery = 1

# 定义文件路径（告警规则、模板、通知）
RuleFilePath = "/etc/bosun/rules.conf"

# 启用 Web UI 保存功能
EnableSave = true

# OpenTSDB 配置
[OpenTSDBConf]
    Host = "localhost:4242"

# 状态存储 — Redis 配置
[DBConf]
    RedisHost = "localhost:6379"
```

### 4.2 关键配置项详解

#### 检查频率

```toml
# 告警检查的最小时间间隔
CheckFrequency = "5m"

# 默认执行倍数（实际执行间隔 = CheckFrequency × DefaultRunEvery）
DefaultRunEvery = 1
```

如果 `CheckFrequency = "1m"` 且 `DefaultRunEvery = 5`，则告警默认每 5 分钟执行一次。单个告警可以通过 `runEvery` 关键字覆盖。

#### SMTP 邮件配置

```toml
[SMTPConf]
    EmailFrom = "bosun@example.com"
    Host = "mail.example.com"
    Username = "username"
    Password = "password"
```

#### 搜索时效

```toml
# UI 自动补全中显示数据的时间范围（默认 72 小时）
SearchSince = "72h"
```

#### 认证配置

```toml
[AuthConf]
    CookieSecret = "your-random-secret-here"
    [AuthConf.LDAP]
        Domain = "mycompany"
        LdapAddr = "ldap.mycompany.com:3269"
        DefaultPermission = "Reader"
```

### 4.3 支持的 TSDB 后端配置

```toml
# OpenTSDB
[OpenTSDBConf]
    Host = "ny-tsdb01:4242"
    Version = 2.2
    ResponseLimit = 25000000

# Graphite
[GraphiteConf]
    Host = "localhost:80"

# InfluxDB
[InfluxConf]
    URL = "https://myInfluxServer:1234"
    Timeout = "5m"

# Prometheus
[PromConf]
    [PromConf.default]
        URL = "https://prometheus.example.com"

# Elasticsearch
[ElasticConf]
    [ElasticConf.default]
        Hosts = ["http://elastic01:9200", "http://elastic02:9200"]
```

---

## 第五章 定义文件 — 告警、模板与通知

定义文件是 Bosun 的核心，包含告警规则、模板、通知配置和全局变量。修改此文件**不需要**重启 Bosun。

### 5.1 文件格式

- 采用分段格式：`type name { ... }`
- 键值对：`key = value`
- 支持反引号多行字符串：`` ` ... ` ``
- 注释使用 `#`
- 变量以 `$` 开头

```
# 这是注释

$globalVar = someValue

alert myAlert {
    $localVar = someExpression
    warn = $localVar > 80
    crit = $localVar > 95
}

template myTemplate {
    subject = `Alert: {{.Alert.Name}}`
    body = `<p>Details here</p>`
}

notification myNotification {
    email = admin@example.com
}
```

### 5.2 文件结构总览

```
┌──────────────────────────────┐
│  全局变量 ($var = value)      │
├──────────────────────────────┤
│  macro   宏定义               │
├──────────────────────────────┤
│  lookup  查找表               │
├──────────────────────────────┤
│  template 模板定义            │
├──────────────────────────────┤
│  notification 通知定义        │
├──────────────────────────────┤
│  alert 告警规则               │
└──────────────────────────────┘
```

---

## 第六章 表达式语言基础

Bosun 的表达式语言是定义告警触发条件的核心。它将时间序列数据最终归约为一个数字：**0 表示不触发（false）**，**非 0 表示触发（true）**。

### 6.1 数据类型

| 类型 | 说明 | 示例 |
|------|------|------|
| **Scalar** | 单个数值，无分组标签 | `5`、`3.14` |
| **NumberSet** | 带标签的数值集合，每个唯一分组一个值 | `{host=web01}: 85.3` |
| **SeriesSet** | 带标签的时间序列（时间戳-值对的数组） | 从 `q()` 查询返回 |
| **VariantSet** | 泛型类型，可以是上述任意一种 | 用于通用函数 |

### 6.2 典型的数据归约流程

```
TSDB 查询 (q函数)
    │
    ▼
SeriesSet（多条时间序列）
    │
    ▼  使用聚合函数（avg, max, min, sum, count...）
    │
NumberSet（每个分组一个数值）
    │
    ▼  使用比较运算符（>, <, ==, !=...）
    │
NumberSet（每个分组为 0 或非 0）
    │
    ▼  作为 warn/crit 的值
    │
是否触发告警
```

### 6.3 运算符

```
算术运算：  +  -  *  /  %
比较运算：  <  >  ==  !=  >=  <=
逻辑运算：  &&  ||  !
```

**优先级**（从高到低）：
1. `()` 和一元运算符 `!`、`-`
2. `*`、`/`、`%`
3. `+`、`-`
4. `==`、`!=`、`>`、`>=`、`<`、`<=`
5. `&&`
6. `||`

### 6.4 核心查询函数

#### q() — OpenTSDB 查询

```
q(query, startDuration, endDuration) → SeriesSet
```

```
# 查询过去 1 小时所有主机的 CPU 使用率
q("sum:rate{counter,,1}:os.cpu{host=*}", "1h", "")

# 查询过去 30 分钟，结束于 5 分钟前
q("sum:rate{counter,,1}:os.cpu{host=web01}", "30m", "5m")
```

- 第一个参数：OpenTSDB 查询字符串
- 第二个参数：起始时间（距今的偏移量）
- 第三个参数：结束时间（空字符串表示"现在"）

#### band() — 历史区间查询

```
band(query, duration, period, num) → SeriesSet
```

```
# 查询过去 7 天中每天同一时间段 1 小时的数据
band("sum:rate{counter,,1}:os.cpu{host=*}", "1h", "1d", 7)
```

用于获取历史同期数据，常用于环比检测。

### 6.5 聚合（归约）函数

| 函数 | 说明 |
|------|------|
| `avg(seriesSet)` | 平均值 |
| `max(seriesSet)` | 最大值 |
| `min(seriesSet)` | 最小值 |
| `sum(seriesSet)` | 求和 |
| `count(seriesSet)` | 数据点数量 |
| `last(seriesSet)` | 最后一个数据点 |
| `first(seriesSet)` | 第一个数据点 |
| `median(seriesSet)` | 中位数 |
| `percentile(seriesSet, p)` | 百分位数 |
| `dev(seriesSet)` | 标准差 |
| `len(seriesSet)` | 序列长度 |

### 6.6 完整表达式示例

```
# 示例1：简单的 CPU 告警
avg(q("sum:rate{counter,,1}:os.cpu{host=*}", "1h", "")) > 80

# 示例2：内存使用百分比
$total = max(q("sum:os.mem.total{host=*}", "5m", ""))
$used = max(q("sum:os.mem.used{host=*}", "5m", ""))
($used / $total) * 100 > 90

# 示例3：结合 band 做环比告警 — 当前值超过过去 7 天同期均值的 2 倍
$current = avg(q("sum:rate{counter,,1}:os.cpu{host=*}", "1h", ""))
$historical = avg(band("sum:rate{counter,,1}:os.cpu{host=*}", "1h", "1d", 7))
$current > $historical * 2
```

---

## 第七章 创建你的第一个告警

### 7.1 告警创建工作流

Bosun 鼓励按照以下流程创建告警：

```
Items → Graph → Expression → Rule → Test → 部署
  │       │         │          │       │
  │       │         │          │       └─ 在历史数据上验证
  │       │         │          └─ 编写完整的告警规则
  │       │         └─ 调整表达式，归约为数值
  │       └─ 可视化指标行为
  └─ 选择要监控的指标
```

### 7.2 步骤一：选择指标 (Items)

1. 打开 Bosun Web UI（http://localhost:8070）
2. 点击 **Items** 标签页
3. 找到 `os.cpu` 并点击，自动进入 Graph 页面

### 7.3 步骤二：图形化探索 (Graph)

在 Graph 页面上：
- 可以看到所有主机的 CPU 使用率图表
- 在 Host 字段输入具体主机名，点击 **Query** 筛选
- 页面底部的 **Queries** 区域显示了查询语法
- 点击底部的 **Expression** 按钮进入下一步

### 7.4 步骤三：调整表达式 (Expression)

Expression 页面允许微调查询。将原始查询包裹在聚合函数中：

```
# 原始查询（返回完整时间序列）
q("sum:rate{counter,,1}:os.cpu{host=your-host}", "1h", "")

# 添加 avg 聚合（归约为单个数值）
avg(q("sum:rate{counter,,1}:os.cpu{host=your-host}", "1h", ""))
```

点击 **Test** 按钮验证结果为单个数字。然后点击 **Rule** 进入规则编辑。

### 7.5 步骤四：编写告警规则 (Rule)

#### 最小化告警

```
alert cpu.is.too.high {
    template = test
    $metric = q("sum:rate{counter,,1}:os.cpu{host=*}", "1h", "")
    $avgcpu = avg($metric)
    crit = $avgcpu > 80
    warn = $avgcpu > 60
}
```

**逐行解析：**

| 行 | 说明 |
|----|------|
| `alert cpu.is.too.high` | 告警名称，全局唯一 |
| `template = test` | 使用名为 "test" 的模板 |
| `$metric = q(...)` | 变量：查询所有主机过去 1 小时的 CPU 数据 |
| `$avgcpu = avg($metric)` | 变量：计算平均值 |
| `crit = $avgcpu > 80` | CPU 超过 80% 触发 Critical |
| `warn = $avgcpu > 60` | CPU 超过 60% 触发 Warning |

> **注意**：`host=*` 表示告警会对每个主机独立评估。

#### 带通知的完整告警

```
alert cpu.is.too.high {
    template = cpu_alert
    $metric = q("sum:rate{counter,,1}:os.cpu{host=*}", "1h", "")
    $avgcpu = avg($metric)
    warn = $avgcpu > 60
    warnNotification = default
    crit = $avgcpu > 80
    critNotification = default
}
```

### 7.6 步骤五：测试告警

1. 在 Rule 页面点击 **Test** 按钮
2. **Results** 面板显示每个主机的告警状态
3. **Template** 面板显示渲染后的通知内容
4. 调整阈值和表达式直到满意

### 7.7 步骤六：部署告警

两种方式将告警持久化：

**方式一：通过 Web UI（推荐）**
- 前提：`bosun.toml` 中设置了 `EnableSave = true`
- 在 Rule Editor 中编辑并点击 Save

**方式二：手动编辑配置文件**
- 将告警规则追加到定义文件中
- Bosun 会自动检测文件变更并重新加载

### 7.8 常用告警关键字速查

| 关键字 | 说明 |
|--------|------|
| `warn` | 警告级别触发条件 |
| `crit` | 严重级别触发条件 |
| `warnNotification` | 警告通知方式 |
| `critNotification` | 严重通知方式 |
| `template` | 通知模板名称 |
| `depends` | 告警依赖（依赖告警为真时不评估） |
| `ignoreUnknown` | 忽略 Unknown 状态 |
| `unknownIsNormal` | Unknown 当作 Normal 处理 |
| `squelch` | 按标签过滤，匹配的组不触发告警 |
| `runEvery` | 执行频率（CheckFrequency 的倍数） |
| `log` | 日志型告警（不显示在仪表盘上） |

---

## 第八章 模板系统详解

模板定义了告警通知的外观和内容。基于 Go 的 `text/template`（subject）和 `html/template`（body）。

### 8.1 模板基本结构

```
template my_template {
    subject = `{{.Last.Status}}: {{.Alert.Name}} on {{.Group.host}}`
    body = `
    <p>Alert: {{.Alert.Name}} triggered on {{.Group.host}}</p>
    <hr>
    <p><strong>Computation</strong></p>
    <table>
        {{range .Computations}}
            <tr>
                <td><a href="{{$.Expr .Text}}">{{.Text}}</a></td>
                <td>{{.Value}}</td>
            </tr>
        {{end}}
    </table>
    <hr>
    {{.Graph .Alert.Vars.metric}}
    <hr>
    <p><strong>Relevant Tags</strong></p>
    <table>
        {{range $k, $v := .Group}}
            <tr><td>{{$k}}</td><td>{{$v}}</td></tr>
        {{end}}
    </table>
    `
}
```

### 8.2 常用模板变量

| 变量 | 类型 | 说明 |
|------|------|------|
| `{{.Id}}` | int64 | Incident 唯一 ID |
| `{{.Start}}` | time.Time | 事件开始时间 |
| `{{.AlertKey}}` | string | 告警键（`alertname{tagset}`） |
| `{{.Tags}}` | string | 标签字符串 |
| `{{.Subject}}` | string | 渲染后的主题（仅在 body 中可用） |
| `{{.NeedAck}}` | bool | 是否需要确认 |
| `{{.CurrentStatus}}` | Status | 当前严重级别 |
| `{{.WorstStatus}}` | Status | 历史最高严重级别 |
| `{{.Alert.Name}}` | string | 告警名称 |
| `{{.Alert.Vars.xxx}}` | string | 告警中定义的变量 |
| `{{.Group}}` | map | 标签键值对 |
| `{{.Events}}` | []Event | 事件列表 |
| `{{.Computations}}` | []Computation | 计算结果 |
| `{{.IsEmail}}` | bool | 是否为邮件渲染 |

### 8.3 模板中使用图表

```
template with_graph {
    subject = `CPU Alert on {{.Group.host}}`
    body = `
    <p>Average CPU: {{.Eval .Alert.Vars.avgcpu}}</p>
    {{/* 内嵌 SVG 图表 */}}
    {{.Graph .Alert.Vars.metric}}
    `
}
```

`{{.Graph}}` 会生成 SVG 图表，可以直接在邮件中显示。

### 8.4 条件判断与循环

```
template advanced {
    subject = `{{.Alert.Name}} - {{.CurrentStatus}}`
    body = `
    {{/* 条件判断 */}}
    {{if eq .CurrentStatus.String "critical"}}
        <h1 style="color:red">CRITICAL ALERT</h1>
    {{else}}
        <h1 style="color:orange">WARNING</h1>
    {{end}}

    {{/* 遍历事件 */}}
    <table>
        <tr><th>Time</th><th>Status</th></tr>
        {{range $event := .Events}}
        <tr>
            <td>{{$event.Time}}</td>
            <td>{{$event.Status}}</td>
        </tr>
        {{end}}
    </table>
    `
}
```

### 8.5 模板包含（复用）

```
template header {
    body = `
    <style>
        td, th { padding-right: 10px; }
    </style>
    <h2>Bosun Alert</h2>
    `
}

template my_alert_template {
    subject = `Alert: {{.Alert.Name}}`
    body = `
    {{template "header" .}}
    <p>Details...</p>
    `
}
```

### 8.6 CSS 内联

Bosun 自动将 `<style>` 块中的 CSS 内联到 HTML 元素上，因为大多数邮件客户端不支持 `<style>` 标签。

---

## 第九章 通知机制

### 9.1 通知类型

Bosun 支持两种通知方式：

| 类型 | 说明 |
|------|------|
| **Email** | 发送邮件通知 |
| **HTTP POST** | 发送 HTTP 请求到指定 URL |

### 9.2 Email 通知

```
notification email_ops {
    email = ops-team@example.com, oncall@example.com
}

notification email_dev {
    email = dev-team@example.com
}
```

### 9.3 HTTP POST 通知

适用于集成 Slack、PagerDuty、企业微信、飞书等。

```
notification slack {
    post = https://hooks.slack.com/services/T00/B00/xxxx
    body = `{"text": "{{.Subject}}"}`
    contentType = application/json
}
```

### 9.4 通知链（Escalation）

```
notification default {
    email = primary-oncall@example.com
    next = escalation
    timeout = 30m
}

notification escalation {
    email = manager@example.com, secondary-oncall@example.com
    next = final_escalation
    timeout = 1h
}

notification final_escalation {
    email = director@example.com
}
```

**通知链流程**：
1. 告警触发 → 通知 `default`（primary-oncall）
2. 30 分钟无人确认 → 升级到 `escalation`（manager + secondary-oncall）
3. 再过 1 小时无人确认 → 升级到 `final_escalation`（director）
4. 一旦有人 Acknowledge，通知链停止

### 9.5 在告警中引用通知

```
alert disk_space {
    template = disk_template
    $pct = ... # 磁盘使用百分比表达式
    warn = $pct > 80
    warnNotification = email_ops
    crit = $pct > 95
    critNotification = email_ops, slack
}
```

### 9.6 通知行为要点

- 通知**仅在严重级别升高时**发送（Normal → Warn，Warn → Crit）
- 同一 Incident 同一级别不会重复通知
- 通知链例外：未确认时会按 timeout 周期升级
- 可通过 `runOnActions = false` 禁止在用户操作（如 Acknowledge）时发送

---

## 第十章 Web UI 使用指南

### 10.1 界面导航

| 标签页 | 功能 |
|--------|------|
| **Dashboard** | 告警仪表盘，显示所有活跃的 Incident |
| **Items** | 浏览已索引的指标和标签 |
| **Graph** | 图形化查询工具（OpenTSDB） |
| **Expression** | 表达式编辑器和测试 |
| **Rule** | 告警规则编辑和测试 |
| **Test Config** | 验证配置文件语法 |
| **Silence** | 创建和管理静默规则 |
| **Host** | 主机视图（CPU、内存、网络、磁盘） |

### 10.2 Dashboard（仪表盘）

#### 颜色含义

| 颜色 | 含义 |
|------|------|
| 红色 | Critical |
| 黄色 | Warning |
| 蓝色 | Unknown |
| 绿色 | Normal |

左侧细条表示**当前状态**，右侧主色条表示**最近异常状态**。

#### 图标含义

| 图标 | 含义 |
|------|------|
| ❗ | 告警当前处于活跃（非 Normal）状态 |
| 🔇 | 告警已被静默（Silenced） |
| ❓ | 告警被标记为未评估（Unevaluated），通常由依赖关系导致 |
| 🔥 | 告警处于 Error 状态（Bosun 内部错误） |

#### 操作按钮

| 操作 | 说明 |
|------|------|
| **Acknowledge** | 确认告警，阻止进一步通知升级 |
| **Close** | 关闭告警，从仪表盘移除（需要告警已恢复 Normal） |
| **Forget** | 让 Bosun 忘记该告警实例（适用于已下线的主机） |
| **Force Close** | 强制关闭（不要求 Normal 状态） |
| **Purge** | 删除告警及其所有历史记录 |
| **History** | 查看告警历史时间线 |
| **Note** | 附加备注 |

### 10.3 告警过滤语法

在仪表盘上可以使用过滤语法快速查找告警：

```
# 按告警名称过滤
name:cpu*

# 按状态过滤
status:critical

# 按标签过滤
hasTag:host=web*

# 按确认状态过滤
ack:false

# 组合过滤
status:critical AND name:cpu* AND ack:false

# 排除已静默的告警
hidden:false
```

### 10.4 Rule Editor（规则编辑器）

Rule Editor 是开发告警的核心工具：

1. **文本编辑区** — 编辑告警规则和模板
2. **Jump 下拉菜单** — 快速定位到特定告警或模板
3. **From / To 时间控制**：
   - 留空 → 在当前时间做单次测试
   - 设置 From → 在指定时间做单次测试
   - 设置 From 和 To → 在时间范围内做多次测试
4. **Test 按钮** — 执行测试
5. **Results / Template / Timeline 标签** — 查看结果

> **提示**：在调试模板时，将 From 固定为一个时间点，这样多次测试时可以利用 Bosun 的查询缓存，提升速度。

---

## 第十一章 scollector 数据采集

### 11.1 scollector 简介

scollector 是 Bosun 配套的数据采集代理程序。支持 Linux、Windows 和 Mac。

### 11.2 默认采集的指标

| 类别 | 示例指标 |
|------|----------|
| **CPU** | `os.cpu`, `os.cpu.clock` |
| **内存** | `os.mem.total`, `os.mem.used`, `os.mem.free` |
| **磁盘** | `os.disk.fs.space_total`, `os.disk.fs.space_used` |
| **网络** | `os.net.bytes`, `os.net.packets`, `os.net.errors` |
| **系统** | `os.system.uptime`, `os.loadavg_1` |

### 11.3 配置 scollector

#### 命令行方式

```bash
# 指定 Bosun 服务器地址
scollector -h bosun-server:8070
```

#### 配置文件方式

在 scollector 二进制文件同目录下创建 `scollector.conf`：

```
host=bosun-server:8070
```

### 11.4 自定义采集器

scollector 支持运行外部脚本作为自定义采集器。将脚本放在特定目录下，scollector 会按规则调用。

脚本输出格式（OpenTSDB 格式）：

```
metric timestamp value tagk1=tagv1 tagk2=tagv2
```

---

## 第十二章 高级特性

### 12.1 告警依赖 (depends)

避免级联告警。当上游告警触发时，下游告警自动标记为"未评估"。

```
alert host.down {
    template = generic
    $ping = max(q("sum:bosun.ping.timeout{host=*}", "5m", ""))
    crit = $ping > 0
}

alert cpu.high {
    template = generic
    depends = alert("host.down", "crit")
    $cpu = avg(q("sum:rate{counter,,1}:os.cpu{host=*}", "1h", ""))
    warn = $cpu > 60
    crit = $cpu > 80
}
```

当 `host.down` 为 Critical 时，`cpu.high` 不会被评估（因为主机都 down 了，CPU 告警没有意义）。

### 12.2 Squelch（告警压制）

按标签过滤，匹配的分组不会触发告警。

```
alert disk.space {
    template = generic
    $pct = ...
    warn = $pct > 80
    crit = $pct > 95
    # 压制所有 NY 数据中心 prod 层的告警
    squelch = host=ny-web.*,tier=prod
}
```

### 12.3 Lookup Tables（查找表）

根据标签值动态匹配不同的阈值或通知。

```
lookup cpu_threshold {
    entry host=web* {
        warn_val = 70
        crit_val = 90
    }
    entry host=db* {
        warn_val = 50
        crit_val = 80
    }
    entry host=* {
        warn_val = 80
        crit_val = 95
    }
}

alert cpu.by.role {
    template = generic
    $cpu = avg(q("sum:rate{counter,,1}:os.cpu{host=*}", "1h", ""))
    warn = $cpu > lookup("cpu_threshold", "warn_val")
    crit = $cpu > lookup("cpu_threshold", "crit_val")
}
```

### 12.4 Macro（宏）

减少重复配置。

```
macro host_based {
    warnNotification = default
    critNotification = default
}

alert cpu.high {
    macro = host_based
    template = generic
    $cpu = avg(q("sum:rate{counter,,1}:os.cpu{host=*}", "1h", ""))
    warn = $cpu > 80
    crit = $cpu > 95
}

alert mem.high {
    macro = host_based
    template = generic
    $mem_pct = ...
    warn = $mem_pct > 80
    crit = $mem_pct > 95
}
```

### 12.5 日志型告警 (Log Alerts)

不显示在仪表盘上，每次检查如果异常就通知。适合日志监控场景。

```
alert error.spike {
    log = true
    maxLogFrequency = 5m
    template = log_template
    $errors = ...
    crit = $errors > 100
    critNotification = slack
}
```

### 12.6 Unknown 状态处理

| 选项 | 说明 |
|------|------|
| `ignoreUnknown = true` | 数据消失时不触发 Unknown |
| `unknownIsNormal = true` | Unknown 自动转为 Normal |
| `unknown = 10m` | 自定义 Unknown 超时时间 |

### 12.7 使用 Elasticsearch 查询

```
$index = esls("logstash")
$filter = esand(esquery("message", "error"), esquery("host", "web*"))
$count = escount($index, "host", $filter, "1m", "1h", "")
```

### 12.8 使用 Prometheus 查询

```
$cpu = prom("default", "node_cpu_seconds_total", "mode,instance", '1m', "mode!='idle'", "1h", "")
```

---

## 第十三章 生产环境最佳实践

### 13.1 部署建议

| 项目 | 建议 |
|------|------|
| **状态存储** | 使用 Redis（非 Ledis），并配置持久化 |
| **高可用** | 使用 Redis Sentinel |
| **TSDB** | 生产环境使用独立的 OpenTSDB/HBase 集群 |
| **配置管理** | 将定义文件纳入 Git 版本控制 |
| **备份** | 使用 `CommandHookPath` 在保存时自动备份/提交 |
| **HTTPS** | 配置 TLS 证书 |
| **认证** | 启用 LDAP 认证 |

### 13.2 告警规则设计原则

1. **每个告警应该是可操作的** — 收到告警后应该有明确的处理步骤
2. **使用有意义的告警名称** — `disk.space.low` 优于 `alert1`
3. **在历史数据上测试** — 利用 Rule Editor 的时间范围测试功能
4. **设置合理的阈值** — 过低的阈值导致告警疲劳
5. **利用依赖关系** — 避免级联告警
6. **添加 `$notes` 变量** — 在告警中说明背景和处理方法
7. **使用 Lookup Tables** — 不同角色的主机使用不同阈值

### 13.3 模板设计原则

1. **提供上下文** — 包含图表、相关指标、链接
2. **包含处理建议** — 在模板中加入 runbook 链接
3. **使用模板包含** — 复用 header/footer
4. **测试邮件渲染** — 使用 Rule Editor 的 Email 测试功能

### 13.4 性能优化

```toml
# 合理设置检查频率
CheckFrequency = "1m"
DefaultRunEvery = 5

# 限制 OpenTSDB 响应大小
[OpenTSDBConf]
    ResponseLimit = 25000000

# 分散告警检查时间
AlertCheckDistribution = "simple"
```

### 13.5 配置版本控制

```toml
# 保存时自动执行 Git 提交
CommandHookPath = "/opt/bosun/hooks/git-commit.sh"
```

`git-commit.sh` 示例：

```bash
#!/bin/bash
FILE=$1
USER=$2
MSG=$3

cd $(dirname $FILE)
git add $(basename $FILE)
git commit -m "$USER: $MSG"
git push origin main
```

---

## 附录 A 常用表达式函数速查表

### 查询函数

| 函数 | 数据源 | 说明 |
|------|--------|------|
| `q(query, start, end)` | OpenTSDB | 时间序列查询 |
| `band(query, duration, period, num)` | OpenTSDB | 历史区间查询 |
| `graphite(query, start, end, format)` | Graphite | Graphite 查询 |
| `influx(db, query, start, end, groupBy)` | InfluxDB | InfluxDB 查询 |
| `prom(...)` | Prometheus | Prometheus 查询 |
| `escount(...)` | Elasticsearch | 文档计数 |
| `esstat(...)` | Elasticsearch | 字段统计 |

### 聚合函数

| 函数 | 输入 | 输出 | 说明 |
|------|------|------|------|
| `avg(x)` | SeriesSet | NumberSet | 平均值 |
| `max(x)` | SeriesSet | NumberSet | 最大值 |
| `min(x)` | SeriesSet | NumberSet | 最小值 |
| `sum(x)` | SeriesSet | NumberSet | 求和 |
| `count(x)` | SeriesSet | NumberSet | 数据点数量 |
| `last(x)` | SeriesSet | NumberSet | 最后一个值 |
| `first(x)` | SeriesSet | NumberSet | 第一个值 |
| `median(x)` | SeriesSet | NumberSet | 中位数 |
| `dev(x)` | SeriesSet | NumberSet | 标准差 |
| `percentile(x, p)` | SeriesSet | NumberSet | 百分位数 |
| `len(x)` | SeriesSet | NumberSet | 序列长度 |

### 分组操作函数

| 函数 | 说明 |
|------|------|
| `t(x, tagKey)` | 转置：按指定 tag 重新分组 |
| `ungroup(x)` | 移除所有标签，转为 Scalar |
| `rename(x, pairs)` | 重命名标签键 |

### 条件与逻辑函数

| 函数 | 说明 |
|------|------|
| `alert(name, key)` | 引用其他告警的状态（用于 depends） |
| `abs(x)` | 绝对值 |
| `ceil(x)` | 向上取整 |
| `floor(x)` | 向下取整 |
| `drop(x, tagKey)` | 丢弃指定标签 |
| `nv(x, default)` | 为缺失的标签组提供默认值 |

### 时间序列操作函数

| 函数 | 说明 |
|------|------|
| `merge(series...)` | 合并多个序列 |
| `series(tagset, epoch, value...)` | 手动构造序列 |
| `shift(x, duration)` | 时间偏移 |
| `over(query, duration, period, num)` | 获取多个历史同期的数据叠加 |
| `crop(x, start, end)` | 裁剪序列到指定时间范围 |

---

## 附录 B 常见问题排查

### B.1 告警一直是 Unknown 状态

**原因**：Bosun 记住了它见过的 tagset，当该 tagset 的数据不再出现时触发 Unknown。

**解决方案**：
- 如果主机已下线：使用 Dashboard 的 **Forget** 操作
- 如果是临时性数据：在告警中设置 `ignoreUnknown = true`
- 如果没有数据就应该恢复正常：设置 `unknownIsNormal = true`

### B.2 告警不发送通知

**检查清单**：
1. 是否配置了 `warnNotification` / `critNotification`？
2. SMTP 配置是否正确？
3. 告警是否被静默（Silenced）？
4. 严重级别是否升高了？（同级别不会重复通知）

### B.3 Expression 返回错误

**常见错误**：
- `response too large`：添加更多标签过滤或使用 `ResponseLimit`
- `unjoined`：两个 NumberSet 的标签不匹配，可设置 `unjoinedOk = true`
- `divide by zero`：确保除数不为零

### B.4 告警触发过于频繁

**建议**：
- 增大查询时间窗口（如从 "5m" 改为 "1h"）
- 提高阈值
- 使用 `avg()` 代替 `last()`
- 使用 `band()` 做环比检测，适应正常波动

### B.5 修改配置后未生效

- **系统配置** (`bosun.toml`)：需要**重启 Bosun**
- **定义文件**（告警/模板/通知）：通过 Web UI 保存或 API 触发 reload，**不需要重启**

---

## 学习路线建议

```
第 1 天：搭建环境 + 浏览 Web UI（第3章、第10章）
    │
第 2 天：理解数据类型和表达式语言（第6章）
    │
第 3 天：创建第一个告警（第7章）
    │
第 4 天：学习模板系统（第8章）
    │
第 5 天：配置通知和通知链（第9章）
    │
第 6-7 天：高级特性 + 最佳实践（第12章、第13章）
```

---

## 参考资源

| 资源 | 地址 |
|------|------|
| 官方文档 | https://bosun.org |
| GitHub 仓库 | https://github.com/bosun-monitor/bosun |
| 表达式文档 | https://bosun.org/expressions.html |
| 告警定义文档 | https://bosun.org/definitions |
| 系统配置文档 | https://bosun.org/system_configuration |
| scollector 文档 | https://godoc.org/bosun.org/cmd/scollector |

---

> **版权声明**：本讲义基于 Bosun 官方文档整理编写，Bosun 采用 MIT 开源协议。

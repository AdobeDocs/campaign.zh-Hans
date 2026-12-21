---
title: 新的Campaign v8 API
description: 新的Campaign v8 API
feature: Architecture, API, FFDA
role: Developer
level: Intermediate
exl-id: dd822f88-b27d-4944-879c-087f68e79825
TQID: 'https://experienceleague.adobe.com/QH0Vnh9hi9bHuaY16UTn26NkuIIsb04dyNMhzkrpVdQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '535'
ht-degree: 3%
---
# 特定的FFDA Campaign API{#gs-new-api}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何在工作流或SOAP调用中使用xtk.session.ingest和xtk.session.ingestExt API插入、更新或删除数据，以便在Enterprise (FFDA)部署中的Campaign本地数据库和云数据库之间管理数据。

>[!ENDSHADEBOX]

在[企业(FFDA)部署](enterprise-deployment.md)的上下文中，Campaign v8提供两个特定的API，用于管理Campaign本地数据库和云数据库之间的数据。 使用这些功能的先决条件是在架构上启用暂存机制。 [了解详情](staging.md)

* 引入API： **xtk.session.ingest**

  此API仅用于数据插入。 [了解详情](#data-insert-api)

* 数据更新/删除API： **xtk.session.ingestExt**

  此API用于更新或删除数据。 [了解详情](#data-update-api)

专用的内置工作流将同步云数据库中的数据。

## 插入数据{#data-insert-api}

**xtk.session.ingest** API仅专用于数据插入。 无更新/删除。

### 插入而不进行协调{#insert-no-reconciliation}

**在工作流中**

在&#x200B;**Javascript代码**&#x200B;活动中使用以下代码在云数据库中插入数据，而不进行协调：

```javascript
var xmlStagingSampleTable = <sampleTableStg
                                testcol1="testValue1"
                                testcol2="testValue2"
                                xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

执行工作流后，会按预期提供暂存表。

通过SOAP调用&#x200B;**&#x200B;**

1. 获取身份验证令牌。
1. 触发API。 有效负载为：

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:Ingest>
           <urn:sessiontoken>___xxxxxxx-xxxx-xxx-xxx-xxxxxxxxxxx</urn:sessiontoken>
           <urn:domDoc>
               <sampleTableStg
                   testcol1="Test Value 1 (from SOAP)"
                   testcol2="Test Value 2 (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:Ingest>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. UUID会在SOAP响应中发送回：

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string">e1e7c8b3-6f79-44da-a72d-49ed0f73db2c</pstrSUuids>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

因此，会按预期提供暂存表。

![暂存模式示例表（暂存）内容列出四个记录，测试列1和测试列2值为](assets/no-reconciliation.png)

### 插入并协调

**在工作流中**

在&#x200B;**Javascript代码**&#x200B;活动中使用以下代码以通过协调将数据插入云数据库：

```javascript
var xmlStagingSampleTable = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue1"
                              testcol2="testValue2"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;         
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

执行工作流后，会按预期提供暂存表。

![暂存模式示例表（暂存）内容现列出六条记录，包括ABC12345和ABDCD321](assets/with-reconciliation.png)


通过SOAP调用&#x200B;**&#x200B;**

1. 获取身份验证令牌。
1. 触发API。 有效负载为：

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
     <urn:Ingest>
        <urn:sessiontoken>___5e71f4bf-d38a-4ba8-ac15-35a958f7f138</urn:sessiontoken>
        <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                testcol1="Test Value 1 (from SOAP)"
                testcol2="Test Value 2 (from SOAP)"
                xtkschema="dem:sampleTableStg">
            </sampleTableStg>
        </urn:domDoc>
     </urn:Ingest>
    </soapenv:Body>
   </soapenv:Envelope>
   ```

1. 在此情况下，不会将UUID提供回响应，因为它已在有效负载中提供。 响应为：

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string"/>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

因此，会按预期提供暂存表。

## 更新或删除数据{#data-update-api}

**xtk.session.IngestExt** API已针对数据更新/删除进行了优化。 仅用于插入，首选&#x200B;**xtk.session.ingest**。 当记录键不在临时表中时，插入起作用。

### 插入/更新

**在工作流中**

在&#x200B;**Javascript代码**&#x200B;活动中使用以下代码来更新云数据库中的数据：

```javascript
var xmlStagingRecipient = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue A (updated)"
                              testcol2="testValue B (updated)"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
xtk.session.IngestExt(xmlStagingRecipient);
```

执行工作流后，会按预期更新暂存表。

![暂存表内容，其中记录ABC12345现在显示testValue A（已更新）和testValue B（已更新）](assets/updated-data.png)

通过SOAP调用&#x200B;**&#x200B;**

1. 获取身份验证令牌。
1. 触发API。 有效负载为：

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:IngestExt>
           <urn:sessiontoken>___444cd168-a1e2-4fb6-a2a8-73be9f133489</urn:sessiontoken>
           <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                   testcol1="Test Value E (from SOAP)"
                   testcol2="Test Value F (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:IngestExt>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. SOAP响应为：

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestExtResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default"/>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

因此，会按预期更新暂存表。

## 订阅管理 {#sub-apis}

Campaign中的订阅管理在[管理Campaign中的订阅和退订](../start/subscriptions.md)中进行了说明。

订阅和退订数据的插入依赖于Campaign本地数据库中的[暂存机制](staging.md)。 订阅者信息临时存储在本地数据库的临时表中，同步工作流将此数据从本地数据库发送到云数据库。 因此，订阅和退订进程是&#x200B;**异步**。 选择加入和选择退出请求每小时通过特定的技术工作流处理。 [了解详情](replication.md#workflows)


**相关主题**

* [Campaign JSAPI](https://experienceleague.adobe.com/zh-hans/tools/campaign-api){target="_blank"}

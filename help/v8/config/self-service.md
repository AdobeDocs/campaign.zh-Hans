---
title: Campaign 控制面板
description: Campaign 控制面板入门
feature: Control Panel, Monitoring
role: Admin
level: Beginner
exl-id: b8aa89ac-19f4-4df3-9f36-860aca61bea3
TQID: 'https://experienceleague.adobe.com/cAHOzLoUPZ4sRNzKa1MYQg8E5zaBB3XuBdTxrSTBlPU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 78%
---
# Campaign 控制面板 {#ac-control-panel}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何访问Campaign控制面板并使用它来管理SFTP、监视子域和证书以及管理实例设置，以便您无需联系Adobe即可更改设置。

>[!ENDSHADEBOX]

Campaign 控制面板允许管理每个实例的设置并跟踪使用情况，从而帮助 Adobe Campaign 产品管理员提高工作效率。 其直观的界面可让您轻松监控关键资产的使用情况，并执行管理任务，如将 IP 地址添加到允许列表、SFTP 存储监控、密钥管理等。

主要优点：

* 无需联系 Adobe，即可自行快速更改设置。
* 根据不同的业务需求在不同时间配置设置。
* 根据需要控制访问设置，从而增强安全性。

您还可以使用Campaign控制面板配置实例设置，如IP允许列表、URL权限，以及检索有关实例的信息。

请参阅[Campaign控制面板文档](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=zh-Hans){target="_blank"}以了解详情。

## 如何访问控制面板？ {#ac-control-panel-access}

可直接从[!DNL Adobe CX Enterprise]访问该控制面板。 仅管理员用户可以访问。

>[!IMPORTANT]
>
>默认情况下，属于“管理员”产品配置文件的管理员用户可以访问控制面板。 根据您所属组织的配置，产品配置文件的命名会有所不同（“admin”、“admins”、“approval admin”等）。 **任何名称中包含“admin”一词的产品配置文件都将自动授予对“控制面板”的访问权限。**
>
>请仔细审查您的产品配置文件命名，确保只有授权用户才有控制面板访问权限。

[单击此处](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/accessing-control-panel.html?lang=zh-Hans){target="_blank"}以了解更多信息。

## 控制面板常见问题解答 {#ac-control-faq}

[单击此处](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=zh-Hans#control-panel){target="_blank"}以访问 Campaign 控制面板常见问题解答。

## SFTP 管理 {#ac-control-sftp}

在控制面板中，您可以与连接到您有权访问的 Campaign 实例的所有 SFTP 服务器进行交互。 您可以监测它们的存储容量、管理允许列表上的 IP 地址和公共 SSH 密钥。 [单击此处](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/about-sftp-management.html?lang=zh-Hans#sftp-management){target="_blank"}以了解更多信息。

## 子域和证书 {#ac-control-subdomain}

了解如何监测子域及其证书。

* [监控子域](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-subdomains.html?lang=zh-Hans){target="_blank"}
* [设置新子域](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=zh-Hans){target="_blank"}
* [监控子域的SSL证书](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-ssl-certificates.html?lang=zh-Hans){target="_blank"}

## 性能监控

控制面板提供了多项功能，可帮助您监测实例并确保实现最佳性能。 [单击此处](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/about-performance-monitoring.html?lang=zh-Hans){target="_blank"}

对于Campaign v8 Managed Cloud Services，Adobe还代表您监控基础架构、平台和软件流程。 了解有关[Adobe管理的监视](../start/monitor.md#adobe-cloud-monitoring)的详细信息。


## 实例设置

了解如何在控制面板中管理Campaign实例设置。
* [允许列表上的IP](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/ip-allow-listing-instance-access.html?lang=zh-Hans){target="_blank"}
* [URL 权限](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/url-permissions.html?lang=zh-Hans){target="_blank"}
* [实例详细信息](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/instance-details.html?lang=zh-Hans){target="_blank"}
* [GPG 密钥管理](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hans){target="_blank"}

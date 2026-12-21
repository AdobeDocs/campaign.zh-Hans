---
title: Adobe Campaign Analytics报告快速入门
description: 了解如何创建多维数据集
feature: Reporting
role: Developer
level: Beginner
exl-id: f57f3074-981f-4bcf-9274-7908cd00a4a2
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/rWE0PPnY4uRgpGy9a-cucZFSGnRyaI9IwwjJFmvYY9s'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '565'
ht-degree: 12%
---
# Campaign Analytics报告入门 {#gs-cube}

Adobe Campaign附带直观的数据探索工具，可用于创建动态报表。

使用营销分析功能来分析和测量数据、计算统计数据、简化和优化报告创建和计算。 您可以创建报告并构建目标群体，并将这些群体存储到列表中，以便在Adobe Campaign中用于定位或分段任务。

您可以扩展数据库探索和分析能力，同时使最终用户更容易配置报告和表：他们只需在创建其报告或表时选择现有（已经过完全配置）多维数据集，以处理计算、度量和统计。

多维数据集用于生成某些内置报告，包括[投放报告](delivery-reports.md)（投放跟踪、点击次数、打开次数等）。

>[!NOTE]
>
>根据您的数据拓扑（FDA或FFDA），可以将多维数据集存储在Snowflake中，这可以提高分析查询的性能。 单个多维数据集不能合并来自本地数据库和Snowflake的数据。


创建和配置多维数据集后，报告查询框和 Web 应用程序中即会使用这些多维数据集。 它们可以在数据透视表中使用和操作。

使用Campaign Marketing Analytics模块可以：

1. 创建多维数据集和指示器

   * 将数据汇总并存储到工作表中，以根据用户需求预先计算指标，
   * 减少用于报告和查询的各种计算所涉及的数据量，从而大大优化指标计算时间，
   * 简化数据访问，使用户能够根据各种维度操作数据（无论数据是否经过预聚合）。

   有关详细信息，请参阅[创建指标](cube-indicators.md)。

1. 创建数据透视表并浏览数据

   * 浏览计算的数据、配置的测量、
   * 选择要显示的数据及其显示模式，
   * 使所使用的措施和指标个性化，
   * 为非技术背景的用户提供交互式分析工具。

   有关详细信息，请参阅[使用多维数据集浏览数据](cube-tables.md)。

1. 使用立方中计算和聚合的数据构建查询。
1. 识别群体并在列表中引用它们。

## 术语 {#terminology}

处理多维数据集时的具体术语如下所示。

* **多维数据集** — 多维数据集是多维信息的表示形式：它向最终用户提供为交互式数据分析而设计的结构。

* **事实表/架构** — 事实表（或事实架构）包含分析所依据的原始数据或基本数据。 这些表格主要是大型卷表（可能包含链接表），其计算时间可能会很长。 例如，事实表可以是：broadlog表、purchase表等。

* **Dimension** — 通过维度，可将数据分组为多个组：创建维度后，这些维度将用作分析轴。 在大多数情况下，将为给定维度定义多个级别。 例如，对于临时维度，级别将为月、日、小时、分钟等。这组级别表示维层次结构并启用各种级别的数据分析。

* **量化** — 对于某些字段，您可以定义量化以分组值，使其更易于读取信息。 量化应用于级别。 我们建议您在可能有许多不同值时定义量化。

* **度量** — 最常见的度量是总和、平均值、最大值、最小值、标准偏差等。可以计算度量：例如，优惠的接受率是提供该优惠的次数与接受该优惠的次数之比。

---
product: campaign
title: 解释 Web 应用程序
description: 解释 Web 应用程序
feature: Web Apps
version: Campaign v8, Campaign Classic v7
exl-id: 82c5c610-8161-4686-aa79-1b690e763765
TQID: 'https://experienceleague.adobe.com/AVV-TybR3s6d68N7DS0TSKBN46-etor1Ezhlaah-MJs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 2%
---
# 解释 Web 应用程序{#translating-a-web-application}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在DCE中标记HTML块、收集要翻译的字符串以及翻译和批准它们，以便通过选择所需的语言预览翻译。

>[!ENDSHADEBOX]

您可以翻译使用Adobe Campaign数字内容编辑器(DCE)创建的Web应用程序页面。

如果通过Web应用程序的&#x200B;**[!UICONTROL Properties]**&#x200B;中的&#x200B;**[!UICONTROL Localization]**&#x200B;选项卡至少选择一种其他语言，则在使用DCE编辑的页面中添加HTML内容块时，将有一个新选项可用。

利用此选项，可指示是否必须翻译块内容。

要翻译的字符串的收集方式与Web应用程序的其他字符串相同，方法是通过应用程序的&#x200B;**[!UICONTROL Translations]**&#x200B;选项卡。 有关详细信息，请参阅[翻译Web窗体](translating-a-web-form.md)。

标记要翻译的字符串：

1. 在Web应用程序中打开使用DCE编辑的内容页面。

   在“预加载”、“页面”、“存储”、“结束”流中高亮显示页面活动的![Web应用程序编辑器](assets/dce_translation_3.png)

1. Select和HTML块。
1. 在右侧的参数块中，**[!UICONTROL Localization]**&#x200B;选项允许您标记所选块的内容。 默认情况下，只翻译页面标题。

   ![阻止本地化部分的选项及其翻译是/否切换突出显示](assets/dce_translation_1.png)

   >[!NOTE]
   >
   >字符串不能超过1023个字符。

   具体有三种情况：

   * 如果所选块包含多个字符串/块，则会将其标记为要翻译的单个字符串。 然后，该字符串包含此块中元素的HTML代码。
   * 如果要标记包含多个字符串的块，并且其中至少有一个字符串已标记，则会显示警告。 然后，您可以从隔离字符串中删除标记并添加整个块。

     ![分组确认对话框警告，该块已包含2个要翻译的元素](assets/dce_translation_4.png)

   * 如果要从已标记的块中包含的字符串中删除标记，则无法直接修改字符串翻译选项。 但是，您可以访问包含字符串的块以对其进行更改。

     ![本地化部分警告，该元素已在要翻译的块中，带有Select块按钮](assets/dce_translation_2.png)

1. 完成字符串的标记后，返回到Web应用程序并选择&#x200B;**[!UICONTROL Translations]**&#x200B;选项卡。
1. 选择 **[!UICONTROL Collect the strings to translate]**。 在DCE中标记的字符串将添加到Web应用程序的字符串中。

   >[!NOTE]
   >
   >收集字符串后，如果您在DCE中删除翻译标记，则不会从列表中删除它们。 这允许您将其保存在翻译记忆库中。

1. 翻译并批准字符串。

   然后，您可以通过从Web应用程序的&#x200B;**[!UICONTROL Preview]**&#x200B;选项卡中选择所需的语言来预览翻译。

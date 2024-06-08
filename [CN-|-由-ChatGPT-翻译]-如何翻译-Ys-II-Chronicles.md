##### 目录
* [开始前的准备](#开始前的准备)
* [概述](#概述)
* [使用 ysext 解压 .na/.ni 归档](#使用-ysext-解压-nani-归档)
* [更改字体以添加新字符](#更改字体以添加新字符)
* [重建 data_ys2.na 归档以将新字体插入游戏](#重建-data_ys2na-归档以将新字体插入游戏)
* [处理 DLL：在 exe 文件中翻译新字符串](#处理-dll在-exe-文件中翻译新字符串)
* [编辑脚本](#编辑脚本)
* [启动游戏](#启动游戏)
* [更多信息](#更多信息)

# 开始前的准备

要翻译游戏，你需要：
- 游戏 (Ys II Chronicles)
- [这一套工具：YCTT](https://github.com/TwnKey/YCTT/releases/download/v1.0/YCTT.v1.0.zip)
- [OpenOffice Calc](https://www.openoffice.org/download/index.html)

# 概述

大多数游戏文件都包含在 `Ys II/release/data_ys2.na` 中。
你需要 "ysext" 来解压它（请参阅 YCTT 内部）。归档中包含 Luigi Auriemma 为 Ys I/II/Origin 编写的修改版 ysext。

脚本（剧情、NPC 名称等）包含在 `Ys II/release/ys2_libre.ys2` 中，可以使用 "YsIIScenaTool" 提取和重新插入。

游戏使用的字体位于 `data_ys2.na/INIT/FONT_16.SKI`。使用 "YsIFontConverter" 将 .ttf 文件（TrueType 字体文件）转换为 FONT_16.SKI（或任何 .SKI 文件）。

最后，我提供了一个尽可能通用的 dll 文件 `dinput8.dll`，用于尽可能翻译游戏代码中的字符串（例如，标题屏幕上出现的 "NEW GAME"）。

# 使用 ysext 解压 .na/.ni 归档

非常简单。导航到 YCTT 的 "bin" 文件夹。在 bin/ysext 中，你有这个：
<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/c4748d9a-cdb4-42d5-ac66-d08b42d8c277" width="500" height=auto>
</p>
创建一个 "data" 文件夹，并运行 "1 - extract_files.bat"。可能需要更改 .bat 文件中指定的 "data_ys2.na" 位置，如果是这样，请使用记事本编辑该文件。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/58d1a5b5-d1a9-433d-bf79-c418000b8c8d" width="400" height=auto>
</p>

# 更改字体以添加新字符

现在，你可以访问字体文件 `data/INIT/FONT_16.SKI`。找到它并将其复制到 "bin/YsFontConverter" 文件夹中。在此文件夹中，你还可以找到 `config_font.ini`，用于更改字体大小、字体名称以及向字体添加新字符。要添加新字符，请将它们添加到此文件末尾。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/919b782e-a40d-45b9-a880-ddb572f7069b" width="400" height=auto>
</p>

你还有另一个 .ini 文件，叫做 `characters_kept.ini`。它看起来类似，但列出了你绝对想保留在游戏原始字体中的字符，例如，你的 .ttf 文件中没有的特殊字符。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/f8422595-7893-4403-ba46-9f5509c43675" width="400" height=auto>
</p>

要生成新字体，将你的 .ttf 文件放入 `fonts` 文件夹中，填写 config_font.ini，然后将你的 FONT_16.SKI 拖到 `YsIFontConverter.exe` 上。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/8559bbd3-e875-4cc1-b8fd-fe7a28c1f91d" width="400" height=auto>
</p>

过一段时间，它应生成两个文件在 `outputs` 文件夹中：

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/c112d4dd-f452-4c8d-95b1-5134bf7d3a10" width="600" height=auto>
</p>

首先，`FONT_16.SKI` 是新的字体文件，**需要将其放回 data_ys2.na 归档的原始位置 INIT/FONT_16.SKI**。

`text.ini` 包含你的新字符的 unicode 和其新自定义编码（shift-jis）的映射。这是一个极其重要的文件。**你需要将其复制到两个不同的位置：`bin/YsIIScenaTool/` 和 `ExeTranslateDLL/translation/`**。第一个文件夹用于使脚本根据新字体正确编码，第二个用于使翻译游戏代码中的字符串的 DLL 知道新的编码。

请务必在执行其他操作之前完成这些文件传输。

# 重建 data_ys2.na 归档以将新字体插入游戏

要重新插入你的新字体文件，请在 data 文件夹中替换旧的文件，然后导航到 bin/ysext 并运行 `2 - insert_files.bat`。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/679f5d51-0dec-4639-88dd-399d69e53853" width="500" height=auto>
</p>

它应生成新的 .na/.ni 文件：将其替换 `Ys II/release` 中的原始文件。

# 处理 DLL：在 exe 文件中翻译新字符串

现在，让我们处理 DLL。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/20610d9c-51d4-42d9-9d2c-84c87bd9ffc9" width="500" height=auto>
</p>

导航到 `ExeTranslateDLL/translation/` 并打开 `strings.csv`。目前有一行，`"NEW GAME","test",0,"","shift-jis_custom"`。将 test 更改为其他内容，可以更改 NEW GAME 的翻译。
通过按照此模型添加新行：`"<ENGLISH>","<TRANSLATION>",0,"","shift-jis_custom"`，你应该可以翻译 .exe 文件中的其他字符串。

当 .csv 文件完成后，将整个 `ExeTranslateDLL` 文件夹复制到游戏文件夹的根目录（在 Ys II 内），使 `dinput8.dll` 位于 `ys2_plus.exe` 旁边。

# 编辑脚本

对于脚本文件，我们进入 `bin/YsIIScenaTool`。首先需要提取脚本，为此只需将 `ys2_libre.ys2` 拖到工具 exe 上：

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/0f9507fe-0c74-432a-9a63-74f8a2426f93" width="500" height=auto>
</p> 

它将生成一个名为 `to_translate.csv` 的文件。用 OpenOffice Calc 打开它。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/289eb4ca-3bf5-4ecb-82d5-08d6b9e36671" width="500" height=auto>
</p> 

**警告：第一次提取脚本时，文档将编码为 SHIFT-JIS！！** 用 Open Office 打开它时必须选择 SHIFT-JIS **仅第一次**。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/f3b935fa-19f3-4968-b8cb-f54e84823213" width="500" height=auto>
</p> 

打开后，你可以在第二列中阅读整个脚本。你可以在第三列中相应的单元格旁边添加你的翻译。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/c23f33f0-9bf8-4070-acac-9973d41ad8eb" width="250" height=auto>
</p> 

最后，当所有更改完成后，选择“另存为”，在继续之前，请确保

勾选“编辑筛选器设置”：

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/00e13747-fdfa-471b-a4c7-7a1f29903fa5" width="500" height=auto>
</p> 

然后，**非常重要**，应用如下设置：

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/c4f9f293-b34b-4240-8179-71e3b460decb" width="500" height=auto>
</p> 

一旦文档保存，你的 CSV 就准备好被工具处理并重新插入 .ys2 文件。
为此，只需运行 `reinsert.bat` 文件。（如果需要，请编辑此 .bat 文件以相应更改文件路径）。

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/8def9a6b-1896-4044-b174-974177073812" width="500" height=auto>
</p> 

它将生成一个新的 ys2_libre.ys2 文件，需要将其放入 `Ys II/release` 中，替换旧文件。
这样，你就可以启动游戏了。

# 启动游戏

其实还有最后一件事：运行游戏时，会弹出一个窗口告诉你翻译已更新：
<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/0c127508-0acf-47d3-a965-8d63fb92733e" width="500" height=auto>
</p> 
这只会在你运行游戏时没有 `Ys II/translation/ys2_plus.csv` 时发生，因为 DLL 将生成此文件以节省下次启动的时间。确实，找到 DLL 需要翻译的所有字符串需要时间。无论如何，如果需要为 .exe 中的新字符串添加新翻译，只需删除 `Ys II/translation/ys2_plus.csv`，在 strings.csv 中添加你的新翻译，然后重新启动游戏以重新生成 `Ys II/translation/ys2_plus.csv`。

第二次运行游戏时，它应立即加载，TADA！

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/945d7165-2f52-4526-bf91-e42dff099098" width="500" height=auto>
</p>  

你的 .exe 字符串应该已翻译。

你也可以验证脚本是否正确更改：
<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/cd69517c-1169-4df1-ac57-2aa876c3f84b" width="500" height=auto>
</p> 
请注意，角色的名字不会被翻译，除非你离开该区域并再次见到他们。

# 更多信息

截至目前，Ys II Chronicles 从未有过粉丝翻译，可能有几个部分缺失（特别是图像）。我不确定是否会处理它们。如果你在使用 YCTT 时遇到问题，请告诉我，我可能会提供帮助。你也可以联系其他翻译游戏的团队，寻求他们的帮助。

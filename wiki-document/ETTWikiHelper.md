标签翻译辅助工具
==================
## 缩略图工具
去到处找能在E站看的图还是很困难的一件工作，此脚本工具可以快速将E站作品缩略图复制为Wiki使用的格式。  
[安装脚本](https://sleazyfork.org/scripts/31743)

画廊内点击 `Large` 开启**大图模式**  
![打开大图模式](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-Thumbnail-OpenLargeThumbnail.png)

点击按钮自动将对应的站点格式复制到剪贴板。（里站、表站、手机版）  
* 点击“纯”，即可直接复制得 `图片网址`  
获得单纯图片网址
* 点击“图”，即可直接复制得 `![图](图片网址)`  
获得MD图片格式
* 点击“隐”，即可直接复制得 `![图](# "图片网址")`  
获得隐藏的MD图片格式
* 点击“限”，即可直接复制得 `![图](## "图片网址")`  
获得R18G限制级的MD图片格式

![预览](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-Thumbnail-Preview.png)

## 标签编辑工具
可将标签区域浮动和半透明，方便查阅底部图片的同时添加标签。  
配合[[E绅士翻译注射器(EhTagSyringe)|EhTagSyringe]]（v1.3.8以上）使用时，还可以搜索多个标签后一次性提交。  
[安装脚本](https://sleazyfork.org/scripts/381766)

默认情况下并不会浮动，点击浮动按钮即可开启浮动窗口  
![打开浮动](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-OpenFloat.png)

标题栏内的滑柄可以控制浮动窗体透明度。  
![预览](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-Preview.png)

原始的标签输入框一次只能搜索一个标签，每次都要等待新增标签提交成功后才能搜索下一个标签，比较花时间。  
可以在本工具添加的搜索框内进行搜索添加到原始输入框，方便一次提交多个标签。
1. 输入文字搜索标签，点击对应标签，会得到标签值  
![增加标签1](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-Add1.png)![增加标签2](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-Add2.png)
1. 按回车可将该标签增加到原始输入框，并会给出该标签提示。  
![增加标签3](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-Add3.png)
1. 搜索标签并回车将会自动附加到原始输入框，最后手动点击一次“Tag”按钮即可提交所有标签。  
![增加标签4](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-Add4.png)  
1. 不支持搜索翻译数据库内不存在的标签，需要添加未收录标签请直接在原始输入框输入。

v1.2.0版本的新功能：
* 支持简单猜测中文
  1. 输入含有的中文  
![猜测增加标签1](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-GuessAdd1.png)
  1. 回车后会自动填入第一个包含输入文字的标签  
![猜测增加标签2](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-GuessAdd2.png)
* 支持记录窗体位置与透明度，如果窗体因为特殊情况消失不见了，可以从菜单重置窗体。  
![重置窗体](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-Reset.png)

v1.3.0版本的新功能：
* 自动缩短标签命名空间，以最短形式插入。由于原始标签输入框限定一次最多提交200字符，因此使用短名可以一次提交更多标签。  
![原始完整标签](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-ShortTag1.png)
![缩短为短标签](https://raw.githubusercontent.com/wiki/Mapaler/EhTagTranslator/wiki-document/images/ETTWikiHelper-TagEditer-ShortTag2.png)
* 当标签搜索框为空时按下回车，会自动提交原始标签输入框。
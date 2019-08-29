# 已迁移
该项目及翻译数据库已迁移到 GitHub 组织 [EhTagTranslation](https://github.com/EhTagTranslation)。本项目及 Wiki 即日起停止更新。

需要安装新的翻译工具，请移步 [EhTagTranslation/EhSyringe](https://github.com/EhTagTranslation/EhSyringe)；想要提供或使用新的翻译，请移步 [EhTagTranslation/Database](https://github.com/EhTagTranslation/Database)。

本脚本仍然可用，若仍需使用本脚本，请参考下方说明，在**新数据库页面**更新数据。
# E 绅士翻译注射器💉
> 该项目已停止更新，需保持最新功能请使用 [EhSyringe](https://github.com/EhTagTranslation/EhSyringe) 代替。

将 E 绅士标签翻译成中文，**并注入到E站体内**

EhTagSyringe 是 EhTagTranslator 主项目下走功能全面、开箱即用路线的子项目。

按照 EhTagTranslator 思路，重新编写并内置样式注入器,并增加一些方便的功能

> H 是人类的第一生产力

## 功能特性 和 TODO list
* [x] 解析wiki数据
* [x] 翻译更新检测
* [x] 汉化 E 站标签
* [x] 汉化 E 站 UI （部分，未全部完成）
* [x] 点击标签，下方显示相关站外链接，如作者 pixiv 首页
* [x] 搜索提示，输入中文提示英文标签
* [x] 种子下载助手
    * [x] 直接复制磁力链
    * [x] 小米路由器（默认关闭）
    * [ ] Aria2
* [ ] 普通打包下载助手
    * [ ] 复制链接按钮
    * [ ] 小米路由器
    * [ ] Aria2

## 安装方法
1. 用户脚本扩展，用于安装 EhTagSyringe。
   * ![](https://www.mozilla.org/media/img/firefox/favicon.e6bb0e59df3d.ico)FireFox 56 及以前安装[![](https://addons.cdn.mozilla.net/user-media/addon_icons/0/748-32.png)GreaseMonkey 3.17 版本](https://addons.mozilla.org/zh-CN/firefox/addon/greasemonkey/versions/)，或 [Tampermonkey](https://addons.mozilla.org/zh-CN/firefox/addon/tampermonkey/) 扩展。
   * ![](https://www.mozilla.org/media/img/firefox/favicon.e6bb0e59df3d.ico)FireFox 57以后安装[![](https://addons.cdn.mozilla.net/user-media/addon_icons/683/683490-32.png)Tampermonkey](https://addons.mozilla.org/zh-CN/firefox/addon/tampermonkey/)或[![](https://addons.cdn.mozilla.net/user-media/addon_icons/797/797378-32.png?modified=1544441084)Violentmonkey](https://addons.mozilla.org/zh-CN/firefox/addon/violentmonkey/) 扩展，Violentmonkey需在Violentmonkey设置中将`Default injection mode`设为`auto`。 未对 GreaseMonkey 4.x 进行测试。  
   * ![](http://www.chromium.org/_/rsrc/1438879449147/config/customLogo.gif)Chromium 系安装[![](https://addons.cdn.mozilla.net/user-media/addon_icons/683/683490-32.png?modified=1510244421)Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=zh-CN) 扩展。  
   > 注：浏览器原生及Violentmonkey（<2.10.0) 等其他扩展不支持跨域访问插件，如果发生问题建议换成 Tampermonkey 扩展试试。
1. 安装 EhTagSyringe
   * [访问 SleazyFork 来安装 "EhTagSyringe" 脚本](https://sleazyfork.org/scripts/33136)
1. 获取/更新翻译数据
   * 在[**新数据库页面**](https://github.com/EhTagTranslation/Database)点击顶部操作菜单（没有找到请刷新页面）  
     ![image](https://user-images.githubusercontent.com/5716100/30308161-1f7c0022-9749-11e7-9702-7f607254d158.png)
   * 选择“生成 CSS”
   * 等待获取完毕
   * 点击“注入到 E 站页面”
1. 打开 E 站
   * 享受
1. 发现没有翻译的标签想贡献一下？ 
   * [[分享翻译|Home]]






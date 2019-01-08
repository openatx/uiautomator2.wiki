[AppetizerIO](https://www.appetizer.io) 提供了对uiautomator2的集成，可以图形化管理ATX设备，包括检查是否正常init，起停atx-agent，抓取atx-agent.log文件，还有所见即所得的u2/Appium脚本编辑器（类似inspector）
* 设备管理中 **检查驱动文件** 可以检查设备是否正常 `python -m uiautomator2 init` 或者 [手工init](https://github.com/openatx/uiautomator2/wiki/Manual-Init)
* 设备管理中 **启动驱动**，**停止驱动**，**检查驱动运行状态**，可以起停atx-agent，并且检测agent的版本
* 设备管理中 **查看atx-agent.log**，可以从设备拉取atx-agent.log文件，用来调试atx-agent的状态还有bug
* 正在开发包括 安装驱动和升级驱动的功能 **点击下图看视频**

[![Appetizer设备管理ATX集成](https://www.appetizer.io/images/atxcontrol.png)](https://www.appetizer.io/videos/ATX%20control.mp4)
* APP测试->脚本助手，点击一个已经init好ATX驱动的设备，调出脚本助手，左边是同步的设备界面，单击选择控件，右边上方是可插入各种代码（有些对控件的操作是需要先选择控件），下方是产生的最终代码（uiautomator2和Appium）。同时，在左边设备见面上双击会自动智能产生单击代码（控件选择器优先content-desc > id > text > xpath，自动适配） **点击下图看视频**
[![Appetizer所见即所得u2脚本编辑器](https://www.appetizer.io/images/inspector.png)](https://www.appetizer.io/videos/inspector.mp4)
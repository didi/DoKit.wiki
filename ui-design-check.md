# DoKit 设计稿还原度检测工具


## 背景介绍
UI界面开发是移动端开发重要的一环，也是非常耗时的一个环节，而在日趋精细化、复杂化及多样化的UI设计面前，如何高效的把控还原度，让设计稿无损耗的落地到用户手机，成了设计和开发团队的焦点。让机器学会设计语言，用机器解放双手，研磨出一套覆盖UI设计、UI标注、UI开发、UI调试、UI验收全流程的工具，让整条流程规范化、自动化，提升了整体的UI还原度和UI设计开发效率。

## 功能要求
移动端开发在完成UI开发后，可以通过还原度检测工具， 将UI界面与设计师的设计稿进行现场比对，直观标出差异点，包括颜色，尺寸，间距等差异，并生成相应的报表，帮助设计师快速定位差异，让开发同学在提交UI验收前也能尽可能发现UI上的问题，并进行纠正。大致效果如图所示：
![UI比对](https://mmbiz.qpic.cn/sz_mmbiz_png/EKs3bvt0w0JBiaFGDAjDlpr1lGuCqpMicvribvXsctJqI3ibNhDfqQLWm9KI1MXdbZibibHZI6dqIlN5M7xqLCD4CexA/640?wx_fmt=png&wxfrom=5&wx_lazy=1&wx_co=1)

## 技术要求
* OpenCV-for-java
* 移动端开发技术
* 图像比对算法

## 参考资料
* https://opencv-java-tutorials.readthedocs.io/en/latest/index.html
* https://mp.weixin.qq.com/s/wpI-NwvDLubj5ee2shCFDQ
* https://blog.csdn.net/qq_27378951/article/details/101543122
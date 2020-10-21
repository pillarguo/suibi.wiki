某天突然发现我用administrator用户无法操作u盘了。无法删除u盘的的内容，也无法复制文件到u盘。

解决方案：
1、start(开始)--》输入“gpedit.msc”--》回车


2、computer configuration(计算机配置)--》administative templates(管理模板)--》System (系统)--》removable starage access(可移动存储访问)

3、找到两个“All removable storage(所有可移动存储)”，点击打开后，选择“Disabled”（禁用）。还有3个"removable disks"(可移动磁盘)，也是选择“Disabled”（禁用）。

![](https://github.com/pillarguo/suibi/blob/main/Capture.PNG)
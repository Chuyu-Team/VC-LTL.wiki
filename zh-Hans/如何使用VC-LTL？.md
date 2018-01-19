VC-LTL的配置以及使用并不复杂，我事先已经将设置都集成在了`Shared.props`中。因此哪怕是刚入门不久C/C++新人也能很愉快的进行开发工作。下面我们进入正题吧。

***

# 1. 使用VC-LTL编译代码
## 1.1. 配置VC-LTL路径
配置路径是为了让`Shared.props`能知道VC-LTL现在在哪里。你可以在1.1.1以及1.1.2中任意选择一种方式。

### 1.1.1. 通过注册表共享VC-LTL
> 如果你有多个不同位置的工程需要使用VC-LTL，那么优先推荐使用此方式。

假如，你将VC-LTL下载至`D:\Src\VC-LTL`（具体位置无任何要求），双击 `D:\Src\VC-LT\Install.cmd` 即可。

然后呢？没有然后了，就单纯双击即可脚本自己会在 `HKCU\Code\VC-LTL` 创建注册表。

### 1.1.2. 通过目录独享VC-LTL
> 此方案不利于源代码共享，我们优先推荐你使用 1.1.1 中描述的方式。

假如，你的Sln文件在 `D:\MySln\MySln.sln`，这时你需要把VC-LTL放在 `D:\VC-LTL` 或者 `D:\MySln\VC-LTL`。

也就是说，使用此方式。你必须把VC-LTL放在Solution的根目录或者Solution的父目录。

## 1.2. 配置工程设置
### 1.2.1 添加Shared.props属性表
将属性表 `Shared.props` 复制到你的工程目录，你可以打开属性管理器（视图 - 属性管理器），然后Release配置上右键 `添加现有属性表` ，然后选择 `Shared.props` 即可。

如下图所示：
![AddShared](https://raw.githubusercontent.com/wiki/Chuyu-Team/VC-LTL/zh-Hans/image/AddShared.png)

### 1.2.2 配置工程属性（仅Release）
* 常规 - 【Windows SDK版本】调整为【8.1/10.0.10240.0/10.0.15063.0/10.0.16299.0（推荐）】（从中选择任意SDK版本，但是尽量不要选择15063，因为在不久会删除15063 SDK 支持）
* C/C++ - 代码生成 -【运行库】调整为【多线程DLL/MD】

如下图所示：
![ConfigurationProject](https://raw.githubusercontent.com/wiki/Chuyu-Team/VC-LTL/zh-Hans/image/ConfigurationProject.png)

> 如果需要支持XP，请在平台工具集中，切换到Windows XP，或者修改 `Shared.props` 启用 `<SupportWinXP>true</SupportWinXP>` 即可。

## 1.3. 编译程序（仅Release）
现在是不是体积就小了很多。如果你编译不通过，咋们可以一起研究研究，共同改进VC-LTL。

![AppBuildByVC-LTL](https://raw.githubusercontent.com/wiki/Chuyu-Team/VC-LTL/image/AppWithLTL.png)

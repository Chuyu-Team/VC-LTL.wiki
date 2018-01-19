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
过程也容易，将 `VC-LTL\Shared.props` 复制到你的工程中，并且添加即可。如下图所示：

![AddShared](https://raw.githubusercontent.com/wiki/Chuyu-Team/VC-LTL/zh-Hans/image/AddShared.png)

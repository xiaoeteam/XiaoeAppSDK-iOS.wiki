## 1. 接入要求

- iOS 8.0 或更高
- Xcode 9.0 或更高版本（建议使用最新版本）

## 2. 接入流程

### 2.1 引入 framework

推荐使用 CocoaPods 导入 framework。如有特殊需求，也可以手动导入。

#### 2.1.1 CococaPods 导入

在你的 Podfile 文件中加入一行：pod 'XEShopSDK'

运行 pod install

#### 2.1.2 手动导入

XEShopSDK.framework 加入到工程
将对应的 framework 添加到 Embedded Binaries 中

![](http://doc.xiaoeknow.com/Public/Uploads/2019-11-01/5dbbdff65a7c7.png)


### 2.2 配置 Info.plist 中的权限

- 设置 Photo Privacy (用户更改头像)

![](http://doc.xiaoeknow.com/Public/Uploads/2019-11-01/5dbbe00de8620.png)

- 设置 Schemes (付款需要用户打开微信)

![](http://doc.xiaoeknow.com/Public/Uploads/2019-11-01/5dbbe02c23063.png)


### 2.3 配置 app scheme（微信支付完成后跳转回App）

![](http://doc.xiaoeknow.com/Public/Uploads/2019-11-01/5dbbe03b2aed7.png)

然后通过 XEConfig 将 scheme 传递给 SDK。

⚠️只有配置了 Scheme, 并正确调用 SDK 的对应方法，微信支付完成后才能正确跳转回到你的 app 中。
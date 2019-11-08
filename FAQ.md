# 常见问题

### 1. iOS 使用 SDK 时，出现支付后不能返回 APP

请参考接入指南，配置 app scheme.

### 2. iOS点击去支付无法跳转到对应客户端微信
首先确认用户设备是否安装相应客户端，其次确认 shouldStartLoadWithRequest 里是否拦截微信的 scheme，最后确认工程是否加了微信 scheme 白名单。

### 3. pod 搜索不到最新的 SDK 呀？
那是因为你的电脑本机的 pod repo 没有更新。运行 pod repo update 即可。

### 4. 点击分享按钮没有弹出分享。
点击分享按钮后，SDK 会将页面相关信息返回到应用中。应用开发者需要自行实现分享的 UI。 监听一下消息即可获取分享相关信息：


```Objective-C
- (void)webView:(id<XEWebView>)webView didReceiveNotice:(XENotice *)notice
{
    switch (notice.type) {
        case XENoticeTypeShare: // 收到分享的回调数据
        {
            NSLog(@"分享数据：%@", notice.response);
            break;
        }
}
```

### 5. 分享回调没有图片等数据？

需在B端后台开通配置
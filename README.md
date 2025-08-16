# Sing-box 配置文件

这是一个用于网络流量分流的Sing-box配置文件，支持智能分流和代理功能。

## 功能特性

- **智能分流**: 中国网站直连，国外网站走代理
- **多协议支持**: 支持Hysteria2等现代代理协议
- **DNS优化**: 多DNS服务器，支持DoH/DoT
- **规则管理**: 支持地理位置规则和自定义域名规则

## 直连应用

### 金融交易
- OKX (okx.com)
- Binance (binance.com)

### 短视频平台
- 抖音 (douyin.com)
- 快手 (kuaishou.com)

### 社交通讯
- 微信 (wechat.com)
- QQ (qq.com)

### 娱乐音乐
- 福域 (fuyu.com)
- 酷狗 (kugou.com)
- QQ音乐 (qqmusic.com)

### 生活服务
- 美团 (meituan.com)

### 汽车服务
- 福特派互联 (ford.com, fordpass.com)

## 配置说明

- **端口3065**: 直连模式
- **端口3066**: 代理模式
- **端口3067**: 规则模式

## 使用方法

1. 将配置文件放入Sing-box配置目录
2. 重启Sing-box服务
3. 根据需要选择对应的端口

## 注意事项

- 请根据实际情况修改代理服务器信息
- 定期更新地理位置规则集
- 确保DNS服务器配置正确

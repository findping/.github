# FindPing · 全球 VPS 测速与三网延迟监控

**[官网测速](https://www.findping.com/)**　·　[节点列表](https://www.findping.com/nodes)　·　[使用指南](https://github.com/findping/findping-guide)　·　[讨论与反馈](https://github.com/findping/community/discussions)

用家庭宽带和手机流量访问同一个机房，延迟可能相差很大。FindPing 帮你从自己的网络出发，比较全球 VPS 机房，再结合中国电信、中国联通和中国移动的历史延迟，挑出在你常用时段表现稳定的节点。

## 怎样选机房

1. **先测当前网络。** 打开[官网](https://www.findping.com/)，点击「从你的网络出发」，记下延迟较低的几个节点。IPv4 和 IPv6 可以分开测。
2. **再查晚高峰。** 在[节点列表](https://www.findping.com/nodes)按城市、厂商或节点编号查找机房，打开详情，对照自己所用运营商的 Ping 和 TCP 延迟曲线。
3. **按用途复测。** 远程开发时，重点看连续几次测试的延迟波动和超时。经常传大文件时，在支持带宽测试的节点上分别比较上传和下载速度。

想了解为什么浏览器测速和三网曲线会有差异？查看[测量方法](https://www.findping.com/about)和[机房对比示例](https://github.com/findping/findping-guide#怎样在两个机房之间选择)。

## FindPing in English

[FindPing](https://www.findping.com/en) lets you compare VPS locations from your browser. Check how latency changes during peak hours across China Telecom, China Unicom and China Mobile. On supported nodes, you can also trace the return route and test upload and download speeds.

[Browse VPS nodes](https://www.findping.com/en/nodes) · [Read the English guide](https://github.com/findping/findping-guide/blob/main/README.en.md)

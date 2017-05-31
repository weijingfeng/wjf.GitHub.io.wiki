Http 是应用层协议。 通过TCP 实现可靠的数据传输。交互步骤：1.客户端执行网络请求，从URL中解析服务器的主机名；2.将服务器的主机名转换成IP地址；3.解析端口号；4.建立TCP连接；5.发送HTTP请求；6.返回响应报文；7.获取报文；8.解析报文
Http 常见的请求方式，get post delete put head trace option

http 请求报文 由 请求行，请求头，请求数据，空行

http 响应报文  由 状态行，消息报头，响应正文。

android 网络请求  httpclient 2.2 之前。   httpUrlConnection 2.3之后  优先选择。  体积小，压缩和缓存机制有效的节省流量   
                 android 6.0以后 移除了httpClient.
如果自定义网络框架的话， 需要做的是1：封装请求  2：消息队列，用来维护请求列表    3 ：执行请求    4 ： response 响应结果返回给UI线程。

https 是在http请求的基础上增加了ssl协议。每次请求响应都附带协议。保证安全性。
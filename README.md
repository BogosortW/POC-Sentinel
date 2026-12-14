# POC-Sentinel
POC Sentinel 是一个 Burp Suite 主动 POC 检测扩展。它以 Proxy、Repeater、Intruder 中已经产生或正在产生的 HTTP 流量为基准，读取外部 YAML POC，构造额外的探测请求，匹配响应后把结果展示在扩展内，并可按设置写入 Burp Scanner / Site map。

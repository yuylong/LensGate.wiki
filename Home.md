# LensGate Wiki

LensGate 是一个用 Go 实现的 AI 流量观察网关 Demo：通过显式正向代理截获 HTTP/HTTPS 流量，识别 OpenAI 兼容调用，解析请求/响应与 SSE 流，命中规则后产生告警。

代码与部署方式见 [README](https://github.com/yuylong/LensGate#readme)。

## 文档

| 文档 | 内容 |
| --- | --- |
| [PC端AI流量安全分析Demo架构设计（Go实现）](PC%E7%AB%AFAI%E6%B5%81%E9%87%8F%E5%AE%89%E5%85%A8%E5%88%86%E6%9E%90Demo%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1%EF%BC%88Go%E5%AE%9E%E7%8E%B0%EF%BC%89) | 已落地实现的架构说明：接入层、协议识别、检测引擎、存储与推送 |
| [PC端AI流量安全分析Demo规划（正向代理与OpenAI）](PC%E7%AB%AFAI%E6%B5%81%E9%87%8F%E5%AE%89%E5%85%A8%E5%88%86%E6%9E%90Demo%E8%A7%84%E5%88%92%EF%BC%88%E6%AD%A3%E5%90%91%E4%BB%A3%E7%90%86%E4%B8%8EOpenAI%EF%BC%89) | Demo 的目标、范围与技术选型规划 |
| [AI Agent安全网关产品分析（SMB视角）](AI%20Agent%E5%AE%89%E5%85%A8%E7%BD%91%E5%85%B3%E4%BA%A7%E5%93%81%E5%88%86%E6%9E%90%EF%BC%88SMB%E8%A7%86%E8%A7%92%EF%BC%89) | 面向中小企业的产品与市场分析 |

## 快速开始

```powershell
git clone https://github.com/yuylong/LensGate.git
cd LensGate
go run ./cmd/mock-openai
go run ./cmd/lensgate -insecure-upstream
go run ./cmd/demo-client -scenario all
```

控制台：`http://127.0.0.1:8081`

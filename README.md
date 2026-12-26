# Qwen Chat CN V2

非官方中文聊天增强版，基于 [Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B) 微调并转换为 GGUF，适合支持该模型架构的本地推理客户端。

## 下载

前往 [GitHub Releases](https://github.com/skyluo156-ship-it/qwen-chat-cn/releases) 下载 `Qwen3.5-0.8B-Chat-CN-v2.gguf`（517,294,496 字节）。

SHA-256: `ec959a10516123ee8b917b6b0f03ddec0a99442e335e7d22a72f4f0ce0829722`

## 安卓使用

支持 Qwen3.5 的 GGUF 客户端（如兼容版本的 PocketPal AI）导入本地文件，推荐上下文 4096、温度 0.4、关闭思考模式、使用内置聊天模板。尚未在安卓真机验证。

## 测试与限制

24 组多轮追问小样本测试：旧 0.5B 版 10/24，原版 1.5B 14/24，0.8B V2 16/24。底模加前文回顾的对照组同样为 16/24，故不能证明微调自身的额外提升。仍可能记错修改过的时间或地点；不支持跨会话永久记忆。

## 许可与来源

原模型：Qwen Team / Alibaba Cloud，Apache-2.0；本版本为非官方衍生版本，修改包括聊天微调、前文回顾模板和 GGUF 转换。保留原模型许可与归属；见 [上游许可证](https://huggingface.co/Qwen/Qwen3.5-0.8B/blob/main/LICENSE) 和本仓库 LICENSE。

# 实验四：通用 RAG 知识库问答系统

本科生课程实验参考代码。先进行本地 Conan 向量检索，再调用一次大语言模型 API 生成回答。

## 下载并运行

1. [下载完整实验包 RAG-Lab04.zip](https://github.com/mfoflife/rag-course-lab04/releases/latest/download/RAG-Lab04.zip)（约 346 MB）。
2. 解压，保留并列的 `environment` 和 `lab04_rag` 目录。
3. 首次运行 `environment/deploy_lab04.cmd` 部署离线 Python 环境。
4. 编辑 `lab04_rag/config.ini`，填写自己的 API 密钥。官方地址与模型名称已预设。
5. 双击 `lab04_rag/start.bat`，访问 http://127.0.0.1:8004/。

压缩包包含 Python 源码、网页、知识库资料、Conan 模型及离线环境。源码说明见包内 `CODE_GUIDE.md`。

ZIP SHA-256: `d7b65df3bab51a9c0eaa751630bb76f2a55f7c1f184c30ace4d608ed9c2ce779`

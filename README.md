# 扫地机器人智能客服系统 🤖

## 🌟 项目简介

该项目是基于大语言模型构建的专属客服方案，核心聚焦扫地机器人场景（可灵活适配其他场景），融合多工具智能体、RAG 检索增强、流式对话等核心能力，能高效解答用户各类咨询，为扫地机器人用户提供专业、便捷、智能的交互体验。

## 🚀 核心功能

### 1\. 多工具集成，能力全面

系统内置丰富工具模块，覆盖**天气查询**、**用户信息获取**、**外部数据检索**等能力，可实时调取各类信息，让客服回答更精准、更贴合实际场景。

### 2\. RAG 检索增强，问答更精准

基于向量数据库搭建专属知识库，支持 PDF、TXT 等多格式文档导入，通过检索增强生成技术，精准匹配用户问题与知识库内容，告别模糊回答。

### 3\. 流式对话界面，交互更流畅

基于 Streamlit 搭建实时聊天界面，支持流式输出回复，对话体验自然流畅，媲美真人客服沟通效果。

## 📁 系统架构

```bash
├── agent/                       # 智能体核心模块
│   ├── react_agent.py           # ReAct智能体核心逻辑
│   ├── tools/                   # 各类工具函数集合
│   └── middleware.py            # 中间件管理机制
├── config/                      # 全局配置目录
│   ├── agent.yml                # 智能体行为配置
│   ├── chroma.yml               # 向量数据库配置
│   ├── prompts.yml              # 场景化提示词配置
│   └── rag.yml                  # RAG检索策略配置
├── data/                        # 知识库文档存储
├── logs/                        # 系统运行日志
├── model/                       # 模型管理层
│   └── factory.py               # 模型工厂（灵活切换不同大模型）
├── rag/                         # RAG检索模块
│   ├── rag_service.py           # 检索服务核心逻辑
│   └── vector_store.py          # 向量存储管理
├── utils/                       # 通用工具函数
│   ├── config_handler.py        # 配置文件加载
│   ├── file_handler.py          # 文件解析与处理
│   ├── logger_handler.py        # 日志记录与管理
│   ├── path_tool.py             # 路径处理工具
│   └── prompt_loader.py         # 提示词加载与管理
└── app.py                       # Streamlit应用启动入口
```

## 🛠️ 快速开始

### 环境要求

- 基础 Python 环境（推荐 3\.8\+）

- 阿里云百炼模型 API 密钥（也可适配其他大模型 API）

### 安装步骤

1. **克隆项目**

```bash
git clone [本项目地址]
```

2. **安装依赖**

```bash
pip install -r requirements.txt
```

3. **配置环境变量**

```bash
export DASHSCOPE_API_KEY="your-api-key"  # 替换为你的阿里云API密钥
```

4. **配置 YAML 文件**
在`config`目录下完善以下配置文件（根据实际需求调整）：

- `agent\.yml`：智能体行为参数

- `chroma\.yml`：向量数据库连接信息

- `prompts\.yml`：各场景提示词

- `rag\.yml`：检索策略配置

5. **启动应用**

```bash
streamlit run app.py
```

## ⚙️ 配置说明

系统所有核心配置均通过 YAML 文件管理，简单易上手：

|配置文件|作用说明|
|---|---|
|`config/agent\.yml`|智能体触发条件、工具调用规则|
|`config/chroma\.yml`|向量数据库地址、索引配置|
|`config/prompts\.yml`|不同场景（咨询 / 报告）提示词|
|`config/rag\.yml`|检索阈值、知识库范围配置|

## 📌 免责声明

本项目仅用于学习与交流目的，请勿用于商业用途。

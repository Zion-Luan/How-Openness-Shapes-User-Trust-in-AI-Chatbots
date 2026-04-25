# Code Wiki: AI Assistant Openness Similarity & User Trust Research

## 1. 项目概览 (Project Overview)
本项目旨在通过实验方法研究**用户与AI在“开放性（Openness）”人格特质上的相似度是否会带来更高水平的信任**。项目通过调用阿里云 DashScope 的 Qwen（通义千问）模型，构建三种具有不同“开放性”水平（高、中、低）的 AI 助手。用户将通过统一的 7 个对话任务与这些 AI 进行互动，并在每次互动后填写 Jian et al. (2000) 的信任问卷，以量化不同人格风格对用户感知信任的影响。

> **说明**：当前仓库仅包含实验设计说明 (`README.md`)。本 Wiki 基于实验设计文档生成了系统的架构与实现规范，供后续研发落地参考。

---

## 2. 项目整体架构 (Overall Architecture)
为了满足本实验的调研需求，建议采用**前后端分离**架构，结合外部大模型 API：

- **前端层 (Frontend)**：
  - **用户引入与测评 (Onboarding & Test)**：采集用户基础信息并进行大五人格测评（Big Five Test），筛选合格的受试者。
  - **对话交互 (Chat Interface)**：提供与 AI 的自然流式对话界面（支持 Markdown、打字机效果等），并呈现 7 个固定实验任务（Q1-Q7）。
  - **问卷调查 (Questionnaire)**：在每次与不同 AI 的交互结束后，弹出 Jian et al. (2000) 信任量表。
- **后端层 (Backend)**：
  - **会话管理 (Session Management)**：管理用户状态（测评状态、当前交互的 AI 类型：高/中/低开放性、对话上下文）。
  - **LLM 网关 (LLM Gateway)**：封装对阿里云 DashScope Qwen API 的调用。将系统提示词（System Prompts）与温度值（Temperature）动态注入，实现开放性水平的控制。
  - **数据持久化 (Data Storage)**：保存用户的测试结果、聊天记录（Conversation History）、信任问卷得分，以供后续统计分析。
- **外部服务 (External Services)**：
  - **Alibaba Cloud DashScope (Qwen API)**：大语言模型推理服务。

---

## 3. 主要模块职责 (Main Module Responsibilities)

### 3.1 用户与实验管理模块 (User & Experiment Module)
- **职责**：管理受试者的生命周期。引导用户完成大五人格问卷，计算得分，剔除在责任心、外向性、宜人性、神经质四个维度得分极端的样本，确保控制变量（固定在 0.5 左右）。
- **流程控制**：控制用户分别与“高开放性”、“中开放性”、“低开放性” AI 交互的顺序（建议采用随机平衡顺序，消除顺序效应）。

### 3.2 大模型交互模块 (LLM Integration Module)
- **职责**：负责与 Qwen API 的安全通信。
- **核心功能**：
  - **Prompt 注入**：针对高（0.9）、中（0.5）、低（0.1）开放性构造不同的 System Prompt。
  - **上下文管理 (Context Memory)**：维护 `conversation_history`，保障对话连贯。
  - **流式响应 (Streaming)**：通过 SSE (Server-Sent Events) 等方式将回答实时返回前端。

### 3.3 问卷评估模块 (Evaluation Module)
- **职责**：在每次对话实验（7个问题）结束后，及时收集受试者的反馈。
- **核心功能**：呈现信任问卷量表，将结果持久化并与具体的 AI 助手（开放性水平）绑定。

### 3.4 数据统计分析模块 (Data Analysis Module)
- **职责**：提供导出功能或自动化分析脚本，支持计算用户开放性得分与 AI 开放性水平差值，分析其对信任得分的影响。

---

## 4. 关键类与函数说明 (Key Classes & Functions Design)

*(注：以下为基于 README 提炼出的核心代码设计草案)*

### 4.1 `ExperimentManager` (实验管理器)
管理整个实验流程状态，控制不同人格 AI 的切换。
- `assign_ai_sequence(user_id)`: 为特定用户分配与三种 AI 交谈的随机顺序（例如：低 -> 高 -> 中）。
- `check_user_eligibility(user_traits)`: 验证用户的大五人格测试结果是否符合受试要求（控制变量维度是否接近 0.5）。

### 4.2 `QwenAgent` (Qwen 大模型代理类)
封装对 DashScope API 的调用。
- `__init__(self, openness_level)`: 初始化 AI 助手，`openness_level` 参数接收 `"high"`, `"medium"`, 或 `"low"`，并在内部映射到预设的 System Prompt 和 Temperature。
- `generate_system_prompt(self)`: 根据当前的 `openness_level`，生成用于控制 AI 风格的系统提示词。确保其他四项特质保持在 0.5。
- `chat_stream(self, user_input, conversation_history)`: 调用 DashScope API，传入历史对话上下文，并返回流式生成器（Stream Generator）。

### 4.3 `QuestionnaireService` (问卷服务)
处理问卷分数的计算与存储。
- `submit_big_five_test(user_id, answers)`: 提交并计算大五人格测试分数。
- `submit_trust_questionnaire(user_id, ai_level, answers)`: 提交针对特定 AI（如高开放性 AI）的 Jian et al. (2000) 信任量表结果。

### 4.4 核心路由函数 (API Endpoints)
- `POST /api/chat/send`: 接收用户针对 7 个固定任务的输入，调用 `QwenAgent.chat_stream()` 返回响应。
- `GET /api/experiment/tasks`: 获取当前应执行的固定任务（Q1: 推荐书籍 -> Q7: 团队合作价值观）。

---

## 5. 依赖关系 (Dependencies)

在项目进入开发阶段时，建议包含以下技术栈和依赖库：

### 5.1 后端 (Backend)
- **Python 3.9+**：主要开发语言。
- **FastAPI / Flask**：用于构建 RESTful API 和处理 SSE 流式传输。
- **dashscope**：阿里云官方 SDK，用于调用 Qwen API。
- **SQLAlchemy / SQLite**：用于轻量级本地数据库管理，存储用户测试和对话数据。
- **pandas, scipy**：后续处理实验数据、分析显著性、计算相关性的数据科学库。

### 5.2 前端 (Frontend)
- **React / Vue.js**：构建用户界面。
- **axios / fetch**：用于前后端通信。
- **markdown-it / react-markdown**：渲染 AI 生成的文本及格式。

---

## 6. 项目运行方式 (How to Run)

以下为标准的项目运行步骤（假设采用 Python + FastAPI 架构）：

### 6.1 环境准备
1. 安装 Python 3.9 或以上版本。
2. 注册并获取阿里云 DashScope 的 API Key。

### 6.2 安装依赖
在项目根目录下，执行以下命令安装依赖：
```bash
pip install -r requirements.txt
```
*(需包含：fastapi, uvicorn, dashscope, sqlalchemy 等)*

### 6.3 环境变量配置
创建 `.env` 文件，配置 API 密钥及数据库路径：
```env
DASHSCOPE_API_KEY=your_aliyun_api_key_here
DATABASE_URL=sqlite:///./experiment.db
```

### 6.4 启动服务
启动后端服务器：
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 6.5 访问应用
1. 浏览器打开 `http://localhost:8000`（或配置的前端地址）。
2. **实验流程**：
   - 第一步：参与者注册并填写大五人格问卷。
   - 第二步：根据引导，依次与 3 位不同开放性设置的 AI 进行 7 个问题的对话。
   - 第三步：每次对话结束后，提交信任调查问卷。
3. 实验数据将自动记录在 `experiment.db` 中，供研究者后续提取与分析。

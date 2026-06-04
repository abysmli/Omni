# Omni - AI 员工协作平台

Omni 是一个 AI 员工协作平台，将 AI Agent 组织成专业团队，通过 Hermes 执行引擎完成复杂任务。

## 核心能力

### 🤖 AI 员工系统
- **多角色协作** - 产品经理、架构师、工程师、QA 等专业角色
- **技能匹配** - 根据任务内容自动匹配最适合的 AI 员工
- **长期执行** - 支持需要数小时甚至数天完成的复杂任务
- **中断可见性** - Agent Hub 对话在超时或中断时，会把原因直接显示在最后一条助手消息下方，避免只看到半截回复却不知道为什么停止
- **更宽松的默认超时** - 主会话 Agent 执行默认超时为 600 秒，降低研究/分析类长回复在收尾前被截断的概率

### 🦌 Hermes 执行引擎
- **代码生成** - 自动生成、修改、优化代码
- **浏览器自动化** - 自动操作浏览器完成网页任务
- **工具调用** - 灵活使用各种工具完成复杂操作

### 🧠 智能任务调度
- **任务分析** - 自动分析任务需求，拆解执行步骤
- **项目启动计划** - 项目创建会按项目名称、类型和需求生成主题化任务；LLM 不可用时也会使用需求感知的兜底计划
- **进度跟踪** - 实时显示任务执行进度和状态
- **断点续传** - 支持任务中断后恢复执行

## 快速开始

### 环境要求
- Python 3.12+
- Node.js 22+
- Git

### 安装

```bash
# 克隆项目（自动初始化子模块）
git clone --recurse-submodules git@github.com:0xfnzero/oneflow-opc.git
cd oneflow-opc

# 已克隆仓库可补拉子模块（必需）
git submodule update --init --recursive

# 安装依赖
make install
```

### 配置

1. 复制配置文件：
```bash
cp config.example.yaml config.yaml
cp .env.example .env
```

2. 编辑 `.env` 添加 API 密钥：
```bash
# 必需的 API 密钥
OPENAI_API_KEY=your-key
DEEPSEEK_API_KEY=your-key
ANTHROPIC_API_KEY=your-key
```

3. 编辑 `config.yaml` 配置模型：
```yaml
models:
  - name: gpt-4
    display_name: GPT-4
    use: langchain_openai:ChatOpenAI
    model: gpt-4
    api_key: $OPENAI_API_KEY
```

### 启动

```bash
# 开发模式
make dev

# 访问 http://localhost:2026
```

### 服务器部署

生产部署脚本位于 `oneflow-opc/deploy/deploy.sh`。默认目标为 `ubuntu@18.166.240.252`，容器服务监听 `8080`，远端持久化数据写入 `/opt/oneflow-data`，避免被代码同步覆盖。脚本会安装/配置主机 nginx，默认把 `https://18.166.240.252/` 转到容器中的 OneFlow，并用 Certbot 5.4+ 申请 Let's Encrypt 证书。若 `server_name` 是 IP，会使用 Let's Encrypt 要求的 `shortlived` profile，并创建 systemd timer 每天两次续期。

```bash
# 直接部署到默认服务器
bash oneflow-opc/deploy/deploy.sh

# 按需覆盖默认值
ONEFLOW_REMOTE_HOST=ubuntu@18.166.240.252 \
ONEFLOW_REMOTE_DIR=/opt/oneflow \
ONEFLOW_REMOTE_DATA_DIR=/opt/oneflow-data \
ONEFLOW_NGINX_SERVER_NAME=18.166.240.252 \
ONEFLOW_ENABLE_HTTPS=1 \
ONEFLOW_PUBLISH_PORT=8080 \
bash oneflow-opc/deploy/deploy.sh
```

公网部署默认启用 `authenticated` 模式和安全 Cookie。首次访问 `https://<server-ip>/` 时可在页面注册账号；如果需要关闭公网自助注册，还需要额外补邀请制或外部认证。若不希望脚本写 nginx 反代，可设置 `ONEFLOW_ENABLE_NGINX_PROXY=0`，然后自行放通并使用 `http://<server-ip>:8080`。若需要先跑 Let's Encrypt staging，可设置 `ONEFLOW_LETSENCRYPT_STAGING=1`；若暂时禁用证书申请，可设置 `ONEFLOW_ENABLE_HTTPS=0`。

## 使用方法

### Web 界面

1. 打开 http://localhost:2026
2. 创建工作区
3. 创建 Issue 描述任务
4. 手动点击执行或调用执行接口
5. 查看执行进度和结果

### API 调用

```python
import requests

# 创建任务
company_id = "default"
response = requests.post(f"http://localhost:8010/api/companies/{company_id}/issues", json={
    "title": "实现用户登录功能",
    "description": "需要实现一个包含邮箱验证的用户登录系统"
})
issue_id = response.json()["id"]

# 执行
requests.post(f"http://localhost:8010/api/companies/{company_id}/issues/{issue_id}/execute")
```

## 项目结构

```
oneflow/
├── agency-agents/    # AI 员工技能定义 (子模块)
├── hermes-agent/     # 执行引擎 (子模块)
├── oneflow-opc/      # 主项目
│   ├── backend/      # 后端服务
│   │   ├── app/      # 应用代码
│   │   │   ├── gateway/  # API 网关
│   │   │   ├── hermes_adapter/  # Hermes 集成
│   │   │   └── task_scheduler/  # 任务调度
│   │   └── pyproject.toml
│   ├── frontend/     # 前端界面
│   │   ├── src/      # 源代码
│   │   └── package.json
│   ├── config.yaml   # 主配置
│   └── .env          # 环境变量
├── scripts/          # 工具脚本
└── Makefile          # 构建脚本
```

## 配置说明

### 模型配置

在 `config.yaml` 中添加模型：

```yaml
models:
  - name: gpt-4
    display_name: GPT-4
    use: langchain_openai:ChatOpenAI
    model: gpt-4
    api_key: $OPENAI_API_KEY

  - name: deepseek-chat
    display_name: DeepSeek
    use: langchain_openai:ChatOpenAI
    model: deepseek-chat
    api_key: $DEEPSEEK_API_KEY
    base_url: https://api.deepseek.com/v1
```

### 渠道配置

支持从 IM 工具接收任务：

```yaml
channels:
  telegram:
    enabled: true
    bot_token: $TELEGRAM_BOT_TOKEN

  slack:
    enabled: true
    bot_token: $SLACK_BOT_TOKEN
```

## 开发

```bash
# 后端开发
cd oneflow-opc/backend
python -m app

# 前端开发
cd oneflow-opc/frontend
npm run dev
```

## 常用命令

```bash
make setup-submodules  # 初始化子模块
make config            # 创建配置文件
make install           # 安装所有依赖
make dev               # 启动开发环境
make start             # 启动生产环境
make stop              # 停止所有服务
make clean             # 清理临时文件
```

## 子模块

本项目依赖以下子模块：
- `hermes-agent` - 执行引擎
- `agency-agents` - AI 员工技能定义

```bash
# 更新子模块
git submodule update --init --recursive
```

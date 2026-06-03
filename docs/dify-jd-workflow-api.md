# Dify JD 自动生成与优化工作流接口说明

本文档说明“智能招聘 - JD 自动生成与优化系统”中调用的 Dify 工作流接口，包括接口地址、鉴权方式、请求入参、流式出参和调用示例。

## 1. 接口概览

| 项目 | 说明 |
| --- | --- |
| 接口名称 | JD 自动生成与优化工作流 |
| 请求方式 | `POST` |
| 接口地址 | `https://service-aistudio.beta.xfusion.com/v1/chat-messages` |
| 响应模式 | `streaming`（SSE 流式返回） |
| 鉴权方式 | HTTP Header Bearer Token |
| Content-Type | `application/json` |

## 2. API Key 与鉴权

调用接口时需要在请求头中携带 Dify 应用 API Key：

```http
Authorization: Bearer <DIFY_API_KEY>
Content-Type: application/json
```

当前页面示例代码中使用的是 Dify App Key，格式类似：

```text
app-************************
```

> 安全建议：不要在前端页面或公开仓库中明文存放完整 API Key。生产环境建议由后端服务代理调用 Dify，并通过环境变量（如 `DIFY_API_KEY`）管理密钥。

## 3. 请求体结构

接口使用 Dify Chat Messages API，请求体结构如下：

```json
{
  "inputs": {
    "job_title": "高级软件工程师",
    "recruitment_type": "全职",
    "location": "北京市朝阳区",
    "education": "本科及以上",
    "major_requirements": "计算机科学与技术",
    "job_requirements": "",
    "duty_description": "",
    "general_requirments": "",
    "custom_requirements": "",
    "is_optimization": false
  },
  "query": "职位名称: 高级软件工程师。招聘类型: 全职。工作地点: 北京市朝阳区。学历要求: 本科及以上。专业要求: 计算机科学与技术",
  "response_mode": "streaming",
  "conversation_id": "",
  "user": "test"
}
```

### 3.1 顶层字段

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `inputs` | Object | 是 | 传给 Dify 工作流的结构化变量 |
| `query` | String | 是 | 用户自然语言查询文本，通常由职位信息拼接生成 |
| `response_mode` | String | 是 | 固定传 `streaming`，表示使用 SSE 流式返回 |
| `conversation_id` | String | 否 | 会话 ID；首次调用可传空字符串 |
| `user` | String | 是 | 调用方用户标识，用于 Dify 侧追踪请求 |

### 3.2 inputs 字段

| 字段 | 类型 | 必填 | 示例 | 说明 |
| --- | --- | --- | --- | --- |
| `job_title` | String | 是 | `高级软件工程师` | 职位名称 |
| `recruitment_type` | String | 是 | `全职` | 招聘类型；页面可选值：`全职`、`兼职`、`实习`、`远程` |
| `location` | String | 是 | `北京市朝阳区` | 工作地点 |
| `education` | String | 是 | `本科及以上` | 学历要求 |
| `major_requirements` | String | 是 | `计算机科学与技术` | 专业要求 |
| `job_requirements` | String | 否 | `熟悉 Java/Python...` | 职位要求；为空时由工作流生成 |
| `duty_description` | String | 否 | `负责系统设计与开发...` | 职责描述；为空时由工作流生成 |
| `general_requirments` | String | 否 | `沟通能力强...` | 通用要求。注意：当前代码字段名拼写为 `general_requirments`，调用时应保持一致 |
| `custom_requirements` | String | 否 | `有大模型应用经验优先` | 自定义要求 |
| `is_optimization` | Boolean | 是 | `false` | 是否为优化已有 JD：`false` 表示生成，`true` 表示优化 |

## 4. query 拼接规则

页面代码会将表单内容拼接成中文自然语言 `query`，各字段之间使用中文句号 `。` 分隔。

### 4.1 生成 JD

生成时，`is_optimization` 为 `false`，`query` 包含基础职位信息和非空可选字段。

示例：

```text
职位名称: 高级软件工程师。招聘类型: 全职。工作地点: 北京市朝阳区。学历要求: 本科及以上。专业要求: 计算机科学与技术。自定义要求: 有大模型应用经验优先
```

### 4.2 优化 JD

优化时，`is_optimization` 为 `true`，并在 `query` 开头追加当前 JD 内容和优化要求。

示例：

```text
基于以下现有职位描述进行优化：<当前页面中的JD文本>。优化要求：使内容更加专业、详细、有吸引力，突出职位亮点。职位名称: 高级软件工程师。招聘类型: 全职。工作地点: 北京市朝阳区。学历要求: 本科及以上。专业要求: 计算机科学与技术
```

## 5. 请求示例

### 5.1 curl：生成 JD

```bash
curl -N -X POST "https://service-aistudio.beta.xfusion.com/v1/chat-messages" \
  -H "Authorization: Bearer ${DIFY_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": {
      "job_title": "高级软件工程师",
      "recruitment_type": "全职",
      "location": "北京市朝阳区",
      "education": "本科及以上",
      "major_requirements": "计算机科学与技术",
      "job_requirements": "",
      "duty_description": "",
      "general_requirments": "",
      "custom_requirements": "有大模型应用经验优先",
      "is_optimization": false
    },
    "query": "职位名称: 高级软件工程师。招聘类型: 全职。工作地点: 北京市朝阳区。学历要求: 本科及以上。专业要求: 计算机科学与技术。自定义要求: 有大模型应用经验优先",
    "response_mode": "streaming",
    "conversation_id": "",
    "user": "test"
  }'
```

### 5.2 curl：优化 JD

```bash
curl -N -X POST "https://service-aistudio.beta.xfusion.com/v1/chat-messages" \
  -H "Authorization: Bearer ${DIFY_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": {
      "job_title": "高级软件工程师",
      "recruitment_type": "全职",
      "location": "北京市朝阳区",
      "education": "本科及以上",
      "major_requirements": "计算机科学与技术",
      "job_requirements": "熟悉后端开发...",
      "duty_description": "负责核心业务系统设计与开发...",
      "general_requirments": "具备良好的沟通能力...",
      "custom_requirements": "有大模型应用经验优先",
      "is_optimization": true
    },
    "query": "基于以下现有职位描述进行优化：高级软件工程师 JD 文本...。优化要求：使内容更加专业、详细、有吸引力，突出职位亮点。职位名称: 高级软件工程师。招聘类型: 全职。工作地点: 北京市朝阳区。学历要求: 本科及以上。专业要求: 计算机科学与技术",
    "response_mode": "streaming",
    "conversation_id": "",
    "user": "test"
  }'
```

### 5.3 JavaScript fetch 示例

```js
const response = await fetch('https://service-aistudio.beta.xfusion.com/v1/chat-messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${DIFY_API_KEY}`
  },
  body: JSON.stringify({
    inputs: {
      job_title: '高级软件工程师',
      recruitment_type: '全职',
      location: '北京市朝阳区',
      education: '本科及以上',
      major_requirements: '计算机科学与技术',
      job_requirements: '',
      duty_description: '',
      general_requirments: '',
      custom_requirements: '有大模型应用经验优先',
      is_optimization: false
    },
    query: '职位名称: 高级软件工程师。招聘类型: 全职。工作地点: 北京市朝阳区。学历要求: 本科及以上。专业要求: 计算机科学与技术。自定义要求: 有大模型应用经验优先',
    response_mode: 'streaming',
    conversation_id: '',
    user: 'test'
  })
});
```

## 6. 流式响应说明

接口返回 `text/event-stream` 格式，每条消息通常以 `data:` 开头：

```text
data: {"event":"node_finished","data":{"outputs":{"answer":"..."}}}
```

当前页面主要消费以下事件：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `event` | String | 事件类型。页面关注 `node_finished` |
| `data.outputs.answer` | String | 工作流输出内容，可能是 JSON 字符串，也可能是普通文本 |

### 6.1 期望的 answer JSON 结构

当 `answer` 为 JSON 字符串时，页面会按以下字段渲染：

```json
{
  "job_requirements": "1. 熟悉 Java/Python 后端开发\n2. 熟悉数据库设计与性能优化",
  "duty_description": "1. 负责核心业务系统设计与开发\n2. 参与技术方案评审和架构优化",
  "general_requirments": "1. 具备良好的沟通协作能力\n2. 具备较强的问题分析和解决能力",
  "custom_requirements": "1. 有大模型应用或 AI 工程化经验优先"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `job_requirements` | String | 职位要求，建议使用换行分隔多条内容 |
| `duty_description` | String | 职责描述，建议使用换行分隔多条内容 |
| `general_requirments` | String | 通用要求，字段名需与工作流保持一致 |
| `custom_requirements` | String | 自定义要求 |

### 6.2 普通文本 answer

如果 `answer` 不是 JSON 字符串，页面会将其作为普通文本展示，并把换行转换为 `<br>`。

## 7. 前端解析逻辑摘要

当前页面处理响应的关键逻辑如下：

1. 使用 `response.body.getReader()` 读取 SSE 流。
2. 使用 `TextDecoder` 解码二进制片段。
3. 识别 `data:` 开头的数据。
4. `JSON.parse` 解析 SSE 数据。
5. 当 `event === "node_finished"` 且存在 `data.outputs.answer` 时，读取 `answer`。
6. 如果 `answer` 是 JSON 字符串，则解析为结构化 JD 内容并渲染。
7. 如果 `answer` 是普通文本，则直接展示。
8. 生成或优化完成后，从结果 HTML 中提取“职位要求”和“职责描述”，回填到表单中，便于再次优化。

## 8. 错误处理

### 8.1 HTTP 错误

当接口返回非 2xx 状态码时，页面会抛出错误：

```text
API请求失败: <status> <statusText>
```

常见原因：

| 状态码 | 可能原因 |
| --- | --- |
| `400` | 请求体字段缺失、格式错误或工作流变量不匹配 |
| `401` | API Key 缺失、错误或已失效 |
| `403` | API Key 无权限访问该应用 |
| `404` | 接口地址错误 |
| `429` | 请求频率过高 |
| `500` | Dify 服务或工作流内部异常 |

### 8.2 流式解析错误

如果某个 SSE 分片不是完整 JSON，或返回内容不符合预期，页面会打印：

```text
解析流式数据出错
```

实际生产代码建议按行缓冲 SSE 数据，避免一个网络分片中包含半条或多条 `data:` 消息时解析失败。

## 9. 调用注意事项

1. `general_requirments` 字段存在拼写不规范问题，但当前前端和工作流可能依赖该字段名，调用时应保持一致。
2. `response_mode` 当前固定为 `streaming`，调用方需要支持 SSE 流式解析。
3. 优化接口与生成接口使用同一个 URL，通过 `is_optimization` 和 `query` 中的已有 JD 内容区分。
4. 建议后端代理 Dify 请求，避免 API Key 暴露在浏览器中。
5. `user` 字段建议传真实业务用户 ID、租户 ID 或匿名用户唯一标识，便于审计和问题排查。
6. 如果工作流输出需要稳定渲染，建议约束 Dify 工作流始终返回 JSON 字符串，并保持字段名一致。

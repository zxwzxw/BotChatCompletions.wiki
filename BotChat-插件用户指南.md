当然，我会根据您提供的代码和官方文档为您编写一个更详细的用户指南，仅包含您代码中实现的功能。以下是修订后的Markdown格式用户指南：
https://www.volcengine.com/docs/82379/1285207
# BotChat 插件用户指南

## 目录
1. [简介](#简介)
2. [安装与设置](#安装与设置)
3. [C++使用指南](#c使用指南)
4. [蓝图使用指南](#蓝图使用指南)
5. [配置参数详解](#配置参数详解)
6. [响应处理](#响应处理)
7. [注意事项](#注意事项)

## 简介

BotChat插件是一个为Unreal Engine项目设计的AI聊天集成工具。它允许开发者轻松地向AI发送请求并接收响应，支持普通、流式和按句子输出的功能。

## 安装与设置

1. 将BotChat插件添加到您的Unreal Engine项目中。
2. 在项目的Build.cs文件中添加 "BotChat" 模块依赖：
   ```csharp
   PublicDependencyModuleNames.AddRange(new string[] { "BotChat" });
   ```
3. 在需要使用BotChat功能的C++类中包含头文件：
   ```cpp
   #include "BotChat.h"
   ```

## C++使用指南

### 步骤1: 获取BotChatSubsystem

```cpp
UBotChatSubsystem* BotChatSubsystem = GetGameInstance()->GetSubsystem<UBotChatSubsystem>();
```

### 步骤2: 设置API密钥和端点

```cpp
BotChatSubsystem->SetAPIKey("YOUR_API_KEY");
BotChatSubsystem->SetAPIEndpoint("https://ark.cn-beijing.volces.com/api/v3/bots/chat/completions");
```

### 步骤3: 配置聊天参数

```cpp
BotChatSubsystem->SetModel("your-model-name");
BotChatSubsystem->SetMaxTokens(4096);
BotChatSubsystem->SetFrequencyPenalty(0.0f);
BotChatSubsystem->SetTemperature(1.0f);
BotChatSubsystem->SetTopP(0.7f);
```

### 步骤4: 发送聊天请求

```cpp
// 普通请求
BotChatSubsystem->SendChatRequest("Hello, AI!", false);

// 流式请求
BotChatSubsystem->SendChatRequest("Tell me a story", true);

// 按句子输出的请求
BotChatSubsystem->SendChatRequestWithSentenceOutput("Explain quantum physics");
```

### 步骤5: 处理响应

```cpp
// 绑定响应事件
BotChatSubsystem->OnChatResponseReceived.AddDynamic(this, &YourClass::HandleChatResponse);
BotChatSubsystem->OnChatStreamReceived.AddDynamic(this, &YourClass::HandleChatStream);
BotChatSubsystem->OnChatSentenceReceived.AddDynamic(this, &YourClass::HandleChatSentence);

// 响应处理函数
void YourClass::HandleChatResponse(const FString& Response)
{
    // 处理完整的聊天响应
}

void YourClass::HandleChatStream(const FString& StreamChunk, bool bIsComplete)
{
    // 处理流式聊天响应
}

void YourClass::HandleChatSentence(const FString& Sentence, bool bIsComplete)
{
    // 处理按句子输出的响应
}
```

## 蓝图使用指南

### 步骤1: 获取BotChatSubsystem

1. 使用 "Get Game Instance" 节点。
2. 从Game Instance调用 "Get Subsystem" 节点。
3. 在Class下拉菜单中选择 "BotChatSubsystem"。

### 步骤2: 设置API密钥和端点

1. 从BotChatSubsystem引出连接线，添加 "Set API Key" 节点。
2. 连接您的API密钥字符串到 "New API Key" 输入针脚。
3. 添加 "Set API Endpoint" 节点并设置端点URL。

### 步骤3: 配置聊天参数

使用以下节点来配置参数：
- Set Model
- Set Max Tokens
- Set Frequency Penalty
- Set Temperature
- Set Top P

### 步骤4: 发送聊天请求

1. 从BotChatSubsystem引出连接线，添加 "Send Chat Request" 节点。
2. 连接您的提示字符串到 "Prompt" 输入针脚。
3. 设置 "bStream" 布尔值来选择是否使用流式输出。

对于按句子输出，使用 "Send Chat Request With Sentence Output" 节点。

### 步骤5: 处理响应

1. 在BotChatSubsystem上右键点击，选择 "Add Event" -> "Add On Chat Response Received" （或Stream/Sentence版本）。
2. 在事件节点中，实现您的响应处理逻辑。

## 配置参数详解

- `SetModel(const FString& NewModel)`: 设置使用的AI模型名称。
- `SetMaxTokens(int32 NewMaxTokens)`: 设置模型可以生成的最大token数量，范围[0, 4096]。
- `SetFrequencyPenalty(float NewFrequencyPenalty)`: 设置频率惩罚系数，范围[-2.0, 2.0]。
- `SetTemperature(float NewTemperature)`: 设置采样温度，控制输出随机性，范围[0, 1]。
- `SetTopP(float NewTopP)`: 设置核采样概率阈值，范围[0, 1]。

## 响应处理

### 普通响应
使用 `OnChatResponseReceived` 事件处理完整的聊天响应。

### 流式响应
使用 `OnChatStreamReceived` 事件处理流式聊天响应。`StreamChunk` 参数包含新生成的内容，`bIsComplete` 指示是否为最后一块。

### 按句子响应
使用 `OnChatSentenceReceived` 事件处理按句子输出的响应。每次事件触发返回一个完整的句子，`bIsComplete` 指示整个响应是否结束。

## 注意事项

1. API密钥安全：请确保妥善保管您的API密钥，不要将其暴露在公开的代码或版本控制系统中。

2. 参数调整：根据您的使用情况适当调整 `MaxTokens`、`Temperature`、`TopP` 等参数，以优化性能和输出质量。

3. 错误处理：实现适当的错误处理机制，特别是在网络请求过程中可能出现的问题。

4. 线程安全：在处理流式响应和按句子输出时，注意可能需要在游戏线程上更新UI。

5. 资源管理：合理管理API调用频率和token使用量，以控制成本和遵守使用限制。

6. 内容过滤：注意处理可能的敏感内容，实现必要的内容过滤机制。

7. 版本兼容性：随时关注API的更新，确保您的插件与最新的API版本保持兼容。

这个用户指南提供了使用BotChat插件的详细步骤和重要注意事项。如果您需要更多信息或有任何具体问题，请随时询问。

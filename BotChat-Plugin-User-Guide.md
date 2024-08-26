Certainly! Here's the English version of the user guide for the BotChat plugin:
https://www.volcengine.com/docs/82379/1285207
# BotChat Plugin User Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Installation and Setup](#installation-and-setup)
3. [C++ Usage Guide](#c-usage-guide)
4. [Blueprint Usage Guide](#blueprint-usage-guide)
5. [Configuration Parameters](#configuration-parameters)
6. [Response Handling](#response-handling)
7. [Important Considerations](#important-considerations)

## Introduction

The BotChat plugin is an AI chat integration tool designed for Unreal Engine projects. It allows developers to easily send requests to AI and receive responses, supporting regular, streaming, and sentence-by-sentence output functionalities.

## Installation and Setup

1. Add the BotChat plugin to your Unreal Engine project.
2. In your project's Build.cs file, add the "BotChat" module dependency:
   ```csharp
   PublicDependencyModuleNames.AddRange(new string[] { "BotChat" });
   ```
3. Include the header file in the C++ classes where you need to use BotChat functionality:
   ```cpp
   #include "BotChat.h"
   ```

## C++ Usage Guide

### Step 1: Get the BotChatSubsystem

```cpp
UBotChatSubsystem* BotChatSubsystem = GetGameInstance()->GetSubsystem<UBotChatSubsystem>();
```

### Step 2: Set API Key and Endpoint

```cpp
BotChatSubsystem->SetAPIKey("YOUR_API_KEY");
BotChatSubsystem->SetAPIEndpoint("https://ark.cn-beijing.volces.com/api/v3/bots/chat/completions");
```

### Step 3: Configure Chat Parameters

```cpp
BotChatSubsystem->SetModel("your-model-name");
BotChatSubsystem->SetMaxTokens(4096);
BotChatSubsystem->SetFrequencyPenalty(0.0f);
BotChatSubsystem->SetTemperature(1.0f);
BotChatSubsystem->SetTopP(0.7f);
```

### Step 4: Send Chat Requests

```cpp
// Regular request
BotChatSubsystem->SendChatRequest("Hello, AI!", false);

// Streaming request
BotChatSubsystem->SendChatRequest("Tell me a story", true);

// Sentence-by-sentence request
BotChatSubsystem->SendChatRequestWithSentenceOutput("Explain quantum physics");
```

### Step 5: Handle Responses

```cpp
// Bind response events
BotChatSubsystem->OnChatResponseReceived.AddDynamic(this, &YourClass::HandleChatResponse);
BotChatSubsystem->OnChatStreamReceived.AddDynamic(this, &YourClass::HandleChatStream);
BotChatSubsystem->OnChatSentenceReceived.AddDynamic(this, &YourClass::HandleChatSentence);

// Response handling functions
void YourClass::HandleChatResponse(const FString& Response)
{
    // Handle complete chat response
}

void YourClass::HandleChatStream(const FString& StreamChunk, bool bIsComplete)
{
    // Handle streaming chat response
}

void YourClass::HandleChatSentence(const FString& Sentence, bool bIsComplete)
{
    // Handle sentence-by-sentence output
}
```

## Blueprint Usage Guide

### Step 1: Get the BotChatSubsystem

1. Use the "Get Game Instance" node.
2. Call "Get Subsystem" node from the Game Instance.
3. Select "BotChatSubsystem" in the Class dropdown menu.

### Step 2: Set API Key and Endpoint

1. Drag a line from BotChatSubsystem, add the "Set API Key" node.
2. Connect your API key string to the "New API Key" input pin.
3. Add the "Set API Endpoint" node and set the endpoint URL.

### Step 3: Configure Chat Parameters

Use the following nodes to configure parameters:
- Set Model
- Set Max Tokens
- Set Frequency Penalty
- Set Temperature
- Set Top P

### Step 4: Send Chat Requests

1. Drag a line from BotChatSubsystem, add the "Send Chat Request" node.
2. Connect your prompt string to the "Prompt" input pin.
3. Set the "bStream" boolean to choose whether to use streaming output.

For sentence-by-sentence output, use the "Send Chat Request With Sentence Output" node.

### Step 5: Handle Responses

1. Right-click on BotChatSubsystem, select "Add Event" -> "Add On Chat Response Received" (or Stream/Sentence versions).
2. Implement your response handling logic in the event node.

## Configuration Parameters

- `SetModel(const FString& NewModel)`: Set the AI model name to use.
- `SetMaxTokens(int32 NewMaxTokens)`: Set the maximum number of tokens the model can generate, range [0, 4096].
- `SetFrequencyPenalty(float NewFrequencyPenalty)`: Set the frequency penalty coefficient, range [-2.0, 2.0].
- `SetTemperature(float NewTemperature)`: Set the sampling temperature, controlling output randomness, range [0, 1].
- `SetTopP(float NewTopP)`: Set the nucleus sampling probability threshold, range [0, 1].

## Response Handling

### Regular Response
Use the `OnChatResponseReceived` event to handle complete chat responses.

### Streaming Response
Use the `OnChatStreamReceived` event to handle streaming chat responses. The `StreamChunk` parameter contains newly generated content, and `bIsComplete` indicates if it's the last chunk.

### Sentence-by-Sentence Response
Use the `OnChatSentenceReceived` event to handle sentence-by-sentence output. Each event trigger returns a complete sentence, and `bIsComplete` indicates if the entire response has ended.

## Important Considerations

1. API Key Security: Ensure proper safeguarding of your API key. Do not expose it in public code or version control systems.

2. Parameter Adjustment: Adjust `MaxTokens`, `Temperature`, `TopP`, and other parameters appropriately based on your usage to optimize performance and output quality.

3. Error Handling: Implement proper error handling mechanisms, especially for potential issues during network requests.

4. Thread Safety: When handling streaming responses and sentence-by-sentence output, be aware that you may need to update UI on the game thread.

5. Resource Management: Manage API call frequency and token usage reasonably to control costs and adhere to usage limits.

6. Content Filtering: Be mindful of potential sensitive content and implement necessary content filtering mechanisms.

7. Version Compatibility: Stay informed about API updates and ensure your plugin remains compatible with the latest API version.

This user guide provides detailed steps for using the BotChat plugin and important considerations. If you need more information or have any specific questions, please feel free to ask.
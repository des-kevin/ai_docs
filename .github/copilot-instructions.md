# ai_docs 專案的 Copilot 指引

## 專案概述

此儲存庫（ai_docs）為基於 .NET 的專案。工作區目前處於初始設定階段。

## 開發環境

### 建置系統
- **框架**：.NET
- **建置命令**：`dotnet build`（已在 VS Code 任務中設定）
- **Shell**：PowerShell（Windows 環境）

### 建置任務
已設定 VS Code 建置任務：
```powershell
dotnet build /property:GenerateFullPaths=true /consoleloggerparameters:NoSummary
```

## 入門指南

由於此儲存庫處於早期階段，貢獻者應該：
1. 在新增原始檔案後，使用 `dotnet build` 編譯專案
2. 遵循標準的 .NET 專案結構慣例
3. 利用 VS Code 建置任務（Ctrl+Shift+B）進行編譯

## 專案特定慣例

_此部分將隨著程式碼庫的成長而更新。記錄相關的模式：_
- 程式碼組織與架構
- 此專案特定的命名慣例
- 測試方法與模式
- 文件標準
- 整合模式

## 關鍵命令

### 建置
```powershell
# 使用 VS Code 建置任務（Ctrl+Shift+B）或：
dotnet build
```

### 測試
```powershell
# 建立測試專案後將新增
dotnet test
```

## 架構說明

_隨著架構的形成將記錄以下內容：_
- 主要元件及其職責
- 資料流動模式
- 外部相依性
- 服務邊界

## 整合點

_記錄整合的外部 API、資料庫或服務。_

---

**注意**：此檔案應隨著專案演進而更新，以反映程式碼庫中發現的實際模式與慣例。

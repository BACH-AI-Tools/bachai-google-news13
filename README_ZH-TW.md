# Google News13 MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Google News13 API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-google_news13`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Google News13 API。

- **PyPI 套件名**: `bach-google_news13`
- **版本**: 1.0.0
- **傳輸協定**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-google_news13
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-google_news13 bach_google_news13

# 或指定版本
uvx --from bach-google_news13@latest bach_google_news13
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-google_news13

# 运行（命令名使用下划线）
bach_google_news13
```

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-google_news13": {
      "command": "uvx",
      "args": ["--from", "bach-google_news13", "bach_google_news13"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-google_news13": {
      "command": "uvx",
      "args": ["--from", "bach-google_news13", "bach_google_news13"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `business`

This endpoint is used to get business news from Google News.

**端点**: `GET /business`


**参数**:

- `lr` (string) *必需*: language region, ex: en-US



---


### `science`

This endpoint is used to get science news from Google News.

**端点**: `GET /science`


**参数**:

- `lr` (string) *必需*: language region, ex: en-US



---


### `health`

This endpoint is used to get health  news from Google News.

**端点**: `GET /health`


**参数**:

- `lr` (string) *必需*: language region, ex: en-US



---


### `world`

This endpoint is used to get world news from Google News. The optional parameter that can be used is \

**端点**: `GET /world`


**参数**:

- `lr` (string): Example value: en-US



---


### `entertainment`

This endpoint is used to get entertainment news from Google News.

**端点**: `GET /entertainment`


**参数**:

- `lr` (string) *必需*: language region, ex: en-US



---


### `latest`

This endpoint is used to get the latest news from Google News.

**端点**: `GET /latest`


**参数**:

- `lr` (string) *必需*: language region, ex: en-US



---


### `technology`

This endpoint is used to get technology news from Google News.

**端点**: `GET /technology`


**参数**:

- `lr` (string) *必需*: language region, ex: en-US



---


### `sport`

This endpoint is used to get sport news from Google News.

**端点**: `GET /sport`


**参数**:

- `lr` (string) *必需*: language region, ex: en-US



---


### `supported_languages_and_regions`

This endpoint is used to retrieve a list of supported languages and regions.

**端点**: `GET /languageRegions`



---


### `suggest`

This endpoint is used to get autocomplete suggestions or query predictions as a user types a search query. The endpoint requires the **keyword** parameter, which represents the partial text entered by the user. You can send a request with the partial text, and the request will generate a JSON response containing a list of relevant autocomplete suggestions for the search query.

**端点**: `GET /search/suggest`


**参数**:

- `keyword` (string) *必需*: The mandatory parameter to specify the search term

- `lr` (string): language region, ex: en-US



---


### `search`

This endpoint is used to search for news from Google News based on keywords. The mandatory parameter to be used is **keyword** to specify the search term

**端点**: `GET /search`


**参数**:

- `keyword` (string) *必需*: The mandatory parameter to specify the search term

- `lr` (string): language region, ex: en-US



---



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0

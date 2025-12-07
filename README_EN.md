# Google News13 MCP Server

English | [简体中文](./README.md) | [繁體中文](./README_ZH-TW.md)

An MCP server for accessing Google News13 API.

## 🚀 Quick Start with EMCP Platform

**[EMCP](https://sit-emcp.kaleido.guru)** is a powerful MCP server management platform that allows you to quickly use various MCP servers without manual configuration!

### Quick Start:

1. 🌐 Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)**
2. 📝 Register and login
3. 🎯 Go to **MCP Marketplace** to browse all available MCP servers
4. 🔍 Search or find this server (`bach-google_news13`)
5. 🎉 Click the **"Install MCP"** button
6. ✅ Done! You can now use it in your applications

### EMCP Platform Advantages:

- ✨ **Zero Configuration**: No need to manually edit config files
- 🎨 **Visual Management**: Easy-to-use GUI for managing all MCP servers
- 🔐 **Secure & Reliable**: Centralized API key and authentication management
- 🚀 **One-Click Install**: Rich selection of servers in MCP Marketplace
- 📊 **Usage Statistics**: Real-time service call monitoring

Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)** now to start your MCP journey!


---

## Introduction

This is an MCP server for accessing the Google News13 API.

- **PyPI Package**: `bach-google_news13`
- **Version**: 1.0.0
- **Transport Protocol**: stdio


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

## Configuration

### API Authentication

This API requires authentication. Please set environment variable:

```bash
export API_KEY="your_api_key_here"
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `API_KEY` | API Key | Yes |
| `PORT` | N/A | No |
| `HOST` | N/A | No |



### Using with Cursor

Edit Cursor MCP config file `~/.cursor/mcp.json`:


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

### Using with Claude Desktop

Edit Claude Desktop config file `claude_desktop_config.json`:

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



## Tech Stack

- **Transport Protocol**: stdio
- **HTTP Client**: httpx


## License

MIT License - See [LICENSE](./LICENSE) file for details.

## Development

This server is generated by [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) tool.

Version: 1.0.0

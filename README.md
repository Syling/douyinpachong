# 钟某制造的抖音爬虫工具集

## 文件说明

| 文件 | 功能 | 运行命令 |
|------|------|----------|
| `main.py` | **总控调度流水线**：数据抓取 → Coze 剧本生成 | `py -3.11 main.py` |
| `douyin_search_listener.py` | 搜索页数据包监听，提取视频列表 | `py -3.11 douyin_search_listener.py` |
| `coze_api.py` | 读取热点视频，调用 Coze 工作流 API 生成剧本 | `py -3.11 coze_api.py` |
| `api_server.py` | FastAPI 服务，将爬虫封装为 HTTP 接口供 Coze 调用 | `py -3.11 api_server.py` |
| `douyin_video_download.py` | 单视频无水印下载（独立工具） | `py -3.11 douyin_video_download.py` |

## 数据文件

| 文件 | 说明 |
|------|------|
| `foshan_hot_videos.json` | 搜索结果（视频列表+官网链接），由 `douyin_search_listener.py` 生成 |
| `coze_generated_script.json` | Coze 生成的短视频剧本，由 `coze_api.py` 生成 |

## 使用前提

1. 安装依赖：`py -3.11 -m pip install DrissionPage requests fastapi uvicorn`
2. 系统已安装 Chrome 浏览器
3. 首次运行需扫码登录

## 修改配置

每个脚本顶部有配置区，可修改：
- `KEYWORD` — 搜索关键词（`douyin_search_listener.py`）
- `CHROME_PATH` — Chrome 路径
- `COZE_API_TOKEN` / `WORKFLOW_ID` — Coze 凭证（`coze_api.py`）

# 弹幕 API 使用指南

本项目提供一套可直接部署的弹幕 API，默认监听 `9321` 端口。核心接口已经由 `danmu_api/worker.js` 统一处理。

## 1. 启动

```bash
npm install
npm start
```

启动后：

```text
http://127.0.0.1:9321
```

## 2. API 地址

假设你的域名为：

```text
https://danmu.example.com
```

默认 Token 为 `87654321`。生产环境建议通过环境变量 `TOKEN` 修改为随机字符串。

### 搜索动漫

```http
GET /api/v2/search/anime?keyword=庆余年
```

### 匹配视频

```http
POST /api/v2/match
Content-Type: application/json
```

### 搜索剧集

```http
GET /api/v2/search/episodes?anime=庆余年
```

### 获取动漫详情

```http
GET /api/v2/bangumi/1
```

### 根据评论 ID 获取弹幕

```http
GET /api/v2/comment/1?format=json
```

### 根据视频 URL 获取弹幕

```http
GET /api/v2/comment?url=https%3A%2F%2Fv.qq.com%2Fx%2Fcover%2Fxxx.html&format=json
```

### 获取弹幕分片

```http
POST /api/v2/segmentcomment?format=json
Content-Type: application/json
```

请求体示例：

```json
{
  "type": "qq",
  "segment_start": 0,
  "segment_end": 30000,
  "url": "https://dm.video.qq.com/barrage/segment/example/t/v1/0/30000"
}
```

## 3. Token

默认配置下可以直接访问 `/api/...`。

如果设置：

```text
TOKEN=your-random-token
```

则推荐使用：

```text
https://danmu.example.com/your-random-token/api/v2/comment?... 
```

不要把真实 Token 提交到公开仓库。

## 4. 输出格式

支持 JSON 和 XML：

```text
?format=json
?format=xml
```

默认格式由 `DANMU_OUTPUT_FORMAT` 控制：

```text
DANMU_OUTPUT_FORMAT=json
```

XML 输出遵循 Bilibili 常见的 8 字段弹幕格式，方便播放器兼容。

## 5. 推荐部署

### Docker

```bash
docker build -t danmu-api .
docker run -d --name danmu-api -p 9321:9321 -e TOKEN=请修改为随机Token danmu-api
```

### 反向代理

将域名反向代理到：

```text
http://127.0.0.1:9321
```

生产环境建议开启 HTTPS，并设置一个较长的随机 Token。

## 6. 播放器调用示例

弹幕接口可以直接配置为：

```text
https://你的域名/你的Token/api/v2/comment?url=视频URL&format=json
```

具体播放器是否支持该接口，取决于播放器的弹幕 API 格式。

## 7. 注意

弹幕数据来自第三方视频平台或采集源。部署和使用时请遵守相关平台的服务条款、版权要求及当地法律法规，不要用于绕过访问控制或进行未经授权的数据抓取。

# Gemini 工作台（静态版）

浏览器直连 Google Gemini API 的单文件工作台，零依赖，打开 `index.html` 就能用。

## 功能

- 顶部填入自己的 Gemini API Key，点「保存并测试连接」实时拉取账号模型列表（Gemini 4 家族置顶高亮）
- 文字：系统提示 + 温度可调
- 生图：Gemini 生图模型
- 配音：10 种音色，PCM 自动转 WAV，可播放、可下载
- 任务队列：逐个执行，显示状态与真实报错，结果可复制、可下载

## 隐私

Key 和任务队列只存在本机浏览器里，不会上传到任何服务器。未连接时显示的是明确标注的参考模型清单，连接后自动换成 Google 返回的真实列表。

## 使用

- 本地：双击 `index.html`，填入在 Google AI Studio 申请的免费档 Key
- GitHub Pages：仓库 Settings → Pages → 选择 main 分支即可在线访问

# Gemini 2.5 Flash · 高仿微信聊天终端

一个纯前端单文件项目，使用 Cloudflare Worker 代理调用 Google Gemini API，界面 100% 还原微信聊天体验。

## 在线演示
https://你的用户名.github.io/gemini-wechat-chat

## 使用方法
1. 确保你的 Cloudflare Worker 已部署且 `GEMINI_API_KEY` 已设置
2. 打开页面即可直接聊天（支持 Enter 发送）
3. 后端代理地址：`https://gemini-proxy.changyibene.workers.dev`

## 项目特点
- 零依赖（单 HTML 文件）
- 高仿微信气泡、头像、输入栏、自动滚动
- 实时加载动画 + 错误提示
- 支持多轮对话

## 技术栈
HTML + CSS + JavaScript + Gemini API（via Cloudflare Worker）

欢迎 Star ⭐ 或 Fork 使用！

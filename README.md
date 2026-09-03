# JLPT N1 备考平台 | JLPT N1 Exam Preparation Platform

日语能力考试 JLPT N1 在线备考平台，包含语法练习、模拟测试和音频资源。

An online preparation platform for the JLPT N1 (Japanese Language Proficiency Test), featuring grammar exercises, mock tests, and audio resources.

---

## 功能 | Features

- **语法练习 Grammar Practice** — 按等级分组的语法例句和练习 / Grammar examples and exercises grouped by level
- **模拟测试 Mock Tests** — JLPT 模拟题 / JLPT-style practice tests
- **音频支持 Audio Support** — N1-N4 各等级语法例句音频 / Grammar example audio for levels N1-N4
- **阅读训练 Reading Training** — 读解练习 / Reading comprehension exercises

## 快速启动 | Quick Start

```bash
cd n1-website/public
python3 -m http.server 8080
```

打开 Open `http://localhost:8080`

## 构建 | Build

```bash
cd build
python3 build_final.py
python3 build_reading_v2.py
```

## 技术栈 | Tech Stack

纯前端静态站点：HTML5 + CSS3 + JavaScript，JSON 数据驱动。

Static frontend site: HTML5 + CSS3 + JavaScript, driven by JSON data.

## 许可证 | License

MIT

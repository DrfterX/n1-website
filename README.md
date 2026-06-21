# JLPT N1 备考平台

日语能力考试 JLPT N1 在线备考平台，包含语法练习、模拟测试和音频资源。

## 功能

- **语法练习** — 按等级分组的语法例句和练习
- **模拟测试** — JLPT 模拟题
- **音频支持** — N1-N4 各等级语法例句音频
- **阅读训练** — 读解练习

## 快速启动

```bash
cd n1-website/public
python3 -m http.server 8080
```

打开 `http://localhost:8080`。

## 构建

```bash
cd build
python3 build_final.py
python3 build_reading_v2.py
```

## 许可证

MIT

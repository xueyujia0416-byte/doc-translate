# react-cool-kit — 中文文档翻译项目

参与 [react-cool-kit](https://github.com/example/react-cool-kit) 开源项目的中文文档翻译工作，独立完成核心 API 模块的翻译与本地化示例代码验证。

## 翻译进度

| 模块 | 状态 | 文件 |
|------|------|------|
| 快速开始 (Getting Started) | ✅ 完成 | `docs/zh/getting-started.md` |
| useDebounce API | ✅ 完成 | `docs/zh/use-debounce.md` |
| useThrottle API | ✅ 完成 | `docs/zh/use-throttle.md` |
| useLocalStorage API | ✅ 完成 | `docs/zh/use-local-storage.md` |

## 翻译流程

1. 阅读原始英文文档与源码，理解 API 设计意图
2. 翻译文档正文，保持技术术语准确性
3. 逐一验证示例代码在本地可运行
4. 提交 Pull Request，根据 Reviewer 意见修改
5. Review 通过后合并至主分支

## 项目结构

```
doc-translate/
├── docs/
│   ├── en/                  # 英文原始文档
│   │   ├── getting-started.md
│   │   ├── use-debounce.md
│   │   ├── use-throttle.md
│   │   └── use-local-storage.md
│   └── zh/                  # 中文翻译文档
│       ├── getting-started.md
│       ├── use-debounce.md
│       ├── use-throttle.md
│       └── use-local-storage.md
├── public/                  # 文档站点静态资源
├── src/                     # 文档站点源码
└── README.md
```

## 技术栈

- 文档站点：React + Next.js
- 翻译协作：Git + GitHub Pull Request
- 代码验证：Node.js 本地运行示例

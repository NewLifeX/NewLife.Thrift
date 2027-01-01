# NewLife.Thrift 版本更新记录

## v1.1.2027.0102 (2027-01-02)

### 依赖更新
- **NewLife.Core**：升级至 12.2.2027.101 正式版；移除 net40 专用的旧预发布 Core 依赖
- **Microsoft.SourceLink.GitHub**：升级至 11.0.101 正式版

### 兼容性
- **移除 net40 目标框架**：NewLife.Core 12.2 已不再提供 net40 资产，本项目移除 net40 目标及专用条件项，保留 netstandard2.1、netstandard2.0 与 net45；net40 用户需继续使用历史版本

### 构建与持续集成
- **GitHub Actions**：升级 actions/checkout 至 v7、actions/setup-dotnet 至 v6，消除 Node.js 20 弃用告警

---

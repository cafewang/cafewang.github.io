# AGENTS.md

## 项目上下文
- **站点**：`cafewang的魔法小屋`，部署在 GitHub Pages 的个人中文技术博客。
- **技术栈**：Jekyll + `remote_theme: mmistakes/minimal-mistakes@4.28.0`（皮肤 `dirt`，`locale: zh-CN`），Ruby `3.0.3`（CI `ubuntu-22.04`）。
- **核心目录**：`_posts/`（文章，默认 `layout: commented`）、`_pages/`（独立页面）、`_data/`（`navigation.yml`、`dictionary.yml`）、`_layouts/` 与 `_includes/`（自定义模板）、`assets/`（配图与 CSS/JS）。
- **构建命令**：`JEKYLL_ENV=production bundle exec jekyll build`（详见 `.github/workflows/jekyll.yml`）。

## 守则（Boundaries）

### Always（必须遵守）
- 改动某个模块前，先查 `.agent/memory/MEMORY.md` 索引并阅读对应分类文档（尤其是改动词典页 `_data/dictionary.yml`、`assets/js/dictionary.js`、`assets/css/dictionary.css` 前）。
- 保持与 GitHub Pages `--safe` 模式兼容，仅使用 `_config.yml` 的 `plugins` / `whitelist` 已声明插件。
- 新增根目录非发布文档或目录时，同步加入 `_config.yml` 的 `exclude:`。
- 修改代码后执行必要的轻量语法/构建检查（如 `node --check assets/js/dictionary.js`）。
- **长任务不阻塞对话**：实现路径明确且主要修改完成后（代码类须先通过基础语法检查），优先输出当前执行结果，将耗时的完整回归/端到端测试交给子 agent 异步执行。
- 复用现有布局、数据约定与样式变量；架构约定变化时同步精简更新 `.agent/memory/` 对应文档与 `MEMORY.md` 索引。

### Ask first（先询问确认）
- 大幅重构现有布局、模板（`_layouts/`、`_includes/`）或词典交互结构前。
- 修改站点级配置（`_config.yml` 主题/插件/导航/评论/分析）、CI 部署流程（`.github/workflows/jekyll.yml`）或 `Gemfile` 依赖前。
- 变更已确认的技术决策（如词云使用 JS rAF 驱动、词典能力角标方案 A、URL 参数单向读取等）前。
- 删除历史文章、词典数据或 `.agent/memory/` 归档记录前。

### Never（严格禁止）
- **不要**操作构建产物 `_site/`（不做 `diff`、`curl` 探测、修改或手动 `cp` 同步，也不在回复里提醒重启本地 `jekyll serve` 或强刷浏览器）。
- **不要**将 `_config.yml` 中的明文密钥/凭证（如 Gitalk `clientSecret`）写入 `AGENTS.md`、`.agent/memory/` 或任何公开文档。
- **不要**绕过 GitHub Pages `--safe` 限制引入不支持的插件或自定义 Ruby 插件。

## Memory 位置与维护
- **统一目录**：`.agent/memory/`（已在 `_config.yml` 中 `exclude`，不参与站点发布）。
- **总索引**：`.agent/memory/MEMORY.md` —— 只放**分类项目文档的简介和索引**，不堆砌细节。
- **分类文档**：按领域拆分维护（如 `site.md`、`dictionary.md`）；需要新主题时新建文件并在 `MEMORY.md` 登记。
- **变更日志**：按需使用 `.agent/memory/YYYY-MM-DD.md` 记录阶段性排查与变更过程。
- **维护原则**：覆写/精简过期条目，单一事实源，保持短小清晰；禁止写入敏感信息。

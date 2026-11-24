# AGENTS.md — charts（集成模块 Chart 集合）

> 本文件是本仓库的 AI 入口与硬约束；详细说明在 Develop 书 `repo-charts`、Compile 书 `build-misc`。

## 1. 定位与分支

- Devtron Stack Manager 使用的集成模块 Helm Chart 集合（`charts/` 下每个模块一个 chart）。
- 不产出镜像；由集群直接拉取 chart 仓库。
- 定制只落 **`rexyn-dev`**；基线 `cd8f109`（2026-11-17，上游 `main`）。
- `origin` = `github.com/chinamcafee/charts`；`upstream` 只读。

## 2. 硬规则

1. 不改已有 chart 的 `values.yaml` 键名（会破坏用户已保存的覆盖值）；新增键必须有默认值。
2. 版本号遵循 SemVer：改模板/默认值升 patch，加参数升 minor，破坏性变更升 major。
3. `Chart.yaml` 的 `appVersion` 与实际镜像 tag 必须一致。
4. 不把中文写进 chart 的 `description`/`maintainers` 等元数据字段。
5. 提交前跑 `helm lint`；改模板后跑 `helm template` 验证渲染。

## 3. 验证

```bash
helm lint charts/<module>
helm template <release> charts/<module> -f <values>.yaml >/dev/null
```

## 4. 文档映射

| 主题 | 章节 |
| --- | --- |
| Chart 集合结构 | `repo-charts` |
| 安装与模块管理 | Compile 书 `build-misc` |

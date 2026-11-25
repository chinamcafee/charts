# AGENTS.md — charts（集成模块 Chart 集合）

> 本文件是本仓库的 AI 入口与硬约束；详细说明在 Develop 书 `repo-charts`、Compile 书 `build-misc`。

## 1. 定位与分支

- Devtron Stack Manager 使用的集成模块 Helm Chart 集合（`charts/` 下每个模块一个 chart）。
- 不产出镜像；由集群直接拉取 chart 仓库。
- 定制只落 **`rexyn-dev`**；基线 `cd8f109`（2026-11-17，上游 `main`）。
- `origin` = `github.com/chinamcafee/charts`；`upstream` 只读。

## 与 RexynOpsProjects 的关系

本项目不是独立的 Devtron 发行版，而是 **RexynOps 的执行层**。`DevtronProjects` 下所有仓库 fork 自上游 Devtron 并做深度二次开发，目的只有一个：把 Devtron 的应用交付与 K8s 集群资源能力，接进 `RexynOpsProjects` 这个"AI 全自主的公有云运维 Agent"。

```text
RexynDesktop（运维工作台 / HITL）
RexynControlPlane（编排 / 策略 / 审批 / 跨云 Provider）
        │  REST API / Webhook / GitOps
Devtron fork（k3s/k8s 应用交付控制平面）   ← 本项目
        │  Argo CD / Helm / K8s API
目标 k3s / k8s 集群
```

- **上游**：保持与 Devtron 官方仓库可同步；定制只落 `rexyn-dev`，不向上游提 PR。
- **下游**：RexynOps 通过 Devtron API（`/orchestrator/...`）、Webhook 与 GitOps 仓库获取事实、触发部署/回滚；RexynDesktop 可将 Devtron Dashboard 作为受管 Web 控制台打开（内置浏览器 / Browser Use），RexynControlPlane 则直接调用 API。
- **分工**：AI 推理、策略与审批、跨云采购、证据与审计在 RexynOps 侧；本项目只做**确定性执行与事实回传**，不内置 RexynOps 的模型与策略，也不替代 Argo CD。
- **契约**：跨边界以 Devtron HTTP API 与 `contracts/error-codes.yaml`（`businessCode`/`params`）为准；RexynOps 不直连 Devtron 数据库。
- **文档**：本仓库的定制与部署细节写在 `RexynDevtron-Develop-Book`；RexynOps 侧的系统设计写在 `RexynOpsProjects/docs/RexynOps-DevDocs`。

**本仓库的角色**：Stack Manager 的集成模块 chart；RexynOps 的能力清单以此为装配来源之一。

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

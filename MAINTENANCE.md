# 仓库维护说明

## 主仓与镜像

- AtomGit `GewisLab/qyro-collaboration` 是唯一代码主仓。
- GitHub `GewisLab/qyro-collaboration` 是公开镜像，用于 Issue、Discussion 和社区可见性。
- 开发提交先推 AtomGit；GitHub 由 `.github/workflows/mirror.yml` 每 6 小时或手动触发同步。
- GitHub 镜像会把 `README.en.md` 复制为默认 `README.md`，中文原文保存为 `README.zh.md`。

## 日常提交

```bash
git push atomgit main
gh workflow run mirror.yml --repo GewisLab/qyro-collaboration
```

不要直接把 GitHub 镜像当作开发主仓。手动同步后检查：

```bash
gh run list --repo GewisLab/qyro-collaboration --workflow mirror.yml --limit 3
```

## Issue 维护

GitHub 与 AtomGit 的 Issue 不会自动同步，需要分别维护：

- 社区协作者和资源支持：GitHub Issue + 对应 AtomGit Issue（外部协作者仅需 AtomGit 权限，无须 GitHub 写权限）；
- 工程闭环与门禁内核：`GewisLab/qyro-ascend-loop`（纯 Python stdlib，本地 Hook 与 AtomGit CI 共用，大文件同仓走 Git LFS）；
- 官方技术讨论：AtomGit `QyroTech/primebot_rl_mjlab` 与 GitHub `QyroTech/qyro_rl_mjlab`；
- 实现代码：`GewisLab/qyro-ascend`；
- PR 先确认上游意愿，再由 Maintainer 控制面按临时 fork 逐字节对齐提交。

当前公开入口：

- 协作支持：https://github.com/GewisLab/qyro-collaboration/issues/1
- 输入契约任务：https://github.com/GewisLab/qyro-collaboration/issues/2
- 非 reset 对账：https://github.com/GewisLab/qyro-collaboration/issues/3
- 性能口径：https://github.com/GewisLab/qyro-collaboration/issues/4
- 工程闭环（Q-Loop）：https://atomgit.com/GewisLab/qyro-ascend-loop （镜像：https://github.com/GewisLab/qyro-ascend-loop）
- 无 Docker 一键环境（原 `q1-docker`）：https://atomgit.com/GewisLab/qyro-env （镜像：https://github.com/GewisLab/qyro-env）
- 官方 Ascend 后端讨论（AtomGit）：https://atomgit.com/QyroTech/primebot_rl_mjlab/issues/1
- 官方 benchmark schema 提案（AtomGit）：https://atomgit.com/QyroTech/primebot_rl_mjlab/issues/2
- 官方 DevicePlan 提案（GitHub）：https://github.com/QyroTech/qyro_rl_mjlab/issues/1
- 官方中立契约包 PR（GitHub）：https://github.com/QyroTech/qyro_rl_mjlab/pull/2

## 发布边界

- 不在公开 Issue 中分享密钥、token 或私有数据。
- 不把 Warp CPU 重放称为 NPU 物理对齐。
- 不把算子级结果称为端到端验收。
- 机构算力或赞助通过正式渠道沟通。
- GitHub 联系方式使用 [@hackerjackL](https://github.com/hackerjackL)。

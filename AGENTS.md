# Antigravity Manager Fork 约定

- `main` 为干净上游镜像，生产定制分支为大写 `MINE`。升级择优保留有效定制，按职责整理，不固定提交数；历史重写须在授权范围用精确 lease 保全旧提交。[Fork 流程](FORK_DEPLOYMENT.md)
- 复用公共入站 Gemini IR 与处理核心，协议差异留在对应 adapter/mapper；不为单一错误复制整条链，也不强行把出站差异塞进公共核心。[协议说明](request_transform.md)
- GUI、headless 和 CLI 共用配置含义；新增超时、预算、映射等复用配置源，必要设置在各界面一致可达。保留跨平台兼容、原作者归属和真实提交证据。复用公共链路与配置；读写限定范围，大数据分批或流式处理，无变化不重复写入。循环、缓存和后台任务有预算、容量及退出条件；性能改动用同工作量证据核验。
- 界面复用现有组件；行为或发布变化更新对应文档，版本发布按[发布指南](docs/RELEASE_GUIDE.md)。普通修改不强加全量矩阵，也不为开始工作追加不必要审批。
- canonical 源码为 `/root/Antigravity-Manager`。推 `MINE` 后复用 `mine-container.yml` 原请求；部署沿[现有更新器](deploy/auto-update/README.md)，核验完整 SHA/digest、锁、数据和健康。源码同步与生产切换分别报告。

## 验证与收尾

- 依赖安装、编译及构建只用 GitHub-hosted CI，本机仅做轻量检查与已有制品验证。检查与风险相称，复用缓存及同一制品，不设统一时长；不影响构建/运行且无必需检查的纯文档变更不跑发布构建。
- 提交前审查最终差异；需要 CI 时用 `gci build <workflow> --ref <branch>` 跟随原请求。发布核对完整 SHA、摘要、正式锁和健康。成果保全且无活动引用后清理任务分支、工作树及临时资料；保护业务数据、凭据和有效恢复组。

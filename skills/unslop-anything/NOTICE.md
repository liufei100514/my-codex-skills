> **来源与版本（本地记录，不修改上游内容）**
> - 上游：`erkamyaman/unslop-anything`（1,868★，MIT，npm 包 `unslop-anything@3.4.0`）
> - 安装：`npx unslop-anything --dir <skills 目录>`（2026-12-02 装）
> - 更新：重跑同一条命令覆盖本目录即可；本目录**不要手改**上游文件，本地补充写在 `NOTICE.md`
> - 纯静态规则扫描：36 条规则，零依赖；`npx unslop-anything detect <路径>` 只读扫描，不改文件
> - 中文触发词：AI 味界面 / 界面像 AI 做的 / 紫渐变 / emoji 当图标 / 空报错文案 / 交互体检 / 可访问性体检 / unslop
> - 已知噪音：`components/ui/*`（shadcn 组件库）会固定刷出 `reduced-motion`、`focus-removed`，只扫业务组件才准
> - 本机实测：成本核算台前端 36 条（9 noticeable）→ 修完 27 条（0 noticeable），`tsc --noEmit` 通过；3D 塔防页面 4 条

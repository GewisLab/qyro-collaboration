# 路线图 / Roadmap

## 阶段一：算子可信度

- [ ] 统一 Tensor、设备、dtype、shape、contiguous、有限值和空批次校验。
- [ ] 固定 Q1 拓扑契约：free root、地址布局、关节轴归一化。
- [ ] 黄金 native 模型与原始 XML 参考分开报告。
- [ ] 从 20/100/500 步轨迹抽取非 reset 状态对账。
- [ ] 缓存版本化和非法输入测试。

验收：同一参考模型、同一输入、逐元素门禁通过；错误输入明确失败。

## 阶段二：无接触混合物理

- [ ] FK → RNEA → explicit integration → obs/reward。
- [ ] 20/100/500 步短轨迹和随机状态测试。
- [ ] 分离纯 kernel、API、分配和传输成本。

验收：无接触场景轨迹误差可控，不静默回退，结果可复现。

## 阶段三：Q1 专用接触与约束

- [ ] 固定脚底碰撞体的接触检测。
- [ ] 固定规模接触 buffer 与多接触测试。
- [ ] pyramidal friction、PGS/Newton、warmstart。
- [ ] 关节限位、执行器与 implicitfast 语义。

验收：单脚、多脚和终止场景稳定；报告收敛率、接触数和长轨迹误差。

## 阶段四：端到端双端验收

- [ ] 同一正式 checkpoint、同动作、多 seed。
- [ ] qpos/qvel/obs/reward/done 与训练吞吐。
- [ ] 通用工具以小 PR 向上游贡献。

验收：在明确容差内一致，不宣称逐位一致或通用物理引擎。

## 阶段五（横向扩展）：联邦式 Q-Loop 与启元全栈（Q1 / T1 / 世界模型 / VLA）

- [x] 标准纯 Python stdlib 闭环内核、G1~G6 门禁、单模型硬隔离红队与 Claude Code/Antigravity/AtomGit CI 适配（`GewisLab/qyro-ascend-loop`）。
- [x] 清理 `qyro-ascend` 旧 `PrimebotTech/*` 引用并统一双平台 `QyroTech/*` 命名 + 新产物 Git LFS 规则。
- [x] **2026-12-27 阶段 Milestone 已合并至 `qyro-ascend/main`**：
  - **GPU（RTX 5090 冻结 6D 黄金包，零回退 CUDA EP）**：Q1（官方 `model_30000.pt` + 随机初始化 + 4 份官方 ONNX，`91,747 env-steps/s` @ 4096 envs）与 T1（`T1-V2.xml` 14-DoF，`12,878 env-steps/s` @ 4096 envs）全部入库 Git LFS。
  - **NPU（Ascend 910B `Ascend910_9382` / CANN 9.2.0）**：完成 N3/N4/N5（修复 ACL OM 推理并通过全部 Q1/T1 ONNX → OM 实卡误差门禁 `<= 2.29e-5`；T1 C++/OpenMP 吞吐 `10,110.54 env-steps/s` @ 2304 envs；Q1 真实 20-iter PPO → ONNX → OM 闭环 `8.34e-7`；134 项离线测试通过）。
  - **下阶段 N6 焦点**：补齐全 NPU 接触/约束求解（`efc_R` 正则化、摩擦锥与 T1 `wheel-spin` 第 500 步稳定性）及 T1 维度泛化 Triton 融合算子。
- [ ] T1（轮足/四足变形）官方 RL 契约接入（当前 `embodiments/t1.py` 按安全原则保持 `obs_dim=None` 锁止）。
- [ ] `PrimeSim` / `SG2Dex` / `steerumi` / `GMR` 适配模板实跑验证。

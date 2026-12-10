# Changelog / 变更日志

本仓库遵循 [Keep a Changelog](https://keepachangelog.com/) 格式，版本号采用 Semantic Versioning。

This project adheres to Keep a Changelog format and Semantic Versioning.

## [0.1.0] - 2026-12-11 (Asia/Shanghai)

### 新增 / Added

- 建立生理医学候选课题仓库：小胶质细胞与经典补体级联（C1q–C3–CR3）介导的发育性突触修剪（Stevens–Barres, Cell 2007；Schafer et al., Neuron 2012；TGF-β 诱导、C3–CR3 吞噬、疾病异常再激活）。
- Created the Physiology or Medicine candidate-topic repository: Microglia and the classical complement cascade (C1q–C3–CR3) in developmental synaptic pruning (Stevens–Barres, Cell 2007; Schafer et al., Neuron 2012; TGF-β induction, C3–CR3 phagocytosis, aberrant reactivation in disease).
- 双语 README（中文 README.md、英文 README.en.md，章节逐条对齐）。
- Bilingual READMEs (Chinese README.md, English README.en.md, section-by-section aligned).
- Lean 4 开放命题 stub（Topic.lean，namespace NobelDaily，`sorry` 为开放目标，未完成证明）。
- Lean 4 open-problem stub (Topic.lean, namespace NobelDaily; `sorry` denotes an open target, proof not completed).
- Lake 构建配置、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- Lake build config, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.

### 说明 / Notes

- 「有望获奖」仅为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- "Candidate" is a topic judgment based on public visibility and influence; it is not an award prediction and does not represent original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` success is not guaranteed, and `sorry` does not mean a completed proof.

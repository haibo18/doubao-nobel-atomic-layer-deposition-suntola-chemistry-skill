# Changelog / 变更记录

## 0.1.0 — 2026-12-10 (Asia/Shanghai)

### Added / 新增

- 初始课题仓库：原子层沉积（ALD）——Suntola 原子层外延（ALE）起源、自限制饱和气—固相半反应与 high-k 栅介质量产应用（Chemistry，化学，薄膜/表面化学与半导体制造）。
- README.md（中文摘要）与 README.en.md（英文摘要，章节逐条对齐）。
- Topic.lean：Lean 4 开放命题占位 stub，namespace NobelDaily；`candidateStatement := True`，证明目标以 sorry 标记，无证明对象。
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- References 节列出可追溯来源：Puurunen 2014《A Short History of ALD》（Wiley/CVD）、ACS Catalysis 2015 ALD 简史与自限制窗口、IEEE Spectrum 2007 Intel 45nm high-k 方案、Millennium Technology Prize 2018 Suntola 获奖页、Aalto University 2025 ALD 报道、MRS Bulletin 2011 ALD 进展综述、Helsinki/ASM ALD CoE 页面，以及 NobelPrize.org 化学奖全列表（避让核对）。

### Notes / 说明

- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。

### Added (English)

- Initial topic repository: Atomic Layer Deposition (ALD) — the Suntola atomic layer epitaxy (ALE) origin, self-limiting saturating gas–solid half-reactions and high-k gate-dielectric mass manufacturing (Chemistry, thin-film / surface chemistry and semiconductor manufacturing).
- README.md (Chinese summary) and README.en.md (English summary, aligned section by section).
- Topic.lean: Lean 4 open-problem placeholder stub, namespace NobelDaily; `candidateStatement := True`, the proof target is marked with sorry and there is no proof object.
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.
- References list traceable sources: Puurunen 2014 "A Short History of ALD" (Wiley/CVD), the ACS Catalysis 2015 ALD history and self-limiting window, IEEE Spectrum 2007 Intel 45nm high-k solution, the Millennium Technology Prize 2018 Suntola winner page, the Aalto University 2025 ALD report, the MRS Bulletin 2011 ALD progress review, the Helsinki/ASM ALD Center of Excellence page, and the NobelPrize.org full Chemistry-prize list (avoidance check).

### Notes (English)

- "Potential laureate" is a selection judgment based on public visibility and influence; it is not a prize prediction and does not represent original research.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof.

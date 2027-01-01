# Ki-rara/actions — Armbian 适配编排仓库

专门用于**编译 Armbian**与**适配项检查**的独立仓库。所有工作流一律 `workflow_dispatch`
（仅手动触发），任何提交与编译触发都由仓库主人审批执行——不含任何 push/PR 自动触发器。

## 工作流一览

| 工作流 | 作用 | 手动触发参数 |
| --- | --- | --- |
| `build-armbian` | 完整 Armbian 编译 + GitHub Release 发版 | 设备/发行版/桌面等级/桌面环境/build 分支/内核分支/备注 |
| `check-dtb` | 板级 DTS 编译 → DTB + fdtget 红线断言 + round-trip | 内核分支/dts 文件 |
| `check-idbloader` | idbloader(SPL/TPL) 编译 + 体积红线 + 无用存储模块审计 | u-boot 分支/defconfig |
| `check-uboot` | u-boot.itb 结构红线（0 字节组件）+ Armbian 启动链审计 | u-boot 分支/defconfig |
| `check-kernel` | 内核编译（smoke/image 两档）+ BSP 驱动红线 | 内核分支/模式/.config 来源 |

## 发版规则（build-armbian）

- **标题**：`设备名_UTC+0时间`，例如 `dawei-ai-m5_2026-12-31T22-30-00Z`（同时用作 tag）；
- **正文**：设备名 + 基本情况（渲染 `boards/<设备>.yml`）+ 构建参数表 + 备注（`notes` 入参）；
- **附件**：镜像、images.list、sha256.list、build.info（分支与 commit）；
- **默认参数**：ubuntu 26.04 · mid 桌面 · KDE（可在触发面板改选 debian/ubuntu 各版本与 CLI）。

## 设备适配状态（dawei-ai-m5）

见 `boards/dawei-ai-m5.yml`。适配改动全部放在各仓库**独立分支**（不侵入上游默认分支）：

- `Ki-rara/linux-rockchip @ rk-6.1-rkr7.2-m5` — 板级 DTS（基于 vendor EVB 底版 + 板上运行时 DTS 实测）
- `Ki-rara/u-boot @ m5-adapt-v2024.10` — 裁剪版 defconfig + U-Boot DTS（loader 键保留）
- `Ki-rara/build @ rk3588s-m5-adapt` — 仅新增 `config/boards/dawei-ai-m5.csc`
- `Ki-rara/rkbin` — 不做修改，只提供 BL31/DDR TPL blob

## 推荐验证顺序

1. `check-dtb`（修 DTS：pinctrl/引脚 TODO 项在 fdtget 断言与编译报错中闭环）
2. `check-idbloader` / `check-uboot`（并行，确认体积与启动链）
3. `check-kernel (mode=image)`（BSP 红线：mali/rknpp/rkmpp）
4. 全绿后 `build-armbian`（发版 SD 启动镜像）

## 命名与事实来源

设备为 OEM 定制 RK3588S 盒子（标签 `M5_rk3588s_v21 FS02402`，compat
`rockchip,rk3588s-m5dw-lp4x-v20`，hostname `dawei-ai`）。未检索到公开厂商资料，
按 Armbian `<vendor>-<model>` 命名模式取 `dawei-ai-m5`；全部硬件事实来自
2026-12-31 板上实测（运行时 DTS 提取，见《RK3588S_设备树交接.zip》）。

> AI生成

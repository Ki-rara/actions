# Ki-rara/actions — dawei-ai-m5 Armbian 适配 · CI 与发版中枢

为 **dawei-ai-m5**（RK3588S OEM 盒子）适配 Armbian 的编排仓库：编译 Armbian、
产出内核 deb 缓存与 SD 启动镜像，并维护各适配项的检查编译。所有工作流一律
`workflow_dispatch`（仅手动触发），任何提交与编译触发由仓库主人审批执行——
不含任何 push/PR 自动触发器。

## 工作流一览（当前状态）

| 工作流 | 作用 | 手动触发参数 |
| --- | --- | --- |
| `check-dtb` | 板级 DTS 编译 → DTB + 真实节点路径断言 + round-trip 校验 | 内核分支 / dts 文件 |
| `check-idbloader` | U-Boot 编译 + `mkimage -T rksd` 打包 **idbloader.img**（DDR blob + SPL），体积红线 <4MB + 启动介质审计（无 PCIE/NVMe/SPI/NAND） | u-boot 分支 / defconfig |
| `check-uboot` | U-Boot 编译 + **u-boot.itb / idbloader.img** 生成（armbian spl-blobs 同款流程），FIT 0 字节组件红线 + Armbian 启动链审计（ext4/fat/source）+ adc-keys loader 键检查 | u-boot 分支 / defconfig |
| `build-kernel` | armbian 框架 KERNEL_ONLY 完整编译 linux-image/headers/dtb deb → **BSP 红线把关（通过才发版）** → `kernel-dawei-ai-m5_<UTC>` Release | build 分支 / 发行版（自由输入）/ 备注 |
| `build-armbian` | 完整 Armbian 镜像构建 + 发版；支持**内核 deb 缓存复用**（跳过内核重编译） | 设备 / 发行版 / 桌面 / build 分支 / kernel_debs_release / 备注 |

> 原 `check-kernel` 已并入 `build-kernel`（编译即验证：失败即修、成功即发版，
> BSP 红线内嵌在发版前把关，不再保留独立的中间检查层）。

## 发版规则

**build-kernel**（内核 deb 缓存）：
- **标题**：`kernel-dawei-ai-m5_<UTC+0时间>`（如 `kernel-dawei-ai-m5_2027-01-01T09-30-00Z`）；
- **附件**：linux-image / linux-headers / linux-dtb deb（rk35xx vendor）+ sha256 校验清单；
- **用途**：① 供 build-armbian 复用（见下）；② 板上直接 `dpkg -i linux-*.deb` 升级内核。

**build-armbian**（完整镜像）：
- **标题**：`设备名_UTC+0时间`（如 `dawei-ai-m5_2027-01-01T22-30-00Z`，同时用作 tag）；
- **正文**：设备名 + 基本情况（渲染 `boards/<设备>.yml`）+ 构建参数表（含内核来源标注）+ 备注；
- **附件**：SD 启动镜像（双分区：/boot 512MB ext4 + / ext4）+ 内核 deb + 校验清单；
- **默认参数**：ubuntu-26.04 · mid 桌面 · KDE（可选 ubuntu-24.04 / debian-13 / debian-12、cli/mid/full、kde/gnome/xfce）。

## 内核缓存复用（build-kernel → build-armbian）

build-armbian 触发时 `kernel_debs_release` 参数（默认 `latest`）：
- `latest`：自动定位最近一次 `kernel-*` Release，用 `gh release download` 预取 deb 到
  `output/debs/`——框架检测到同版本包即**跳过内核重编译**（编译后对比 mtime 验证是否生效，
  Release 正文如实标注"内核来源：缓存复用 / 现场编译"）；
- `none`：现场编译内核；
- 版本不匹配时框架自动重编译，天然不会用错版本的内核。

## 推荐流程

1. `check-dtb`（DTS 改动闭环：编译报错与节点断言）
2. `check-idbloader` / `check-uboot`（并行，确认体积、启动链与 loader 键）
3. `build-kernel`（完整内核编译，红线把关后出 deb 缓存 Release；失败读日志闭环）
4. `build-armbian`（`kernel_debs_release=latest` 复用缓存，出首个 SD 启动镜像发版）

## 设备适配状态（dawei-ai-m5）

见 `boards/dawei-ai-m5.yml`。适配改动全部放在各仓库**独立分支**（不侵入上游默认分支）：

| 仓库 | 分支 | 内容 |
| --- | --- | --- |
| `Ki-rara/linux-rockchip` | `rk-6.1-rkr7.2-m5` | 板级 DTS（vendor EVB 底版 + 板上运行时 DTS 实测），GPU 走 **panthor** 开源驱动 |
| `Ki-rara/u-boot` | `m5-adapt-v2024.10` | 裁剪版 defconfig + U-Boot DTS（loader 键保留；无 PCIE/NVMe/SPI/NAND/显示） |
| `Ki-rara/build` | `rk3588s-m5-adapt` | `config/boards/dawei-ai-m5.csc`（fork 内核/U-Boot 源走 **post_family_config hook** 防止 family 覆盖；显式 `BOOT_SOC=rk3588` + `BOOT_SCENARIO=spl-blobs`）+ DTB 裁剪脚本 |
| `Ki-rara/rkbin` | master | 不做修改，只提供 BL31 / DDR TPL blob（check 与框架均用 v1.20_20250926 / v1.48） |

## 关键技术决策（CI 闭环沉淀）

- **U-Boot 打包**：对齐 armbian 框架 rk3588 vendor 场景（spl-blobs）——显式
  `make BL31=<blob> u-boot.itb spl/u-boot-spl.bin u-boot.dtb` + 树内
  `tools/mkimage -n rk3588 -T rksd -d <DDR>:<SPL> idbloader.img`（默认 `all` 目标不含这两件产物）；
- **框架变量覆盖**：family 在 board 之后加载且无条件覆盖 `KERNELSOURCE/BOOTSOURCE` 等，
  fork 地址必须放在 `post_family_config` hook 内才生效；`BOOT_SOC` 无法从
  `dawei_ai_m5_defconfig` 名推导（缺 `rk<数字>`），须显式声明；
- **BSP 红线**：`CONFIG_DRM_PANTHOR` + `CONFIG_ROCKCHIP_RKNPU` +
  `CONFIG_ROCKCHIP_MPP_SERVICE / RKVDEC2 / RKVENC2 / VDPU2 / VEPU2` 必须启用、
  `CONFIG_MALI_BIFROST` 必须关闭（panthor 路线，符号名以 armbian vendor config 为准）；
- **loader 按键**：saradc ch1（按下 ≈0V，阈值 1750µV）按住上电进 rockusb，
  `u-boot,dm-pre-reloc` + `dm-spl` 保证 SPL 阶段可用。

## 命名与事实来源

设备为 OEM 定制 RK3588S 盒子（标签 `M5_rk3588s_v21 FS02402`，compat
`rockchip,rk3588s-m5dw-lp4x-v20`，hostname `dawei-ai`）。未检索到公开厂商资料，
按 Armbian `<vendor>-<model>` 命名模式取 `dawei-ai-m5`；全部硬件事实来自
2026-12-31 板上实测（运行时 DTS 提取，见《RK3588S_设备树交接.zip》）。

> AI生成

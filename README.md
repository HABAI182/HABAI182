# 何百炼 (Bailian He) · hebailian · HABAI182

**何百炼 (Bailian He)** · **hebailian** · 浙江大学（Zhejiang University）· 形式化数学（Lean 4 / Mathlib4）、本地优先文档工具、Live2D 桌面伴侣与开源资料库。

[ORCID](https://orcid.org/0009-0001-2804-6161) · [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.identifiers.identifier%3A0009-0001-2804-6161) · [hebailian@zju.edu.cn](mailto:hebailian@zju.edu.cn) · [B 站主页](https://space.bilibili.com/1605091088) · [桌宠演示](https://www.bilibili.com/video/BV1Pipf6AEQF/)

## 形式化数学（Lean 4 / Mathlib4）

- **[pframe-energy](https://github.com/HABAI182/pframe-energy)**（配套 [pframe-r3-p7](https://github.com/HABAI182/pframe-r3-p7) · [pframe-intervals](https://github.com/HABAI182/pframe-intervals)）· 《Optimal measures for the $p$-frame energy: three two-orbit minimizers on their full exponent intervals》：解决 BGMPV (2022) Table 1 中三组双轨道对偶构型在其整个开区间上的全局最优性与 $\mathbb{RP}^{m-1}/O(m)$ 唯一性——$E_7+E_7^{\ast}$（$\mathbb{R}^7$, $4<p<6$）、正二十面体 + 正十二面体（$\mathbb{R}^3$, $6<p<8$）与 $E_6+E_6^{\ast}$（$\mathbb{R}^6$, $4<p<6$，排除 $p=4$ 附近相变）；含全开区间外向舍入认证（36,171,898 盒、947/947 负控拦截）及三大整数中点 $p=5,7,5$ 的 Lean 4 完整形式化（230 文件、58,317 行、零 `sorry` / 零 `native_decide`）。[Zenodo 预印本（DOI: 10.5281/zenodo.25629019）](https://doi.org/10.5281/zenodo.25629019) · [v1.0.0 Release & PDF](https://github.com/HABAI182/pframe-energy/releases/tag/v1.0.0)
- **[fejes-toth-r3](https://github.com/HABAI182/fejes-toth-r3)** · L. Fejes Tóth 1959 年 $\mathbb{R}^3$ 直线角和问题的 Lean 4 完整形式化：证明一切 Borel 概率测度的积分上界 $\pi/3$、全部 $3 \mid M$ 与全部充分大 $M \ge M_0$ 的离散上界、极值测度完整分类，以及 $d \ge 4$ 三点 PSD 核的无条件严格缺口 No-Go 定理（173 模块、5,634 常量、170/170 `leanchecker` 复核、零 `sorry` / 零 `native_decide`）。[Zenodo 预印本（DOI: 10.5281/zenodo.25618888）](https://doi.org/10.5281/zenodo.25618888) · [v1.0.0 Release & PDF](https://github.com/HABAI182/fejes-toth-r3/releases/tag/v1.0.0)
- **[recht-re-m4](https://github.com/HABAI182/recht-re-m4)** · 《Exact thresholds in the Recht–Ré noncommutative arithmetic–geometric mean inequality for products of at most eight matrices, and failure of the symmetrized inequality》的 Lean 4 完整形式化：确定第一不等式 $m \le 8$ 的全部精确阈值（$n \ge 4, 6, 8, 11, 14$ 与上界 $n \ge 4, 5, 7, 9, 11$）及对称化不等式在 $k = 2$（$n \le 38$ 充要）、一切 $k \ge 61$ 与渐近一切 $k \ge 2$ 的完整刻画（919 文件、8,280 jobs、零 `sorry` / 零 `native_decide`）。[Zenodo 预印本（DOI: 10.5281/zenodo.25621995）](https://doi.org/10.5281/zenodo.25621995) · [v1.0.0 Release & PDF](https://github.com/HABAI182/recht-re-m4/releases/tag/v1.0.0)
- **[lean4-combinatorics](https://github.com/HABAI182/lean4-combinatorics)** · 旋转竞赛图（Carousel Tournaments $T_n$）循环哈密顿圈分解的完整奇数阶分类及其 Lean 4（v4.36.0 / Mathlib4）内核验证与配套论文。[Zenodo 存档（DOI: 10.5281/zenodo.25312700）](https://doi.org/10.5281/zenodo.25312700)

## 工具与资料库

**[PaperForge](https://github.com/HABAI182/paperforge-android)** · 开源 Android 文档扫描与 PDF 工作台：拍照裁边展平、去阴影去透印、离线 OCR、PDF 阅读批注与文字编辑、格式转换。扫描与识别全部在手机本地完成，无账户、无广告、无订阅。[下载最新版 APK（v2.1.5）](https://github.com/HABAI182/paperforge-android/releases/latest) · [更新记录](https://github.com/HABAI182/paperforge-android/blob/main/CHANGELOG.md)

[<img src="https://raw.githubusercontent.com/HABAI182/paperforge-android/main/docs/images/readme-scan-drawing.jpg" width="560" alt="PaperForge 拍照原图与扫描结果对比">](https://github.com/HABAI182/paperforge-android)

**[AI Girls Atlas](https://github.com/HABAI182/ai-girls-atlas)** · AI 娘形象与二创资料库。按角色、作者版本与作品形态整理 DeepSeek、GPT、Claude、Gemini、Grok、Kimi、GLM、Qwen、Seed 等 AI 拟人档案，收录视频与表情包索引、来源核验、逐文件许可与创作模板。

## Live2D 桌宠

**[「启真」](https://github.com/HABAI182/qizhen-companion)** · 名字取自紫金港的启真湖。她会跟着你敲键盘、动鼠标，摸摸头还会弹一下，空闲时轮换校园台词。[Windows 版（v0.3.2）](https://github.com/HABAI182/qizhen-companion/releases/latest)

[<img src="https://raw.githubusercontent.com/HABAI182/qizhen-companion/main/art/desktop-preview.png" width="560" alt="「启真」睁眼与闭眼表情预览">](https://github.com/HABAI182/qizhen-companion)

- **[离火长明](https://github.com/HABAI182/changli-companion)** · Q 版长离和她的小凤凰，支持键鼠互动、17 种表情与透明区域点击穿透。[Windows 0.7.16](https://github.com/HABAI182/changli-companion/releases/tag/v0.7.16) · [macOS 版本](https://github.com/HABAI182/changli-companion/releases/tag/macos-0.7.15-preview.1)
- **[秧秧玄翎](https://github.com/HABAI182/yangyang-xuanling-companion)** · 秧秧和玄翎雀，支持键鼠互动、视线跟随和表情。[Windows 0.3.6 完整版](https://github.com/HABAI182/yangyang-xuanling-companion/releases/tag/v0.3.6) · [PSD / CMO3 源稿](https://github.com/HABAI182/yangyang-xuanling-companion/tree/main/art/source)

这些桌宠都是个人同人作品。素材许可和系统要求见各项目说明。

## 制作流程与实验

- **[Live2D Desktop Pet Skill](https://github.com/HABAI182/live2d-desktop-pet-skill)** · 从分层、Cubism 绑定到键鼠互动、原生发行与宣传片的完整制作流程。[下载 v3.4.0](https://github.com/HABAI182/live2d-desktop-pet-skill/releases/latest)
- **[Live2D Automation](https://github.com/HABAI182/live2d-automation-skill)** · 用 CLI / MCP 检查和验证已有 Cubism 模型。原生写入适配已过期，详见[兼容说明](https://github.com/HABAI182/live2d-automation-skill/blob/main/docs/compatibility.md)。
- **[Minecraft Native Taskmgr](https://github.com/HABAI182/minecraft-native-taskmgr)** · 把 Minecraft 画面送进 Windows 任务管理器的 CPU 热力图（Java 1.21.1 + Fabric）。[v0.2.0](https://github.com/HABAI182/minecraft-native-taskmgr/releases/latest) · [兼容性](https://github.com/HABAI182/minecraft-native-taskmgr/blob/main/COMPATIBILITY-0.2.0.md)

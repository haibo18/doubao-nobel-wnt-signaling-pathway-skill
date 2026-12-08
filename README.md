# Wnt 信号通路与 β-catenin/TCF 调控：发育图案形成、成体干细胞维持与癌变

- 日期 / date: 2026-12-09 02:10 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

Wnt 是一类在多细胞动物中高度保守的分泌型糖蛋白信号家族。Wnt 信号参与胚胎期体轴建立、身体图案形成与细胞命运决定，并在成体组织中维持稳态与成体干细胞的自我更新；其失调与结直肠癌、骨与代谢疾病等多种人类疾病相关。

- **1982 年通路起点**：Roel Nusse 与 Harold Varmus 在加州大学旧金山分校（UCSF）工作期间，从小鼠乳腺肿瘤病毒（MMTV，一种致癌逆转录病毒）诱发的乳腺肿瘤中，定位到共同的前病毒插入位点 *int1*（Nusse & Varmus, 1982, Cell 31(1):99–109, DOI 10.1016/0092-8674(82)90409-3）。后续研究证明 *int1* 与果蝇分段极性突变体 *wingless*（*wg*；Nüsslein-Volhard & Wieschaus, 1980）为同源基因；"Wnt" 即 *Wingless* 与 *Int* 的合称。
- **经典（canonical）Wnt/β-catenin 通路**：Wnt 配体结合细胞表面 Frizzled 受体与 LRP5/6 共受体。在无 Wnt 配体时，APC、Axin、GSK3 与 CK1 组成的"破坏复合体"磷酸化胞质 β-catenin，使其经 β-TrCP 泛素化并被蛋白酶体降解；Wnt 激活后，破坏复合体被招募至细胞膜，β-catenin 在胞内累积并转入细胞核，与 TCF/LEF 转录因子结合，启动靶基因表达。此外还有不依赖 β-catenin 的非经典通路，如 Wnt/平面细胞极性（PCP）与 Wnt/Ca²⁺ 通路。
- **成体干细胞与类器官证据**：Hans Clevers 团队以 Wnt 靶基因 *Lgr5* 为标记，鉴定出小肠与结肠隐窝基底柱状干细胞（Barker 等, 2007, Nature 449:1003–1007, DOI 10.1038/nature06196）；随后证明单个 Lgr5⁺ 干细胞可在缺乏非上皮中胚层龛位的体外条件下，自主建成含全部分化谱系的隐窝-绒毛类器官（Sato 等, 2009, Nature 459:262–265, DOI 10.1038/nature07935）。
- **关键研究者**：
  - **Roel Nusse**（1950-09-09 生于荷兰阿姆斯特丹；荷兰癌症研究所/阿姆斯特丹大学博士 1980；1982 年在 UCSF 随 Varmus 做博士后；1990 年起任斯坦福大学发育生物学教授，1990 年起为霍华德·休斯医学研究所（HHMI）研究员；2010 年当选美国国家科学院院士；2016/2017 年生命科学突破奖；2020 年 Canada Gairdner 国际奖）。
  - **Hans Clevers**（Hubrecht Institute、KNAW 与乌得勒支大学医学中心；2013 年生命科学突破奖；2012 年 Heineken 医学奖；2011 年 Ernst Jung 医学奖）。
  - **Randall Moon**（华盛顿大学，Wnt 信号与转化研究）。
  - **Harold Varmus** 为 *int1* 共同发现者；他已于 1989 年因逆转录病毒致癌基因（*src*）获诺贝尔生理学或医学奖，本仓库仅将其列为共同发现者，不作为候选。
- **认可与状态**：Nusse 获 2017 年生命科学突破奖与 2020 年 Gairdner 国际奖；Clevers 获 2013 年生命科学突破奖与 2012 年 Heineken 医学奖。截至 2026 年 12 月，Wnt 信号通路本身尚未获得诺贝尔奖。

## 待解命题

**核心开放问题**：Wnt 信号如何把可扩散的配体浓度与受体—破坏复合体状态，转化为稳定、可遗传的细胞命运决策？

- 朴素表述：在给定 Wnt 配体水平、受体/共受体表达与细胞分化状态下，β-catenin 核积累与 TCF/LEF 靶基因激活的**阈值、剂量响应曲线与上下文依赖性**（组织类型、分化态、与非经典通路的串扰），尚不能用一组带明确假设边界的可判定条件完全刻画。
- 待形式化的命题骨架：在规定的通路组分与调控假设下，能否把"配体水平 → 受体激活 → 破坏复合体活性 → β-catenin 稳定性 → 核转录输出"这一调控链表达为边界清晰、可校验的命题，并定量刻画阈值、噪声与谱系可塑性对决策的影响。
- 注：本仓库只给出开放命题的形式化占位（stub），不声称上述机制已被证明或定量解决。

## 预期贡献

- **发育生物学**：解释体轴建立、图案形成与干细胞龛位维持的分子逻辑，连接胚胎发育与成体组织更新。
- **医学转化**：为 Wnt 驱动肿瘤（尤其结直肠癌）提供靶点发现方向，如 Porcupine（Wnt 分泌）抑制剂、β-catenin/TCF 干扰、R-spondin/Lgr 轴调控；支撑组织再生与类器官培养体系的优化。
- **形式化与定量建模**：将通路调控逻辑写成可校验命题，为定量系统生物学、通路网络模型检验与药物反应建模提供骨架。

## 局限与风险

- 通路组分、反馈与非经典串扰复杂，不同物种与组织间差异显著；部分调控机制仍未完全解析。
- 诺奖归属存在不确定性：Varmus 已获奖；在世贡献者的划分与是否同授，由诺贝尔委员会判断。Nusse 与 Clevers 各有独立贡献，未必由同一届奖项覆盖。
- 临床转化多处于早期阶段；Wnt 抑制常伴随肠上皮损伤与毒性，耐药与谱系可塑性仍是难题。
- **诚实边界**：本仓库所谓"有望获奖"仅是基于公开研究热度与影响力的选题判断，**不构成获奖预测，也不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，**不保证 `lake build` 通过**；代码中的 `sorry` 不代表证明已完成。

## 关键资料 References

1. Nusse R, Varmus HE. Many tumors induced by the mouse mammary tumor virus contain a provirus integrated in the same region of the host genome. *Cell*. 1982;31(1):99–109. DOI: 10.1016/0092-8674(82)90409-3.
2. Barker N, van Es JH, Kuipers J, Kujala P, van den Born M, Cozijnsen M, Haegebarth A, Korving J, Begthel H, Peters PJ, Clevers H. Identification of stem cells in small intestine and colon by marker gene Lgr5. *Nature*. 2007;449:1003–1007. DOI: 10.1038/nature06196.
3. Sato T, Vries RG, Snippert HJ, van de Wetering M, Barker N, Stange DE, van Es JH, Abo A, Kujala P, Peters PJ, Clevers H. Single Lgr5 stem cells build crypt-villus structures in vitro without a mesenchymal niche. *Nature*. 2009;459:262–265. DOI: 10.1038/nature07935.
4. Clevers H, Nusse R. Wnt/β-Catenin Signaling and Disease. *Cell*. 2012;149(6):1192–1205. DOI: 10.1016/j.cell.2012.05.012.
5. Nusse R, Clevers H. Wnt/β-Catenin Signaling, Disease, and Emerging Therapeutic Modalities. *Cell*. 2017;169(6):985–999. DOI: 10.1016/j.cell.2017.05.016.
6. Stanford Profiles — Roeland Nusse: https://profiles.stanford.edu/roeland-nusse
7. Roche Governance — Hans Clevers: https://www.roche.com/about/governance/ec-bod-former/hans-clevers24
8. Canada Gairdner Awards 2020 Laureate Education Materials: https://www.gairdner.org/docs/default-source/insight-pdf's/canada-gairdner-awards-2020-laureate-education-materials.pdf

## 仓库结构

```
doubao-nobel-wnt-signaling-pathway-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要，章节逐条对齐
├── Topic.lean        # Lean 4 开放命题 stub（namespace NobelDaily）
├── lakefile.toml      # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json 等
└── CHANGELOG.md       # 0.1.0 初始条目，中英双语
```

## 许可 / License

本仓库依据 **Apache-2.0** 许可证发布；详见 LICENSE 或 https://www.apache.org/licenses/LICENSE-2.0 。

# 细胞衰老与衰老细胞清除（Senescence / Senolytics）

- 日期 / date: 2026-12-03 13:08 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved
- 语言 / Languages: [中文 README](./README.md) · [English README](./README.en.md)

## 研究背景

细胞衰老指细胞进入一种基本不可逆的复制阻滞状态，伴随染色质改变、凋亡抵抗、代谢与分泌重编程，并通过衰老相关分泌表型（SASP）释放促炎因子、基质重塑因子等，对周围组织微环境产生旁分泌影响。衰老概念最早由 Leonard Hayflick 与 Paul Moorhead 于 1961 年在体外复制性衰老研究中描述。

关键进展与研究者：

- **Judith Campisi（1948–2024，Buck Institute for Research on Aging）**：1999 年与同事在活体组织中鉴定出衰老细胞标记物 SA-β-gal；参与定义衰老相关分泌表型 SASP（2008 年三组平行研究之一）；2014 年报告可用于体内识别 p16 驱动衰老细胞的 3MR 小鼠模型；为 Unity Biotechnology 的科学创始人之一。其荣誉包括当选美国国家科学院院士、获 Fondation Ipsen 长寿奖、Olav Thon 基金会自然科学与医学国际奖、AFAR Irving S. Wright 杰出成就奖。
- **Jan van Deursen（Mayo Clinic）**：2011 年利用基因技术在早衰小鼠模型中消融 p16INK4A 阳性衰老细胞，延缓组织退化；2016 年在自然衰老小鼠中重复并验证了相似结论，被视为该领域的概念验证。
- **James L. Kirkland（Mayo Clinic）**：2015 年团队在 *Aging Cell* 提出“senolytics（衰老细胞清除剂）”概念，报道首个 senolytic 组合——达沙替尼（dasatinib）联合槲皮素（quercetin，D+Q）；2017 年在 *Nature Communications* 报告 D+Q 可选择性清除特发性肺纤维化（IPF）小鼠的衰老细胞并改善肺功能。
- **临床与拓展路线**：D+Q 已在 IPF、糖尿病肾病、早期阿尔茨海默病等适应证开展小样本 I 期/探索性研究，主要报告安全性与生物学效应信号；另一条路线是工程化 T 细胞，2020 年纪念斯隆·凯特琳癌症中心报告 uPAR-CAR-T 清除肝纤维化模型小鼠衰老细胞（*Nature*），2023 年四川大学华西医院团队报告 NKG2D-CAR-T 在小鼠及非人灵长类体内清除衰老细胞（*Science Translational Medicine*）。

## 待解命题

核心待解问题（朴素表述）：在人体中，选择性清除衰老细胞是否能在不干扰组织修复、创伤愈合与早期肿瘤抑制等生理功能的前提下，降低年龄相关疾病负担、延长健康寿命？

形式化目标（Lean 4 stub，见 `Topic.lean`）：在一个抽象的“衰老细胞负荷—SASP 炎症—组织功能—干预响应”模型中，表述给定干预下衰老细胞负荷与组织功能指标维持在目标区间的性质。当前为 `sorry` 开放目标，并非已完成证明。

尚未解决的难点包括：衰老细胞在组织修复、伤口愈合、胚胎发育与早期肿瘤抑制中具有有益作用，广泛清除可能干扰正常稳态；现有 senolytics 选择性有限，存在脱靶细胞毒性风险；动物模型中的获益尚未完全转化为可重复的临床终点。

## 预期贡献

若衰老细胞负荷与年龄相关疾病之间的因果关系及干预窗口在人体中得到更严格验证，senolytics 或工程化免疫细胞路线可能为慢性炎症、纤维化、代谢与神经退行等年龄相关疾病提供新的治疗范式；SASP 与拮抗多效性（antagonistic pleiotropy）框架也会深化对癌症与衰老关系的理解。

## 局限与风险

- 被列为诺奖轨道候选，是基于公开研究热度、引用影响力与第三方候选清单的选题判断，**不构成获奖预测**，本仓库不报告原创科研成果。
- 临床证据多为小样本 I 期或开放标签探索；部分企业管线未达主要终点（例如 UBX0101 膝骨关节炎 II 期研究未达主要疗效终点），广泛临床获益仍需随机对照研究验证。
- 衰老细胞具有“年轻期有益、老年期有害”的矛盾作用（“好公民、坏邻居”范式），长期、反复清除的安全性与组织特异性尚不清楚。
- 重要代表性研究者 Judith Campisi 已于 2024 年 1 月去世；诺奖通常不授予已故者，奖项归属与候选资格存在不确定性，本仓库不就获奖人选作任何断言。
- 云端运行环境无 Lean 工具链与预构建 Mathlib 缓存，`Topic.lean` 仅限于核心库可表达范围，**不保证 `lake build` 通过**；`sorry` 不代表已完成证明。

## 关键资料 References

1. 四川大学学报（医学版）：衰老细胞驱动的炎症放大网络；senolytics（D+Q、Navitoclax、FOXO4-DRI、非瑟酮等）与临床转化挑战，UBX0101 膝骨关节炎 II 期未达主要终点。 https://ykxb.scu.edu.cn/article/doi/10.12182/20260760511
2. 澎湃新闻：2015 年 Kirkland 团队在 *Aging Cell* 首创 senolytics 概念与 D+Q；2017 年 *Nature Communications* IPF 小鼠研究；细胞衰老与 SASP 背景。 https://m.thepaper.cn/baijiahao_15754714
3. 界面新闻：van Deursen 2011 年早衰小鼠基因消融衰老细胞、2016 年自然衰老小鼠重复；Unity Biotechnology 由来；健康寿命与寿命区分。 https://www.jiemian.com/article/2593371.html
4. PNAS 纪念文章：Campisi 与 SA-β-gal（1999）、SASP、3MR 小鼠（2014）、senolytics/senomorphics 概念框架。 https://www.pnas.org/doi/pdf/10.1073/pnas.2406477121
5. Wikipedia: Judith Campisi（1948–2024），Buck Institute，细胞衰老与 SASP；Fondation Ipsen 长寿奖、Olav Thon 基金会奖。 http://www.shturl.cc/09aac2841c0c0686389011c2518495ea
6. 大众网健康：CAR-T 清除衰老细胞路线；2020 年 MSK uPAR-CAR-T（*Nature*）；2023 年华西 NKG2D-CAR-T（*Science Translational Medicine*）。 http://health.dzwww.com/jkxw/cyyw/202611/t20261103_18264508.htm
7. MDPI Pharmaceuticals：D+Q 在 IPF、糖尿病肾病、早期阿尔茨海默病 I 期研究中的剂量、安全性与生物标志物信号。 https://www.mdpi.com/1424-8247/17/1/70/pdf?version=1704339003
8. 中国科学院：2025 年诺贝尔生理学或医学奖授予外周免疫耐受（Blum、Ramsdell、坂口志文），本课题与该已获奖方向区分。 https://www.cas.cn/kj/202510/t20251007_5084594.shtml

## 仓库结构

```
├── README.md          # 中文摘要
├── README.en.md      # 英文摘要
├── Topic.lean        # Lean 4 开放目标 stub
├── lakefile.toml
├── lean-toolchain
└── CHANGELOG.md
```

## 许可

文档与代码以 Apache-2.0 许可分发。Lean 4 与 Mathlib 归各自权利人所有。

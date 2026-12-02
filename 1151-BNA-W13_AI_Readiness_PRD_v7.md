# 1151-BNA-W13_AI_Readiness — PRD

## 1. Goal / 目標
Convert the W13 class survey into a bilingual, evidence-based BI infographic for the instructor and students. Assess PRD understanding, paid AI adoption and self-assessed product development capability; not actual proficiency.

## 2. Input and cleaning / 資料處理
Source: `1151-W13 BNA-b3uxpfd9-20261202-1047.csv` (2026-12-02). 62 records, 21 threads, 20 students and one instructor. Join by Question #; use Content rather than platform Answer #. Normalize group prefixes; replace names with group-local IDs in outputs. Q10: Q3 mislabeled A2, use A3=3 and A2=1. Q17 Amelia: user confirmed A1=4, A2=2, A3=3. Q18 ChianYuan: user confirmed A3=4; final 4/0/4. Q20 Brian: user confirmed 3/0/3; duplicate A2=0 retained once. No imputation. Instructor excluded from student statistics.

## 3. Requirements / 規格
- Static SVG, 1600 × 2700 viewBox, warm taupe background #D7C4BB, ivory panels #F7EFE9, dark brown text #382A26, muted brown chart series #80594B / #A36F60 / #574039, bilingual labels, browser/SPA embedding, no external scripts or assets.
- KPI cards, distributions, paired gap, Spearman correlations, group comparison, anonymous group heatmaps, instructor benchmark, insights, recommendations and source notes.
- No student names in SVG; group-local IDs are pseudonyms. Classroom-only distribution.
- A1/A3 scale 1–5; A2 count of paid subscriptions; paid adoption = A2>0. Gap = A3−A1 on complete pairs. Correlations pairwise complete, descriptive only. Group means use available answers.

## 4. Workflow / 流程
Read CSV → normalize and validate → apply confirmed corrections → calculate statistics → render SVG → verify values and XML.

## 5. Acceptance checks / 驗收
20 students; A1/A2/A3 n=20. Means A1=3.75, A2=1.20, A3=3.65. Paid adoption 12/20 = 60%. Paired gap -0.10, n=20. Instructor 5/4/5. All 20 student responses complete after user corrections. All anonymous rows match cleaned data. SVG XML parses; no external resources.

## 6. Risks and interpretation / 限制
Small classroom convenience sample, self-report, ordinal scales, no causal inference. Paid subscription is not usage intensity or spending. Group comparisons are descriptive, not rankings. Font rendering depends on local CJK font availability. No public hosting or interactive SPA is included.

## 7. Recommendations / 建議
Practice PRD-to-product tasks, use shared demonstrations and evaluate actual outputs with a rubric; do not infer that buying subscriptions improves ability.


## 8. V6 visualization and analysis
Warm taupe cards with layered soft shadows; three distributions, signed paired gap, subscription strata, readiness matrix (4–5 high), bubble counts, Spearman coefficients, group means and score dots, group-local heatmaps, actionable insights. A2 uses separate 0–4 color scale. Group sample SD is descriptive. IDs follow source order within group; no mapping exported.

## 9. Recomputed evidence
Negative gaps: 6/20; mean absolute gap 0.50; large gaps (absolute ≥2): 1/20.
- 實作導向: 1
- 整合型: 9
- 基礎發展: 5
- 知識導向: 5

Spearman:
          a         b         c
a  1.000000  0.509608  0.357398
b  0.509608  1.000000  0.044878
c  0.357398  0.044878  1.000000

Recommendations are hypotheses for learning support, not causal findings. Verify using completed artifacts, task success and rubric scores. SVG XML and PNG rendering checked; cross-browser testing not performed.


## V7 版面修訂
第08區改為2×2獨立組別卡片，增加標題間距及圖表寬度；畫布1600×3090，其餘區塊下移390 px。保留原統計數據與匿名編號。

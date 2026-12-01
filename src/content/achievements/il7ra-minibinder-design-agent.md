---
title: "面向人 IL-7Rα 的 minibinder 从头计算设计方法"
date: 2026-12-01
type: article
---

*长江杯 2026 全球 AI 蛋白质设计挑战赛 · 方法学与工程实践*

**摘要。** 针对人 IL-7Rα 胞外域，我们设计了一套单链 minibinder 的从头计算流程。在热点选择阶段，流程结合天然配体及已发表结合体的界面先验与多方法表面预测，排除包埋区域与潜在糖基化位阻后，确立两个互补热点入口。在生成与筛选阶段，流程将热点探索与固定热点优化分开处理：探索期以分阶段 AlphaFold 3 复折叠和局部结构修复筛出稳定姿态；热点锁定后，候选再接受多模型盲复折叠共识、界面物理能量与冻结参考库新颖性三项正交审查，并按生成谱系控制优化预算。在后优化阶段，我们利用多种子 ESMFold2 排序分流，在固定骨架上用 SolubleMPNN 重设计表面残基以保护界面与折叠核心，仅对排序达标变体补齐多模型与静态界面证据。

**关键词。** IL-7Rα；minibinder；从头蛋白质设计；热点选择；多模型复折叠；表面重设计。

## 1　靶点结构分析与热点确立

赛题靶标为人 IL-7Rα 胞外域 Glu21 至 Asp239<sup><a href="#ref-1">[1, 2]</a></sup>。为统一各计算模块的几何基准，我们以 AlphaFold canonical v6 坐标作为计算构建体<sup><a href="#ref-4">[4]</a></sup>，并参照人 IL-7 与 IL-7Rα 复合物晶体结构 PDB: 3DI3 链 B 的第 37 至 229 位残基确立刚体叠合核心，剔除序列不匹配的 I66T 位点，避免柔性末端干扰姿态评估<sup><a href="#ref-3">[3]</a></sup>。

热点定位结合了已知界面先验与表面计算（图 1）。我们先将 PDB: 3DI3 中的天然 IL-7 接触面及已发表 minibinder 复合物 PDB: 7OPB 的结合足迹映射到统一坐标系<sup><a href="#ref-3">[3, 11, 12]</a></sup>。两者在 L100、I102、Y212 与 K214 处重叠，为主结合面提供了直接的界面先验。接着，我们在靶标共同可接近表面上并行运行 ISPRED4、ScanNet 与 MaSIF-site 三种预测工具，取各方法相对排名前 20% 的残基，按空间邻域聚为候选片区<sup><a href="#ref-13">[13–15]</a></sup>。

随后，我们在天然结构中筛查这些候选片区，剔除包埋位点、候选 N-糖基化位点及已解析糖链周边的位阻区域，以及临近坐标边界或需修复侧链的位点。已知接触位点另以受体孤立态与复合态的溶剂可及面积变化及 FoldX 界面突变计算复核；数据缺失区域保留缺测标记，不作外推。具体过滤阈值见表 2。结合界面先验与局部几何，最终确立两组互补热点池：主入口 Site A 位于双域肘部的天然配体接触区并获 7OPB 支持，首轮导航热点为 I102、Y212、K214，候选池含 L100、I102、G103、K158、Y212 与 K214；备用入口 Site B 位于 V138 邻域，候选池为 R140、Y224 与 Y225，提供另一条接近路径。

<figure style="margin:1.75rem 0;">
  <img src="/images/il7ra-minibinder/fig1-target-hotspots.svg" alt="图 1 IL-7Rα 靶标构建体与候选热点" width="1450" height="938" loading="lazy" style="display:block;margin:0 auto;width:100%;height:auto;border:1px solid #e2e8f0;padding:4px;background:#ffffff;">
  <figcaption>图 1　IL-7Rα 靶标构建体与候选热点区域。两视角基于 AlphaFold canonical v6 计算构建体的 Cα 坐标绘制并标注 UniProt 全长编号；浅灰虚线示柔性末端，空心圆点示序列模体候选 N-糖基化位点，图中未建模糖链；底部标尺标示 PDB: 3DI3 链 B 第 37 至 229 位的参考对齐核心。</figcaption>
</figure>

## 2　双阶段设计流程：热点探索与固定热点优化

从头设计需要平衡热点搜索广度与多模型验证成本，因此我们将流程分为热点探索与固定热点优化两个阶段，按结构证据逐级投入算力（图 2）。

### 2.1　热点探索与分阶段初筛

在选定表面与热点约束下，我们用 RFD4 从头生成候选骨架与序列，并在入口跳过重复序列<sup><a href="#ref-5">[5]</a></sup>。初筛采用分阶段 AlphaFold 3 复折叠，避免在早期不稳定构象上耗费过多算力<sup><a href="#ref-6">[6]</a></sup>。每个新生成或换热点后重生成的候选先做单次复折叠，同时检验复合物姿态与结合蛋白单体折叠质量；只有达到通过或可局部修复标准，才扩展至三个独立随机种子，并按靶标核心对齐后的姿态一致性综合判定，合格支持对要求结合蛋白 Cα RMSD 不超过 2.0 Å。

通过探索期判定的候选立即锁定当前热点并进入下一阶段；存在局部几何偏差的候选，用部分扩散做局部修复，再跑完整三种子复折叠复验；若探索分支未能收敛或局部修复耗尽预算，则在同一目标表面上换用未尝试的合法热点组合重新生成，直至组合或探索预算耗尽。

### 2.2　固定热点优化与多模型正交验证

热点锁定后，候选接受跨模型姿态共识、静态界面性质与序列新颖性三项正交审查。首先，为排除单一预测模型的偏置，我们在不输入生成期热点和姿态先验的盲复折叠条件下，分别用 Protenix v2、OpenDDE 与 ESMFold2 各运行三个固定种子，按统一规则取代表结构组成九结构集合，完成全部 36 组两两比较<sup><a href="#ref-7">[7]</a></sup>。每对结构先按映射一致的靶标核心 Cα 刚体叠合，再计算结合蛋白 Cα RMSD，以及重原子距离不超过 5.0 Å 的界面接触交并比 IoU。

同时，基于 AlphaFold 3 代表复合物，我们用 PyRosetta InterfaceAnalyzer 的 ref2015 能量函数计算界面分离自由能代理项 dG_separated 与界面诱导埋藏未饱和氢键数 δBUN，并评估结合蛋白的空间聚集倾向分数 SAP<sup><a href="#ref-8">[8]</a></sup>。此外，序列还须对照团队冻结的同靶点参考集及公开序列索引核查相似性与设计谱系<sup><a href="#ref-1">[1]</a></sup>。

对照表 1 判据，三项指标均达标的候选予以保留；有局部缺陷但可改进的候选，按具体问题分别用部分扩散局部精修或 SolubleMPNN 修复表面序列，生成的子代须重新通过完整三种子 AlphaFold 3 验证，才能再次进入多模型复核<sup><a href="#ref-9">[9]</a></sup>；跨模型姿态分歧过大的分支则直接终止。同一初始生成谱系共享尝试次数和连续无改善停止预算，技术性缺测单独补齐证据，不计为科学失败。图 2 标示的初始种子配额与尝试上限均属该版策略参数，并非已经完成的实际计算量。

<figure style="margin:1.75rem 0;">
  <img src="/images/il7ra-minibinder/fig2-workflow.svg" alt="图 2 热点探索与固定热点优化双环计算工作流" width="1600" height="960" loading="lazy" style="display:block;margin:0 auto;width:100%;height:auto;border:1px solid #e2e8f0;padding:4px;background:#ffffff;">
  <figcaption>图 2　热点探索与固定热点优化双环计算工作流。左侧展示基于 RFD4 生成、分阶段 AlphaFold 3 复折叠、局部扩散修复与同表面换热点的探索环路；右侧展示热点锁定后的多模型正交评价与局部优化闭环。图内配额与尝试上限均为策略参数，不代表已完成的计算量。</figcaption>
</figure>

<div class="not-prose" style="margin:1.5rem 0;">
  <p style="margin:0 0 0.5rem;font-size:0.9375rem;font-weight:700;color:#0f172a;">表 1　固定热点验证阶段的核心判据与终止条件</p>
  <table style="width:100%;max-width:100%;table-layout:fixed;overflow-wrap:anywhere;border-collapse:collapse;font-size:0.875rem;line-height:1.6;color:#334155;border-top:1.5px solid #0f172a;border-bottom:1.5px solid #0f172a;">
    <thead>
      <tr>
        <th style="text-align:left;padding:0.5rem 0.5rem;font-weight:700;color:#0f172a;border-bottom:1px solid #0f172a;width:20%;">评价维度</th>
        <th style="text-align:left;padding:0.5rem 0.5rem;font-weight:700;color:#0f172a;border-bottom:1px solid #0f172a;width:39%;">高质量候选判据</th>
        <th style="text-align:left;padding:0.5rem 0.5rem;font-weight:700;color:#0f172a;border-bottom:1px solid #0f172a;width:41%;">终止与优化分流原则</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">跨模型姿态共识</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">三模型九结构 36 对比较中，最大靶标对齐 Cα RMSD &lt; 2.0 Å，最小界面接触 IoU ≥ 0.65</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">单对 RMSD 超过 4.0 Å 即超出修复范围；至少两个同编号种子跨模型分歧超过 4.0 Å 则终止</td>
      </tr>
      <tr>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">静态界面与表面性质</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">基于 ref2015 计算 dG_separated &lt; −35 REU，SAP ≤ 60，δBUN ≤ 20</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">未达高质量门槛且未触发高分歧终止者，综合姿态、能量与表面指标进入局部扩散、序列修复或停止</td>
      </tr>
      <tr>
        <td style="padding:0.5rem;vertical-align:top;">冻结参考库新颖性</td>
        <td style="padding:0.5rem;vertical-align:top;">通过冻结参考库计算审查</td>
        <td style="padding:0.5rem;vertical-align:top;">以覆盖率 ≥ 80% 且序列一致性 &gt; 70% 为阻断条件之一，同步核查设计谱系</td>
      </tr>
    </tbody>
  </table>
</div>

## 3　候选后优化与表面可开发性改进

通过前期验证的候选虽有较稳定的预测结合界面，表面仍可能暴露疏水斑块，或在游离态与结合态之间出现构象偏移。为了在不显著增加多模型计算量的前提下改善这些问题，后优化阶段先以多种子 ESMFold2 排序分流，再做表面重设计与全证据复核（图 3）。

亲本来自两条路径。对已通过前期验证的亲本，我们先检查游离态与结合态构象偏移、表面暴露疏水斑块及可编辑位点，存在表面问题的候选直接进入常规重设计；同时用新版靶标多序列比对运行三种子 ESMFold2，分别取双向界面预测误差得分 ipSAE_min 与 ipSAE_max 的中位数排序，为任一榜排名前列的亲本额外生成变体<sup><a href="#ref-7">[7, 10]</a></sup>。对历史未通过亲本，则沿用已有三种子分数并标明比对版本，不对历史候选统一重跑新版多序列比对；只有综合排名前列的亲本才会复核原失败原因并择优召回。

表面重设计用 SolubleMPNN 在固定骨架上做约束采样，保护结合界面、疏水核心与低置信位点<sup><a href="#ref-9">[9]</a></sup>。可编辑表面位点需同时满足远离靶标界面、游离态与结合态均有足够溶剂暴露以及局部预测置信度达标等要求，定量标准见表 2。所有新变体统一用新版靶标多序列比对跑三种子 ESMFold2；只有双向 ipSAE 中位数达到对应榜单前列门槛，才补齐 OpenDDE、Protenix v2、PyRosetta 静态界面指标及冻结参考库新颖性全套证据。复核达标的变体予以保留，其余分支记录结果后终止。

<figure style="margin:1.75rem 0;">
  <img src="/images/il7ra-minibinder/fig3-post-optimization.svg" alt="图 3 候选后优化与多模型证据复核流程" width="1510" height="810" loading="lazy" style="display:block;margin:0 auto;width:100%;height:auto;border:1px solid #e2e8f0;padding:4px;background:#ffffff;">
  <figcaption>图 3　候选后优化与多模型证据复核流程。左侧与右侧分别示通过亲本与历史未通过亲本的入选路径，经 SolubleMPNN 约束表面重设计与三种子 ESMFold2 排序分流后，仅对达标变体补齐三模型九结构、PyRosetta 静态界面评分及新颖性复核。</figcaption>
</figure>

<div class="not-prose" style="margin:1.5rem 0;">
  <p style="margin:0 0 0.5rem;font-size:0.9375rem;font-weight:700;color:#0f172a;">表 2　靶点表面筛查与候选后评价关键定量参数</p>
  <table style="width:100%;max-width:100%;table-layout:fixed;overflow-wrap:anywhere;border-collapse:collapse;font-size:0.875rem;line-height:1.6;color:#334155;border-top:1.5px solid #0f172a;border-bottom:1.5px solid #0f172a;">
    <thead>
      <tr>
        <th style="text-align:left;padding:0.5rem;font-weight:700;color:#0f172a;border-bottom:1px solid #0f172a;width:19%;">分析阶段</th>
        <th style="text-align:left;padding:0.5rem;font-weight:700;color:#0f172a;border-bottom:1px solid #0f172a;width:22%;">评估项目</th>
        <th style="text-align:left;padding:0.5rem;font-weight:700;color:#0f172a;border-bottom:1px solid #0f172a;width:59%;">定量标准与处理方式</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td rowspan="2" style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">靶点表面筛查</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">多方法表面聚类</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">ISPRED4、ScanNet 与 MaSIF-site 各自相对前 20%，按约 12 Å 的 Cα 邻域聚类</td>
      </tr>
      <tr>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">暴露度与位阻过滤</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">过滤天然 SASA &lt; 20 Å²、距糖基化锚点或已解析糖链约 12 Å 内及边界待修位点；结合 ΔASA 与 FoldX 复核已知接触</td>
      </tr>
      <tr>
        <td rowspan="3" style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">后评价体检</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">游离与结合态构象偏移</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">游离态与结合态结合蛋白 Cα RMSD &gt; 1.5 Å 标记待复核</td>
      </tr>
      <tr>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">表面可编辑位点</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">距靶标 ≥ 8 Å；游离态与结合态相对 SASA 均 ≥ 0.25；游离态与结合态 Cα pLDDT 均 ≥ 70</td>
      </tr>
      <tr>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">大疏水斑块判定</td>
        <td style="padding:0.5rem;vertical-align:top;border-bottom:1px solid #e2e8f0;">至少 2 个残基，且游离态非极性侧链暴露面积 ≥ 60 Å²</td>
      </tr>
      <tr>
        <td style="padding:0.5rem;vertical-align:top;">后优化排序</td>
        <td style="padding:0.5rem;vertical-align:top;">靶标多序列比对版本</td>
        <td style="padding:0.5rem;vertical-align:top;">新版 1,022 条靶标 MSA 用于通过亲本与全部新生成变体；历史未补齐亲本沿用 316 条旧 MSA 并标注来源</td>
      </tr>
    </tbody>
  </table>
</div>

## 4　「江流 Agent」工作台与远端计算接口

### 4.1　工作台与团队协作

为了让团队能一起运行和复核这套流程，我和队友做了「江流 Agent」工作台。队友搭建了浏览器界面和 MCP 工具接入，并开发了 Windows、Linux 桌面入口。我参与把比赛工作流接进工作台，让团队可以按批次查看进度、回看作业记录，并定位需要人工检查的步骤。

### 4.2　任务跟踪与远端计算接口

工作台负责跟踪任务，耗时的模型计算通过 HTTP API 交给实验室服务器。服务受理任务后返回作业编号，工作台用它查询状态、核对回执并收取结果。遇到断线或本地重启时，先确认原任务在服务器上的状态，再决定继续等待、取回结果或重新提交。这样，团队能区分需要继续跟进的作业和真正需要重跑的作业。

## 参考文献

<ol style="list-style:none;padding-left:0;margin:0;font-size:0.9rem;line-height:1.7;color:#475569;">
  <li id="ref-1" style="margin-bottom:0.4rem;">[1] 长江杯 2026 全球 AI 蛋白质设计挑战赛官网与赛题. <a href="https://aiprotein.sjtu.edu.cn/?lang=en">https://aiprotein.sjtu.edu.cn/?lang=en</a></li>
  <li id="ref-2" style="margin-bottom:0.4rem;">[2] UniProtKB P16871: Human IL-7Rα (CD127). <a href="https://www.uniprot.org/uniprotkb/P16871/entry">https://www.uniprot.org/uniprotkb/P16871/entry</a></li>
  <li id="ref-3" style="margin-bottom:0.4rem;">[3] RCSB PDB 3DI3: Human IL-7 / IL-7Rα complex. <a href="https://www.rcsb.org/structure/3DI3">https://www.rcsb.org/structure/3DI3</a></li>
  <li id="ref-4" style="margin-bottom:0.4rem;">[4] AlphaFold Protein Structure Database: P16871 (Canonical v6). <a href="https://alphafold.ebi.ac.uk/entry/P16871">https://alphafold.ebi.ac.uk/entry/P16871</a></li>
  <li id="ref-5" style="margin-bottom:0.4rem;">[5] RFD4-Proteina. <a href="https://rfd4-proteina.org/">https://rfd4-proteina.org/</a></li>
  <li id="ref-6" style="margin-bottom:0.4rem;">[6] AlphaFold 3. <i>Nature</i>. <a href="https://doi.org/10.1038/s41586-024-07487-w">https://doi.org/10.1038/s41586-024-07487-w</a></li>
  <li id="ref-7" style="margin-bottom:0.4rem;">[7] ESMFold2、Protenix v2 与 OpenDDE 技术补充. <a href="https://assets.claude.com/e96b5807039a88168733d9687afe41dfbbd5de13.pdf">https://assets.claude.com/e96b5807039a88168733d9687afe41dfbbd5de13.pdf</a></li>
  <li id="ref-8" style="margin-bottom:0.4rem;">[8] Rosetta InterfaceAnalyzer Documentation. <a href="https://docs.rosettacommons.org/docs/latest/application_documentation/analysis/interface-analyzer">https://docs.rosettacommons.org/docs/latest/application_documentation/analysis/interface-analyzer</a></li>
  <li id="ref-9" style="margin-bottom:0.4rem;">[9] SolubleMPNN. <i>Nature</i>. <a href="https://doi.org/10.1038/s41586-024-07601-y">https://doi.org/10.1038/s41586-024-07601-y</a></li>
  <li id="ref-10" style="margin-bottom:0.4rem;">[10] ipSAE (Dunbrack Lab). <a href="https://github.com/DunbrackLab/IPSAE">https://github.com/DunbrackLab/IPSAE</a></li>
  <li id="ref-11" style="margin-bottom:0.4rem;">[11] RCSB PDB 7OPB: IL-7Rα 与已发表 minibinder 实验复合物. <a href="https://www.rcsb.org/structure/7OPB">https://www.rcsb.org/structure/7OPB</a></li>
  <li id="ref-12" style="margin-bottom:0.4rem;">[12] IL-7Rα 结合面设计研究. <i>Advanced Science</i>. <a href="https://doi.org/10.1002/advs.202502015">https://doi.org/10.1002/advs.202502015</a></li>
  <li id="ref-13" style="margin-bottom:0.4rem;">[13] ISPRED4. <i>Bioinformatics</i>. <a href="https://academic.oup.com/bioinformatics/article/33/11/1656/2953248">https://academic.oup.com/bioinformatics/article/33/11/1656/2953248</a></li>
  <li id="ref-14" style="margin-bottom:0.4rem;">[14] ScanNet. <i>Nature Methods</i>. <a href="https://doi.org/10.1038/s41592-022-01490-7">https://doi.org/10.1038/s41592-022-01490-7</a></li>
  <li id="ref-15" style="margin-bottom:0.4rem;">[15] MaSIF. <i>Nature Methods</i>. <a href="https://doi.org/10.1038/s41592-019-0666-6">https://doi.org/10.1038/s41592-019-0666-6</a></li>
</ol>

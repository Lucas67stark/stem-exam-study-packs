---
title: 大学物理：电磁学 + 波动光学 期末必考 10 大模型双链急救笔记
course: 大学物理（下）
semester: 2026 期末冲刺
tags:
  - 大学物理
  - 电磁学
  - 波动光学
  - 期末复习
  - Anki配套
interactive_lab: https://learn.sqzai.top/lab
workbench: https://learn.sqzai.top/login?from=obsidian
---

# 大学物理：电磁学 + 波动光学 期末必考 10 大模型（Obsidian 双链地图）

> [!tip] 在线可拖动微实验 & 配套急救包
> - **免登录物理动态实验台**：[LearnFlow 微实验大厅](https://learn.sqzai.top/lab)（涵盖 [[杨氏双缝干涉]] `/lab/doubleslit`、[[磁场放缩圆与旋转圆]] `/lab/magnetic-circle`、[[RC与RL暂态电路]] `/lab/rc-transient` 等）
> - **配套文件**：同文件夹下已附带 **A4 打印版急救讲义（.html）** 与 **90 张 Anki 记忆卡（.tsv）**
> - **完整工作台（PDF 拆冲刺路线 + 活板书 + FSRS）**：[LearnFlow AI](https://learn.sqzai.top/login?from=obsidian)

---

## 一、知识图谱总索引（双链导航）

### 第一篇 · 电磁学（6 大高频模型）
1. [[高斯定理与对称静电场]] — 球壳 / 实心球 / 无限长柱 / 无限大面 + 有介质 $\vec{D}$
2. [[导体静电平衡与电容器能量]] — 静电屏蔽、平行板串并联介质、断电 vs 通电功能原理
3. [[毕奥-萨伐尔定律与安培环路定理]] — 有限长直电流、圆弧、实心柱、螺线管、螺绕环
4. [[磁场放缩圆与旋转圆]] — 有界匀强磁场临界相切、偏转角与时间突变（配套 `/lab/magnetic-circle`）
5. [[法拉第电磁感应与自感互感]] — 动生 vs 感生涡旋电场、辅助闭合三角形、磁能密度
6. [[RC与RL暂态电路]] — 换路定则、万能三要素法、时间常数 $\tau$ 与 50% 能量分配（配套 `/lab/rc-transient`）

### 第二篇 · 波动光学（4 大高频模型）
7. [[杨氏双缝干涉]] — 相干三条件、光程差、插薄片平移、[[半波损失]]（配套 `/lab/doubleslit`）
8. [[薄膜干涉与等厚条纹]] — $n_1,n_2,n_3$ 半波判据、增透膜、空气劈尖、牛顿环
9. [[单缝衍射与光栅缺级]] — 半波带法、中央明纹 2 倍宽、光栅方程与 $k=(d/a)k'$ 缺级计数
10. [[光的偏振与布儒斯特角]] — 自然光减半、马吕斯定律、插片提亮与 $\tan i_B = n_2/n_1$

---

## 二、核心公式速查表（MathJax 原生渲染）

### 1. 电磁学 6 大模型核心公式

#### 模型 01 · [[高斯定理与对称静电场]]
$$\oint_S \vec{E}\cdot d\vec{S} = \frac{1}{\varepsilon_0}\sum q_{\text{内}}, \qquad \oint_S \vec{D}\cdot d\vec{S} = \sum q_{0\text{内}}, \qquad \vec{D} = \varepsilon_0 \varepsilon_r \vec{E}$$
- 均匀带电球壳（$R,Q$）：内 $E=0$、$U=\dfrac{Q}{4\pi\varepsilon_0 R}$；外 $E=\dfrac{Q}{4\pi\varepsilon_0 r^2}$
- 均匀带电实心球（$\rho$）：内 $E=\dfrac{\rho r}{3\varepsilon_0}$；球心电势 $= 1.5\times$ 表面电势
- 无限长带电直柱（$\lambda$）：外 $E=\dfrac{\lambda}{2\pi\varepsilon_0 r}$；实心柱内 $E=\dfrac{\rho r}{2\varepsilon_0}$
- 无限大带电平面（$\sigma$）：$E=\dfrac{\sigma}{2\varepsilon_0}$；异号双板间 $E=\dfrac{\sigma}{\varepsilon_0}$

> [!warning] 易错陷阱（模型 01）
> 1. 高斯面上的 $\vec{E}$ 是**面内外所有电荷**共同激发的，只是总通量仅由面内电荷决定；
> 2. 无限长带电圆柱**不可取无穷远为零势点**；
> 3. 穿过带电薄球壳时 $E$ 跳变 $\sigma/\varepsilon_0$，但电势 $U$ 处处连续。

---

#### 模型 02 · [[导体静电平衡与电容器能量]]
$$C_{\text{平}}=\frac{\varepsilon_0\varepsilon_r S}{d}, \quad C_{\text{柱}}=\frac{2\pi\varepsilon_0\varepsilon_r L}{\ln(R_2/R_1)}, \quad C_{\text{球}}=\frac{4\pi\varepsilon_0\varepsilon_r R_1 R_2}{R_2-R_1}$$
$$W_e = \frac{1}{2}CU^2 = \frac{Q^2}{2C} = \frac{1}{2}QU, \qquad w_e = \frac{1}{2}\vec{D}\cdot\vec{E} = \frac{1}{2}\varepsilon_0\varepsilon_r E^2$$

> [!abstract] 断电 ($Q$ 恒定) vs 接通电源 ($U$ 恒定) 插介质对照
> | 物理量 | 断开电源 ($Q$ 不变) | 接通电源 ($U$ 不变) |
> | :--- | :--- | :--- |
> | 电容 $C$ | 增大 | 增大 |
> | 电场能 $W_e$ | $Q^2/(2C)$ **减小** | $\frac{1}{2}CU^2$ **增大** |
> | 电源做功 $A_{\text{源}}$ | $0$ | $U\Delta Q = 2\Delta W_e$ |
> | 外力缓慢插板做功 $A_{\text{外}}$ | $\Delta W_e < 0$ | $\Delta W_e - A_{\text{源}} = -\Delta W_e < 0$ |

> [!warning] 易错陷阱（模型 02）
> - 导体表面紧邻场强是 $E=\sigma/\varepsilon_0$（不是 $\sigma/(2\varepsilon_0)$）；
> - 导体接地是**电势为 0**，不是电荷为 0；
> - 介质平行极板上下叠放 = **串联**，垂直极板左右并排 = **并联**。

---

#### 模型 03 · [[毕奥-萨伐尔定律与安培环路定理]]
$$d\vec{B} = \frac{\mu_0}{4\pi}\frac{I d\vec{l}\times \vec{r}}{r^3}, \qquad \oint_L \vec{B}\cdot d\vec{l} = \mu_0\sum I_{\text{内}}, \qquad \oint_L \vec{H}\cdot d\vec{l} = \sum I_{0\text{内}}$$
- 有限长直导线：$B = \dfrac{\mu_0 I}{4\pi a}(\cos\theta_1 - \cos\theta_2)$；无限长：$\dfrac{\mu_0 I}{2\pi a}$；半无限长端点垂线：$\dfrac{\mu_0 I}{4\pi a}$
- 圆弧圆心：$B = \dfrac{\mu_0 I}{2R}\cdot\dfrac{\varphi}{2\pi}$；圆线圈轴线：$B = \dfrac{\mu_0 I R^2}{2(R^2+x^2)^{3/2}}$
- 无限长实心载流柱：$r<R \Rightarrow \dfrac{\mu_0 I r}{2\pi R^2}$，$r>R \Rightarrow \dfrac{\mu_0 I}{2\pi r}$
- 无限长螺线管内 $B=\mu_0 nI$；螺绕环内 $B=\dfrac{\mu_0 NI}{2\pi r}$（不均匀！）；无限大载流面 $B=\dfrac{1}{2}\mu_0 j$

---

#### 模型 04 · [[磁场放缩圆与旋转圆]]
$$R = \frac{mv_0}{|q|B}, \qquad T = \frac{2\pi m}{|q|B}, \qquad t = \frac{\theta}{2\pi}T = \frac{\theta m}{|q|B}$$
- 垂直射入宽 $d$ 条形磁场临界相切：$R = d \implies v_c = \dfrac{|q|Bd}{m}$（此时偏转角 $90^\circ$，$t = T/4$）
- 穿出右边界（$v_0 > v_c$）：$\sin\theta = \dfrac{d}{R}$；斜射相切：$R(1 \pm \cos\alpha) = d$

> [!tip] 在线拖动滑块看临界突变
> 打开 [磁场放缩圆交互实验台](https://learn.sqzai.top/lab/magnetic-circle)，亲手把初速度 $v_0$ 拖过临界点 $v_c$，直观看到偏转角从 $180^\circ \to 90^\circ \to \arcsin(d/R)$ 的阶跃过程。

---

#### 模型 05 · [[法拉第电磁感应与自感互感]]
$$\mathcal{E}_i = -\frac{d\Phi_m}{dt}, \quad \mathcal{E}_{\text{动}} = \int_a^b (\vec{v}\times\vec{B})\cdot d\vec{l}, \quad \oint_L \vec{E}_i\cdot d\vec{l} = -\iint_S \frac{\partial\vec{B}}{\partial t}\cdot d\vec{S}$$
- 绕一端旋转棒：$\mathcal{E} = \dfrac{1}{2}B\omega L^2$（绕中点转两端电势差为 $0$！）
- 圆柱变化磁场涡旋电场：内 $E_i = \dfrac{r}{2}\left|\dfrac{dB}{dt}\right|$，外 $E_i = \dfrac{R^2}{2r}\left|\dfrac{dB}{dt}\right|$
- 非闭合弦杆 $AB$ 感生电动势：构造辅助闭合 $\triangle OAB$，得 $|\mathcal{E}_{AB}| = S_{\triangle OAB}\left|\dfrac{dB}{dt}\right|$
- 长直螺线管自感 $L = \mu_0\mu_r n^2 V$，磁能 $W_m = \dfrac{1}{2}LI^2$，磁能密度 $w_m = \dfrac{B^2}{2\mu_0\mu_r}$

---

#### 模型 06 · [[RC与RL暂态电路]]
$$f(t) = f(\infty) + \left[f(0^+) - f(\infty)\right] e^{-t/\tau}, \qquad \tau_{RC} = R_{\text{eq}}C, \qquad \tau_{RL} = \frac{L}{R_{\text{eq}}}$$
- 换路定则：$u_C(0^+) = u_C(0^-)$，$i_L(0^+) = i_L(0^-)$（直流稳态：电容开路、电感短路）
- $t = \tau$ 对应上升 $63.2\%$ / 衰减至 $36.8\%$；RC 直流充电电阻总发热量恒为 $\frac{1}{2}C\mathcal{E}^2$（与 $R$ 无关）

> [!tip] 在线对比充放电曲线
> 打开 [RC 暂态电路实验台](https://learn.sqzai.top/lab/rc-transient)，拖动 $R$ 与 $C$ 实时观察时间常数 $\tau$ 变化。

---

### 2. 波动光学 4 大模型核心公式

#### 模型 07 · [[杨氏双缝干涉]] & [[半波损失]]
$$\Delta\varphi = \frac{2\pi}{\lambda_0}\Delta L, \qquad I = 4I_0\cos^2\frac{\Delta\varphi}{2}, \qquad \Delta x = \frac{D}{d}\lambda$$
- 整体浸入折射率 $n$ 液体：$\Delta x' = \Delta x / n$（变密）
- 一缝前贴厚 $e$、折射率 $n$ 薄片：零级明纹向**放薄片同侧**移动 $\Delta x_0 = \dfrac{D}{d}(n-1)e$，移动级数 $m = \dfrac{(n-1)e}{\lambda_0}$，$\Delta x$ 不变
- [[半波损失]]：光疏 $\to$ 光密（$n_1 < n_2$）反射产生 $\lambda_0/2$；透射光永无半波损失

> [!tip] 在线拖动相位差与缝距
> 打开 [杨氏双缝干涉实验台](https://learn.sqzai.top/lab/doubleslit)，把相位差拖到 $180^\circ$ 验证合波归零，再连续调节 $\lambda, d, D$。

---

#### 模型 08 · [[薄膜干涉与等厚条纹]]
- 先判断 $n_1, n_2, n_3$：
  - 单边半波（$n_1<n_2>n_3$ 或 $n_1>n_2<n_3$）：$\Delta L = 2n_2 e + \dfrac{\lambda_0}{2}$（棱边/中心暗纹）
  - 双边抵消/皆无（$n_1<n_2<n_3$ 或 $n_1>n_2>n_3$）：$\Delta L = 2n_2 e$（增透膜最小厚 $e_{\min} = \dfrac{\lambda_0}{4n_2}$）
- 空气劈尖：$\Delta e = \dfrac{\lambda_0}{2n}$，$l = \dfrac{\lambda_0}{2n\theta}$；细丝直径 $D = (N-1)\dfrac{\lambda_0}{2n}$（$N$ 为含棱边暗纹总数）
- 牛顿环（空气膜）：暗环 $r_k = \sqrt{kR\lambda_0}$，明环 $r_k = \sqrt{(k-\frac{1}{2})R\lambda_0}$，平方差法 $r_m^2 - r_k^2 = (m-k)R\lambda_0/n$

---

#### 模型 09 · [[单缝衍射与光栅缺级]]
- 单缝暗纹（注意与双缝相反！）：$a\sin\varphi = \pm k\lambda\ (k=1,2\dots)$；中央明纹宽 $\Delta x_0 = \dfrac{2f\lambda}{a}$
- 光栅方程：$d\sin\varphi = \pm k\lambda\ (d=a+b)$；最高可见级次 $k_{\max} < d/\lambda$
- 缺级条件：$k = \dfrac{d}{a}k'\ (k'=\pm 1, \pm 2\dots)$；总可见主极大数 $= (2k_{\max}+1) - \text{正负两侧缺级总数}$

---

#### 模型 10 · [[光的偏振与布儒斯特角]]
$$I_1 = \frac{1}{2}I_0, \qquad I_2 = I_1\cos^2\alpha, \qquad P = \frac{I_{\max}-I_{\min}}{I_{\max}+I_{\min}}, \qquad \tan i_B = \frac{n_2}{n_1}\ (i_B + r = 90^\circ)$$

> [!warning] 易错陷阱（模型 10）
> - 正交片 $P_1 \perp P_3$ 中插 $45^\circ$ 片 $P_2$，自然光透射最大光强为 $\frac{1}{8}I_0$；
> - 布儒斯特角反射光为**完全线偏振光**（垂直入射面），折射光为**部分偏振光**；
> - 玻璃射向空气时 $\tan i_B = 1/n$，切勿把 $n_2/n_1$ 背反！

---

## 三、考前 24 小时自测打勾清单

- [ ] 能否不看笔记写出球/柱/面高斯定理场强，并说明无限长带电柱为何不能取 $\infty$ 为零势点？
- [ ] 能否 30 秒区分电容器断电 vs 通电插介质时的 $W_e$ 与 $A_{\text{外}}$ 正负？
- [ ] 能否独立推导有界匀强磁场斜射相切条件 $R(1\pm\cos\alpha)=d$？
- [ ] 能否用辅助闭合三角形法 10 秒写出圆柱变化磁场内任意弦杆的感生电动势？
- [ ] 能否套用三要素法写出带并联电阻的 RC/RL 暂态方程并算对 $R_{\text{eq}}$？
- [ ] 能否不犹豫判定 $n_1<n_2<n_3$ 增透膜与空气牛顿环的半波损失及中心明暗？
- [ ] 能否准确算出光栅总可见明纹条数（不漏 $k=0$、不漏负侧缺级、不混 $b$ 与 $d$）？
- [ ] 已导入配套 `大学物理-电磁与光学-Anki记忆卡包-90张.tsv` 并完成第一轮 90 张速刷！

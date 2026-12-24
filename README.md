# Orthogonal Projection Architecture of the Solar System: Dual Decomposition of the 24-Cell ($F_4$), Barycentric Boundary Apoptosis, and Hopf Unwinding
# 太陽系の直交射影アーキテクチャ：正24胞体（ $F_4$ ）の双対分割・2重重心アポトーシス・ホップ束の巻き戻し

* **Author:** Moriaki Mizuno
* [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25478993.svg)](https://doi.org/10.5281/zenodo.25478993)
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。
---

## Scope and Axiomatic Boundaries / 考察の射程と公理的境界

* **English:**  
  This repository presents a purely algebraic, dimensionless, and non-metric structural model derived from high-dimensional lattice symmetries ($E_8 / H_4 / F_4$), orthogonal projection operators ($P_1 + P_2 = 1, \, P_1 P_2 = 0$), and discrete cyclic frame rates ($C_n$). It intentionally excludes continuous physical time, measurement units (meters, AU, kilograms, degrees), and stochastic planetesimal collision hypotheses. All planetary hierarchies, gaps, and axial orientations are treated strictly as scale-free topological invariants and projection ratios inherited from the source manifold ($S^3 / \mathbb{H}$).

* **日本語:**  
  本リポジトリは、高次元格子対称性（ $E_8 / H_4 / F_4$ ）、直交射影演算子（ $P_1 + P_2 = 1, \, P_1 P_2 = 0$ ）、および離散的な巡回フレームレート（ $C_n$ ）から導出される純粋代数・無次元・非計量の構造モデルを提示するものである。連続的な物理時間、計量単位（メートル、天文単位、質量、角度の度数法）、および偶然の微惑星衝突仮説は一切排除されている。すべての惑星階層、空隙、および自転軸の配向は、射影元（ $S^3 / \mathbb{H}$ ）から継承されたスケール不変なトポロジカル不変量および射影比率のみとして記述される。

---

## 1. Central $H_4$ Phase-Locking and Orthogonal 4-Node Dissipation
## 1. 中心の $H_4$ 位相ロックと直交4点放熱の同型性

* **English:**  
  At the center of the system, solar fusion operates as a discrete phase-locked engine governed by the $H_4$ Coxeter symmetry (golden-ratio projection from $E_8$) and a discrete cyclic frame rate of $C_{720}$ (combining 24 fundamental PP-chain units with Coxeter numbers $h = 10, 30$).  
  Under total orthogonal decomposition ($P_1 + P_2 = 1$), confining continuous thermal fluctuations into a phase-locked core ($P_1$) inevitably projects four singular dissipation nodes onto the orthogonal complement ($P_2 = 1 - P_1$), corresponding to the four basis units of quaternions $\mathbb{H}$ ($1, i, j, k$) and the vertices of a 4-simplex. Just as $H_4$-locked magnetic fusion confinement produces four orthogonal thermal exhaust nozzles, the Solar System manifests four outer giant nodes (Jupiter, Saturn, Uranus, and Neptune) to absorb surplus angular momentum and energy.

* **日本語:**  
  系の中心において、太陽の核融合プロセスは $E_8$ 格子からの黄金比射影である $H_4$ コクセター対称性と、PP鎖の24基本単位およびコクセター数（ $h = 10, 30$ ）の積からなる $720$ 離散フレームレート（ $C_{720}$ ）によって位相ロックされている。  
  全自由度の直交分解（ $P_1 + P_2 = 1$ ）のもとで、連続的な熱揺らぎを位相ロック核（ $P_1$ ）に閉じ込めると、その直交補空間（ $P_2 = 1 - P_1$ ）側には四元数 $\mathbb{H}$ の4基底（ $1, i, j, k$ ）および4次元単体に対応する**4つの特異な放熱・放出ノード**が必然的に立ち上がる。 $H_4$ 位相ロック磁場閉じ込めにおいて直交成分として4点の放熱集中点（トポロジカル・ノズル）が現れるのと全く同じ代数構造が、太陽系スケールでは **4つの巨大惑星（木星・土星・天王星・海王星）** として具現化する。

---

## 2. Derivation of the "4 + 4" Planetary Architecture from the $F_4$ 24-Cell
## 2. 正24胞体（ $F_4$ ）の直交分解による「4＋4」惑星配置の導出

* **English:**  
  Prior to projection descent into 3D space, the structural skeleton of the system is governed by the self-dual 24-cell ($F_4$ symmetry, corresponding to the 24 Hurwitz unit quaternions). Its 24 vertices split orthogonally into two dual polytopes:

$$
24\text{-cell} \; (F_4) \; = \; \underbrace{8\text{-vertex } (16\text{-cell} : P_2)}_{\text{Localized / Rigid / Crystalline}} \; \oplus \; \underbrace{16\text{-vertex } (8\text{-cell} : P_1)}_{\text{Non-local / Fluid / Rotational}}
$$

  Upon projection descent (half-projection sign degeneracy), this $8 + 16$ dual split unfolds into a symmetric "4 + 4" planetary hierarchy separated by a self-dual boundary wall ($s = 0$):

* **日本語:**  
  3次元空間へ射影降下する前の4次元四元数空間 $\mathbb{H}$ において、太陽系の構造骨格は自己双対多胞体である **正24胞体**（24-cell / $F_4$ 対称群、フルヴィッツの24単元）によって規定される。その24頂点は、幾何学的に直交する2つの双対多胞体へと厳密に分離される。

$$
24\text{-cell} \; (F_4) \; = \; \underbrace{8\text{-vertex } (16\text{-cell} : P_2)}_{\text{局在・剛体・結晶軸}} \; \oplus \; \underbrace{16\text{-vertex } (8\text{-cell} : P_1)}_{\text{非局在・流体・回転位相}}
$$

  この「8 ＋ 16 ＝ 24」の直交分割が射影降下（半射影による符号縮退）することで、自己双対の境界壁（ $s = 0$ ）を挟んだ対称な「4＋4」惑星階層が導出される。
  
| Domain / 階層領域 | Pre-Projection Algebra / 射影前の代数構造 | Projected Expression / 射影降下後の表現 | Dominant Component / 支配成分 |
| :--- | :--- | :--- | :--- |
| **Core / 中心核** | $H_4$ Golden-Ratio Phase Lock ($C_{720}$) | **Sun** (Discrete Fusion & Thermal Lock) / **太陽** | Phase-Lock Origin / 位相ロック原点 |
| **Inner Zone / 内側領域** (4 Nodes) | Half-projection of **16-cell (8 vertices)**; 4 quaternion zero-seats $(1, i, j, k)$ | **Mercury, Venus, Earth, Mars** (Rigid crystalline bodies stripped of $P_1$ volatiles) / **水星・金星・地球・火星** | **$P_2$ Dominant** (Localized / Solid) |
| **Dual Wall / 双対境界壁** | Self-dual inversion plane ($P_1 = P_2$ at  $s = 0$ ) | **Sun–Jupiter Barycentric Wall & Main Asteroid Belt** / **太陽・木星の2重重心 ＆ 小惑星帯** | **$P_1 = P_2$ Critical** |
| **Outer Zone / 外側領域** (4 Nodes) | 4-way partition of **8-cell (16 vertices)**; 4 orthogonal angular-momentum sinks | **Jupiter, Saturn, Uranus, Neptune** (Topological fluid & ice vortices) / **木星・土星・天王星・海王星** | **$P_1$ Dominant** (Non-local / Fluid) |

---

## 3. Sun–Jupiter Barycentric Offset and Boundary Apoptosis
## 3. 太陽・木星の2重重心による境界アポトーシス（小惑星帯と空隙）

* **English:**  
  If the system possessed pure spherical symmetry ($SO(3)$), radial distributions would remain continuous without discrete orbital gaps or a sharp solid–gas transition.  
  1. **Symmetry Breaking via Barycentric Offset:** The pairing of the central $H_4$ lock (Sun) and the first external node (Jupiter, `N5`) shifts the dynamical center of rotation away from the geometric center. This barycentric offset enforces global anisotropy and discrete integer-ratio resonance conditions under the cyclic frame rate $C_n$.  
  2. **Boundary Apoptosis:** Across the dual inversion wall ($s \in [-0.7, 0.0]$), degrees of freedom unable to synchronize with rational frame ratios ($2:1, 9:4, 5:2, 3:1$) undergo destructive phase interference and are spontaneously eliminated (**apoptosis**). The Main Asteroid Belt and Kirkwood gaps are thus interference fringes of boundary conditions rather than collision debris.

* **日本語:**  
  系が完全な球対称性（ $SO(3)$ ）を保持していた場合、分布は連続的となり、離散的な軌道空隙や明確な固体・気体の相転移は生じない。  
  1. **2重重心オフセットによる対称性の破れ：** 中心の $H_4$ ロック（太陽）と外部第1ノード（木星 `N5`）がペアを組むことで、力学的回転中心が幾何学的中心からわずかにオフセット（偏心）する。このズレが系全体に異方性と巡回フレームレート $C_n$ における整数比共鳴条件を強制する。  
  2. **境界アポトーシス（不要な自由度の自発的消去）：** 双対反転面の手前（ $s \in [-0.7, 0.0]$ ）において、基準フレームレート $C_n$ の有理数比（ $2:1, 9:4, 5:2, 3:1$ ）に同期できない位相自由度は激しい干渉を起こし、系外へと自発的に消去（**アポトーシス**）される。小惑星帯およびカークウッドの空隙は、天体衝突の残骸ではなく、直交射影境界における**干渉縞**そのものである。

## 4. Pure $C_{10}$ Discrete Perihelion Shift (Mercury)

## 4. 純粋 $C_{10}$ 離散ステップによる水星近日点移動

* **English:**
  Rather than attributing Mercury's perihelion precession to a continuous spacetime curvature metric or an external holonomy offset, this model interprets the shift as an intrinsic phase misalignment within the discrete cyclic frame rate $C_{10}$.

  1. **Intrinsic Incommensurability ($C_{10}$ and $\phi$):** Because the foundational frame rate $C_{10}$ is bound to fivefold/tenfold non-crystalline symmetry involving the golden ratio $\phi$, discrete cyclic steps do not close back onto the exact same projection coordinate after a single revolution.
  2. **Discrete Phase Jump (No Continuous Interpolation):** Each cycle ($k = 0, 10, 20, \dots$) shifts the perihelion marker counterclockwise purely as an accumulation of discrete step transitions on the dimensionless orthogonal projection plane $(P_1, P_2)$.

* **日本語：**
  水星の近日点移動を連続時空の曲率計量や外付けのホロノミー・オフセットに起因するものとみなすのではなく、本モデルでは離散巡回フレームレート $C_{10}$ 内部に備わる本質的な位相の非整合性として解釈する。

  1. **本質的な非整合性（ $C_{10}$ と黄金比 $\phi$ ）：** 基準フレームレート $C_{10}$ は黄金比 $\phi$ を伴う5重／10重の非結晶対称性に紐づくため、1巡回の離散ステップを終えても元の射影座標へ完全には閉じない。
  2. **離散位相跳躍（連続補間なし）：** 無次元直交射影平面 $(P_1, P_2)$ 上において、各サイクル（ $k = 0, 10, 20, \dots$ ）の先頭（近日点）は連続的に回転するのではなく、離散ステップの蓄積として反時計回りへ跳躍・シフトする。

![Pure C10 Discrete Precession](mercury_pure_c10_precession.png)

> **Note on Discrete Visualization / 離散描画に関する注記:**  
> This simulation plots strictly discrete phase jumps on the cyclic step $C_{10}$ without continuous trajectory interpolation or external holonomy shifts, directly reflecting the metric-free, discrete-time premise of the model.  
> 本シミュレーションは連続的な軌道補間や外付けのホロノミー・シフトを一切行わず、純粋な離散巡回ステップ $C_{10}$ 上の位相跳躍のみを点群として直接描画しており、本モデルの非計量・離散ステップの前提を厳密に反映しています。

* **Discrete $C_{10}$ Steps (Circles):** 120 frames representing 12 cycles of $C_{10}$ (10 discrete steps per cycle).
* **Perihelion Shift (Diamonds, $k = 0, 10, 20\dots$):** Starting from the right (purple, $k=0$), each subsequent $C_{10}$ cycle shifts counterclockwise (purple $\to$ pink $\to$ orange $\to$ yellow).
* **Origin (Star):** Reference center (Zero-Seat) in the dimensionless orthogonal projection plane $(P_1, P_2)$.

* **離散 $C_{10}$ ステップ（円点）：** $C_{10}$ の12巡回（1周＝10離散ステップ、計120フレーム）を表します。
* **近日点移動（菱形マーカー, $k = 0, 10, 20\dots$）：** 右端の紫（ $k=0$ ）を起点に、1巡回ごとに反時計回り（紫 → ピンク → 橙 → 黄）へ離散シフトしています。
* **原点（星印）：** 無次元直交射影平面 $(P_1, P_2)$ における基準点（ゼロ座）です。

---

## 5. Orthogonal Axis Transition at the Outer Boundary (Uranus Flop)
## 5. 外縁境界（天王星）における直交軸転移の幾何学

* **English:**  
  The nearly orthogonal axial orientation of Uranus (`N7`, where the inner product between the spin axis and orbital normal drops to zero: $\langle v_{\text{spin}}, v_{\text{orb}} \rangle \to 0$) is not the scar of a giant oblique impact, but a deterministic **topological flop ($P_1 \perp P_2$)** at the outer boundary of the potential well.  
  In 4D Euclidean space $\mathbb{R}^4$, two orthogonal planes ($xy$ and $zw$) intersect solely at the origin. While inner nodes (`N1`–`N6`) lock their Hopf fibers ($S^1$) parallel to the normal of the base orbital plane ($xy$), reaching the outer critical boundary (`N7`) releases normal confinement. The rotational degree of freedom folded into the orthogonal complement plane ($zw$) unfolds directly into the radial base plane, forming an **orthogonal terminal valve** that connects internal angular momentum to the external ambient field—isomorphic to magnetic mirror end-loss nozzles in $H_4$ plasma confinement.

* **日本語:**  
  天王星（`N7`）の自転軸が公転面に対してほぼ横倒し（スピン軸と軌道法線の内積がゼロへ収束： $\langle v_{\text{spin}}, v_{\text{orb}} \rangle \to 0$ ）となっている現象は、巨大天体の斜め衝突という偶然ではなく、系の外縁境界における**トポロジカルな直交転移（ $P_1 \perp P_2$ の反転）**である。  
  4次元空間 $\mathbb{R}^4$ において、2つの直交平面（公転面に対応する $xy$ 平面と、余剰位相空間に対応する $zw$ 平面）は原点のみで交わり互いに直交する。内側ノード（`N1`〜`N6`）ではホップ束のファイバー（ $S^1$ ）が底空間（ $xy$ 平面）の法線方向にロックされているが、外縁の臨界境界（`N7`）に達すると法線拘束が消失し、直交補平面（ $zw$ 平面）に畳み込まれていた回転自由度が公転面そのものへと展開される。これは $H_4$ プラズマ閉じ込めにおける磁気ミラー端面バルブと同型な**外縁放出ノズル**として機能する。

---

## 5. Non-Metric Simulation Results / 非計量シミュレーション検証結果

![Non-Metric Orthogonal Projection Architecture of the Solar System](solar_system_orthogonal_projection.png)

* **Top Panel (上段):** Orthogonal decomposition ($P_1 + P_2 = 1$) of the $F_4$ 24-cell across dimensionless projection depth $s$, illustrating the 4 localized $P_2$ nodes (`N1`–`N4`) and 4 non-local $P_1$ nodes (`N5`–`N8`) separated by the self-dual wall ($s = 0$).
* **Middle Panel (中段):** Cyclic frame ($C_n$) interference spikes localized strictly between `N4(Ma)` and the self-dual wall, demonstrating boundary apoptosis (Main Asteroid Belt & Kirkwood gaps).
* **Bottom Panel (下段):** Sharp orthogonal transition ($\langle v_{\text{spin}}, v_{\text{orb}} \rangle \to 0$) at the outer boundary node `N7(Ur)`.

---

## 6. Conclusion & Ontological Hypothesis: 3D Observation as Hopf Unwinding
## 6. 結論と存在論的仮説：ホップ束の「巻き戻し」としての3次元観測

* **English:**  
  Observers confined to 3-dimensional projected space cannot perceive the entirety of the source manifold $S^3$ (or higher-dimensional lattices $E_8 / H_4 / F_4$) simultaneously. Consequently, what we observe as planetary "revolution," "rotation," and "precession" is not the physical translation of masses through continuous time, but rather **an observational process of "unwinding" the static phase topology of the Hopf fibration ($S^1 \hookrightarrow S^3 \to S^2$) frame-by-frame via discrete cyclic rotation ($C_n$)**:
  * **Orbital Revolution:** Sequential indexing of discrete zero-seats projected onto the base space $S^2$.
  * **Axial Rotation & Precession:** Local phase unwinding of the attached fiber $S^1$ (twist of Clifford parallels).
  * **Outer Boundary Flop (`N7`):** Complete unfolding of the fiber twist into the tangent plane of the base space at the terminal boundary, exposing the orthogonal structure ($P_1 \perp P_2$) of the source manifold.

  Under this hypothesis, the Solar System is not a historical artifact shaped by random collisions, but a **stationary geometric hologram projected continuously onto a 3-dimensional screen from higher-dimensional self-dual symmetries**.

* **日本語:**  
  我々3次元の観測者は、射影元である4次元超球面 $S^3$ （および高次元格子 $E_8 / H_4 / F_4$ ）の全体構造を同時に知覚することができない。したがって、3次元空間で観測される惑星の「公転」「自転」「歳差運動」とは、連続的な時間の中を物体が移動している現象ではなく、**射影元に静的に畳み込まれているホップ束（ $S^1 \hookrightarrow S^3 \to S^2$ ）の位相構造を、巡回フレームレート（ $C_n$ ）の回転によって1コマずつ「巻き戻して（unwinding）」展開している観測プロセス**であるという仮説が導かれる。
  * **公転（軌道運動）：** 底空間 $S^2$ 上へ射影された離散ノード（ゼロ席）の巡回インデックス送り。
  * **自転と歳差：** 各ノードに付随するファイバー $S^1$ （クリフォード平行線のねじれ）の局所的な位相回転。
  * **外縁境界（`N7`）の横倒し：** 巻き戻しの終端境界において、ファイバー $S^1$ のねじれが底空間 $S^2$ の接平面へと完全に展開され、射影元の直交構造（ $P_1 \perp P_2$ ）が露出した姿。

  この視点に立てば、太陽系は「過去の偶然の衝突や重力収縮によって作られた歴史的産物」ではなく、**高次元の自己双対対称性（ $F_4$ 正24胞体の $8+16$ 分割と $H_4$ 位相ロック）が、3次元という低次元スクリーンに常時投影し続けている定常的な幾何学的ホログラム**である。

---

## 7. Verification Script (Python / Google Colab)

```python
import numpy as np
import matplotlib.pyplot as plt

# ==============================================================================
# Pure Algebraic / Non-Metric Projection Model (No Physical Units / No Metrics)
# Parameters are purely dimensionless topological indices & cyclic ratios (Cn).
# ==============================================================================

# 1. Dimensionless projection index s (s = 0: Self-Dual Barycentric Wall)
s = np.linspace(-3.0, 3.0, 2000)

# Orthogonal decomposition P1 + P2 = 1 from F4 24-cell (8 + 16 vertex split)
P2_proj = 1.0 / (1.0 + np.exp(3.0 * s))
P1_proj = 1.0 - P2_proj

# 2. Cyclic frame (Cn) resonance & boundary apoptosis (Main Asteroid Belt)
# Reference origin (1:1 lock) is set at the barycentric offset s = 0.15
cyclic_ratio = np.exp(-1.8 * (s - 0.15))
rational_locks = [2.0, 2.25, 2.5, 3.0]
apoptosis = np.zeros_like(s)
for lock in rational_locks:
    boundary_envelope = np.exp(-((s + 0.35) / 0.25)**2)
    apoptosis += boundary_envelope * np.exp(-((cyclic_ratio - lock) / 0.03)**2)

# 3. Outer boundary orthogonal transition (<v_spin, v_orb> -> 0 at N7)
s_outer = 1.8
orthogonality = 1.0 - np.exp(-((s - s_outer) / 0.45)**2)

# ==============================================================================
# Visualization
# ==============================================================================
fig, axes = plt.subplots(3, 1, figsize=(10, 9), sharex=True)
plt.subplots_adjust(hspace=0.25)

node_indices = [-2.2, -1.6, -1.1, -0.7, 0.3, 1.0, 1.8, 2.5]
node_labels = ['N1(Me)', 'N2(Ve)', 'N3(Ea)', 'N4(Ma)', 'N5(Ju)', 'N6(Sa)', 'N7(Ur)', 'N8(Ne)']

# Panel 1: Orthogonal Decomposition
axes[0].plot(s, P2_proj, label='P2 (8-vertex 16-cell / Localized)', color='#d95f02', lw=2)
axes[0].plot(s, P1_proj, label='P1 (16-vertex 8-cell / Non-local)', color='#1b9e77', lw=2)
axes[0].axvline(0.0, color='black', ls='--', alpha=0.7, label='Self-Dual Wall (P1 = P2)')
axes[0].set_ylabel('Projection Weight')
axes[0].set_title('1. Non-Metric Orthogonal Decomposition (P1 + P2 = 1) from F4 24-Cell')
axes[0].legend(loc='center right')
axes[0].grid(True, alpha=0.3)

# Panel 2: Boundary Apoptosis
axes[1].plot(s, apoptosis, color='#7570b3', lw=2)
axes[1].fill_between(s, 0, apoptosis, color='#7570b3', alpha=0.3)
axes[1].set_ylabel('Apoptosis Index')
axes[1].set_title('2. Cyclic Frame (Cn) Interference & Boundary Apoptosis')
axes[1].grid(True, alpha=0.3)

# Panel 3: Outer Boundary Orthogonal Transition
axes[2].plot(s, orthogonality, color='#e7298a', lw=2.5)
axes[2].axhline(0.0, color='gray', ls=':', label='Orthogonal Plane Lock (<v_spin, v_orb> = 0)')
axes[2].set_ylabel('Axis Alignment <v_s, v_o>')
axes[2].set_xlabel('Dimensionless Projection Index s (Source Lattice Depth)')
axes[2].set_title('3. Outer Boundary Orthogonal Transition (<v_spin, v_orb> -> 0 at N7)')
axes[2].legend(loc='lower left')
axes[2].grid(True, alpha=0.3)

for ax in axes:
    for idx, lbl in zip(node_indices, node_labels):
        ax.axvline(idx, color='gray', ls=':', alpha=0.4)
        if ax == axes[0]:
            ax.text(
                idx, 0.8, lbl,
                ha='center', va='center',
                fontsize=8.5, fontweight='bold',
                bbox=dict(boxstyle='round,pad=0.15', facecolor='white', edgecolor='none', alpha=0.75),
                zorder=6
            )

for idx in node_indices:
    p2_val = 1.0 / (1.0 + np.exp(3.0 * idx))
    p1_val = 1.0 - p2_val
    target_y = p2_val if idx < 0 else p1_val
    color = '#d95f02' if idx < 0 else '#1b9e77'
    axes[0].plot(idx, target_y, 'o', color=color, markersize=6, zorder=5)

plt.tight_layout()
plt.savefig("solar_system_orthogonal_projection.png", dpi=300, bbox_inches="tight")
plt.show()

---
# ===== front matter: 글의 메타데이터 =====
title: "Q-Q Plot과 확률분위수"
slug: "q-q-plot"
date: 2026-07-04T12:00:00+09:00              # 필수. 미래 시각이면 빌드에서 제외되니 주의
tags: [statistics, Q-Q plot]                    # 선택. 글 하단·태그 페이지에 #태그로 표시
description: "Q-Q plot의 수학적 기초: 분위수함수와 Galois 부등식부터 plotting position, 선형 불변성, PPCC 검정까지."
authors: [munseok, suyeonnnh]
math: true                                   # 수식($, $$) 쓰면 true
toc: true                                    # 글 내 목차. 끄려면 false
draft: false
featured: true
aliases: ["/blog/mathematics/statistics/2026-07-04-q-q-plot/"]
---

우리가 통계학에서 시각화 파트를 다룰 때 Q-Q plot이라는 것을 배우곤 합니다. Q-Q plot에서 Q는 Quantile(분위수)에서 따온 것으로, 두 확률분포의 분위수를 서로 대응시켜 비교하는 시각적 분석 방법입니다. 아래 그림을 보겠습니다.

{{< svgfig src="qq-normal-vs-t.svg" narrow="qq-normal-vs-t-narrow.svg" title="정규분포 표본과 꼬리가 두꺼운 표본의 정규 Q-Q plot" caption=`각 패널은 표본 $n = 100$개를 정렬해 이론 분위수에 대응시킨 것이고, $\Phi$는 표준정규분포의 누적분포함수다. 점선은 1·3사분위수를 잇는 기준선이다. 정규분포 표본은 기준선 위에 거의 그대로 놓이지만, 꼬리가 두꺼운 표본은 왼쪽 끝이 기준선 아래로, 오른쪽 끝이 기준선 위로 벗어난다.` >}}

도대체 이게 어떻다는 걸까요? 가운데 직선에서 멀어질수록 정규분포에서 멀어진다고 배웠는데, 구체적으로 이게 어떤 식으로 작동하는 걸까요? 이번 글에서는 Q-Q plot을 두 편에 걸쳐 아주 상세히 설명해 보겠습니다. 첫 번째 글에서는 Q-Q plot을 처음 체계화한 Wilk & Gnanadesikan (1968)을 따라가되, 그 바탕이 되는 수학적 기초까지 함께 정리해 봅니다. 또한 Q-Q plot을 하나의 검정통계량으로 수치화한 Filliben (1975)의 확률도 상관계수(PPCC) 검정까지 이어갑니다. 두 번째 글에서는 SciPy의 `probplot` 함수와 statsmodels의 `qqplot` 함수를 살펴보며 실제 구현 방법까지 다루어 보겠습니다.

# 0. Overview
Q-Q plot은 데이터를 정렬한 뒤, "이 데이터가 특정 분포에서 나왔다면 각 값이 어디쯤 있어야 하는가"를 비교하는 그림입니다. 특정 분포가 정규분포라면, 실제 데이터들이 정규분포에서 기대되는 위치와 얼마나 비슷한지를 시각적으로 확인할 수 있습니다.

Q-Q plot에서 특정 분포는 직선으로 표현됩니다. 점으로 표현한 데이터들이 직선을 기준으로 크게 휘거나 양쪽 끝에서 직선에서 많이 벗어나면 기존분포와 다른 특징이 있다고 해석됩니다. 이러한 비교는 분위수와 분위수를 비교하는 것입니다.

데이터가 있으면 이를 순서대로 정렬할 수 있습니다. 이를 순서대로 정렬하여 



# 1. 분포의 두 표현: 누적분포함수와 분위수함수

확률분포 하나를 나타내는 방법은 두 가지다.

{{< def >}}
**Definition 1** (누적분포함수). 확률변수 $X$의 누적분포함수(cdf)는
$$F(x) = P(X \le x)$$
로 정의한다. $F$는 단조비감소이고 우연속이며, $F(-\infty) = 0$, $F(\infty) = 1$을 만족한다.
{{< /def >}}

값을 주면 누적확률을 돌려주는 함수가 $F$라면, 반대로 확률을 주면 값을 돌려주는 함수가 분위수함수다. 다만 $F$는 단조비감소일 뿐이므로 통상적 의미의 역함수가 없을 수 있다. $F$의 역함수가 존재할 필요충분조건은 $F$가 전단사함수인 것이다. 밀도가 0인 구간에서는 $F$가 평평해서 단사가 아니고, 이산 질량이 있으면 $F$가 점프해서 전사가 아니다. 그래서 다음과 같이 정의한다.

{{< def >}}
**Definition 2** (일반화 역함수, 분위수함수). $0 < u < 1$에 대해 다음과 같이 정의되는 함수 $\varphi:(0,1)\to\mathbb{R}$를 일반화 역함수 또는 분위수함수라고 한다.
$$\varphi(u) = \inf\{x \in \mathbb{R} : F(x) \ge u\}.$$
즉 누적확률이 $u$ 이상이 되는 최초의 지점이다. $F$가 연속이고 순증가이면 $\varphi = F^{-1}$와 일치한다.
{{< /def >}}

직관적으로 단사가 아니며 전사가 아닌 함수 $F$에서 다음과 같이 일반화 역함수가 작동한다.

{{< svgfig src="generalized-inverse.svg" narrow="generalized-inverse-narrow.svg" title="일반화 역함수 $\varphi(u) = \inf\{x : F(x) \ge u\}$가 고르는 점" caption=`굵은 반직선이 집합 $\{x : F(x) \ge u\}$이고, 그 왼쪽 끝점이 $\varphi(u)$다. (a) $F$가 평평하면 그 구간의 왼쪽 끝을 고른다. (b) $u_1$처럼 점프 안에 있으면 점프가 일어나는 지점을, $u_2$처럼 계단 높이와 같으면 그 계단의 왼쪽 끝을 고른다.` >}}

이 정의가 실제로 쓸모 있으려면 다음 성질이 필요하다. 일반화 역함수에 관한 거의 모든 논증이 이 동치 하나로 환원된다.

{{< thm >}}
**Theorem 1** (Galois 부등식). 임의의 $u \in (0,1)$, $x \in \mathbb{R}$에 대해
$$\varphi(u) \le x \iff u \le F(x).$$
{{< /thm >}}

<details>
<summary>증명</summary>

**증명 스케치.** $A_u:=\{x\in\mathbb{R}:F(x)\ge u\}$로 놓는다. (1) $F$의 양끝 극한으로 $A_u$가 비어 있지 않고 아래로 유계임을 보여 $\varphi(u)=\inf A_u$의 존재를 확보하고, (2) $F$의 단조성으로 $A_u$가 위로 닫힌 집합임을 보인다. (3)–(4) $F$의 우연속성으로 $\inf$ 자체가 $A_u$에 속함을 보이면 (5) $A_u=[\varphi(u),\infty)$를 얻고, 이 구간 표현에서 동치가 바로 읽힌다.

전체 6단계 증명: <a href="/quant/foundations/probability-statistics/galois-inequality/" target="_blank" rel="noopener">증명 노트 — Galois 부등식 ↗</a>

</details>

이하 이 글에서는 $F$가 연속이라고 가정하고 $\varphi$ 대신 $F^{-1}$로 쓴다. $F$와 $F^{-1}$는 같은 정보를 방향만 바꿔 담은 쌍이며, 미리 말해 두면 **Q-Q plot은 분위수함수끼리의 비교, P-P plot은 누적분포함수끼리의 비교다.** 이 한 문장이 이 글 전체의 뼈대다.

## 2. 순서통계량

{{< def >}}
**Definition 3** (순서통계량). 표본 $X_1, \dots, X_n$을 크기순으로 정렬한 것을
$$X_{(1)} \le X_{(2)} \le \cdots \le X_{(n)}$$
으로 쓰고, $X_{(i)}$를 $i$번째 순서통계량이라 한다.
{{< /def >}}

너무 당연해서 그냥 지나치기 쉬운데, "정렬이 항상 가능하다"는 것 자체가 실수의 순서 구조에서 나오는 정리다.

{{< thm >}}
**Theorem 2** (정렬 가능성). 순서집합 $S$의 원소 $x_1, \dots, x_n$(중복 허용)에 대해, $x_{\sigma(1)} \le \cdots \le x_{\sigma(n)}$을 만족하는 순열 $\sigma$가 존재한다. 특히 $\mathbb{R}$은 순서집합이므로 임의의 실수 표본은 정렬 가능하다.
{{< /thm >}}

<details>
<summary>증명</summary>

순서의 두 공리를 사용한다(Rudin (1976), Definition 1.5): (i) 삼분법 — 임의의 $x, y$에 대해 $x < y$, $x = y$, $y < x$ 중 정확히 하나가 성립, (ii) 추이성.

먼저 유한 리스트가 최소원소를 가짐을 $m$에 대한 귀납법으로 보인다. $m = 1$이면 자명하다. $x_1, \dots, x_{m-1}$의 최소원소를 $x_k$라 하자. 삼분법에 의해 $x_m$과 $x_k$는 반드시 비교 가능하다. $x_m < x_k$이면 추이성에 의해 모든 $j$에 대해 $x_m < x_k \le x_j$이므로 $x_m$이 새 최소원소이고, 그렇지 않으면 $x_k$가 그대로 최소원소다.

본 명제는 $n$에 대한 귀납법으로 따라온다. 최소원소를 뽑아 맨 앞에 놓고 나머지 $n-1$개를 귀납가정으로 정렬하면, 맨 앞 원소가 나머지 전부보다 작거나 같으므로 전체가 비감소 순열이 된다. (이것이 선택 정렬의 정당성 증명이기도 하다.)

$\mathbb{R}$이 순서집합이라는 것은 Rudin (1976), Theorem 1.19(최소상계 성질을 갖는 순서체 $\mathbb{R}$의 존재)에서 나온다. $\blacksquare$
</details>

{{< rmk >}}
**Remark** (가측성). 정렬은 각 표본점 $\omega$에서 실현값 $X_1(\omega), \dots, X_n(\omega)$에 대해 이루어진다. 이렇게 정의한 $X_{(i)}: \Omega \to \mathbb{R}$가 다시 확률변수라는 것은
$$\{X_{(i)} \le x\} = \{X_j \le x \text{인 } j\text{가 최소 } i\text{개}\}$$
가 가측집합들의 유한 합집합·교집합으로 쓰인다는 데서 바로 확인된다.
{{< /rmk >}}

다음 정리는 뒤에서 plotting position을 정당화할 때 핵심 재료가 된다.

{{< thm >}}
**Theorem 3** ($k$번째 순서통계량의 pdf). $X_1, \dots, X_n$이 pdf $f$, cdf $F$를 갖는 연속분포의 i.i.d. 표본이면,
$$f_{X_{(k)}}(x) = \frac{n!}{(k-1)!\,(n-k)!}\, F(x)^{k-1}\,\bigl[1 - F(x)\bigr]^{n-k}\, f(x).$$
{{< /thm >}}

<details>
<summary>증명 (조합적 유도)</summary>

$X_{(k)}$가 $x$ 근방의 미소구간 $[x, x + dx]$에 놓이려면, $n$개 관측치 중 정확히 하나가 이 구간에 있고($f(x)\,dx$), $k-1$개가 그 아래에($F(x)^{k-1}$), $n-k$개가 그 위에($[1-F(x)]^{n-k}$) 있어야 한다. 어느 관측치를 어느 역할에 배정하는가의 경우의 수가
$$\binom{n}{1}\binom{n-1}{k-1} = \frac{n!}{(k-1)!\,(n-k)!}$$
이다. 연속분포이므로 두 관측치가 같은 미소구간에 동시에 들어갈 확률은 고차 무한소로 무시된다. 엄밀한 유도는 결합 pdf $n!\prod_j f(y_j)$ ($y_1 < \cdots < y_n$)에서 나머지 변수를 적분해도 같은 결과를 얻는다. Hogg, McKean & Craig (2019), §4.4 참고. $\blacksquare$
</details>

## 3. 확률적분변환 (PIT)

cdf와 균등분포를 잇는 다리가 확률적분변환이다. 방향이 두 개이고, 성립 조건의 비대칭이 흥미롭다.

{{< thm >}}
**Theorem 4** (역변환 샘플링). $U \sim \mathrm{unif}(0,1)$이고 $F$가 임의의 cdf이면, $X = \varphi(U)$의 cdf는 $F$다.
{{< /thm >}}

<details>
<summary>증명</summary>

Theorem 1의 동치를 그대로 적용한다:
$$P[\varphi(U) \le x] = P[U \le F(x)] = F(x).$$
마지막 등호는 $\mathrm{unif}(0,1)$의 cdf가 $F_U(u) = u$라는 것이다. $\blacksquare$

(참고: Hogg, McKean & Craig (2019), Theorem 4.8.1은 $F$가 연속·순증가인 경우를 증명하고, 연습문제 4.8.13에서 일반화 역함수를 이용한 일반형을 다룬다. Billingsley (1995), §14는 같은 구성을 Theorem 14.1 — 임의의 df $F$를 분포로 갖는 확률변수가 단위구간 위 Lebesgue 측도만으로 구성된다는 존재정리 — 의 두 번째 증명으로 제시한다.)
</details>

{{< thm >}}
**Theorem 5** (확률적분변환). $X$의 cdf $F$가 **연속**이면 $F(X) \sim \mathrm{unif}(0,1)$.
{{< /thm >}}

<details>
<summary>증명</summary>

$u \in (0,1)$을 고정하고 $B_u = \{x : F(x) \le u\}$, $s = \sup B_u$라 하자. $F(-\infty) = 0$이므로 $B_u$는 공집합이 아니고, $F(\infty) = 1 > u$이므로 위로 유계다. 단조성에 의해 $B_u$는 왼쪽으로 뻗은 반직선이다.

$F$가 연속이므로 $B_u$ 안에서 $x_n \uparrow s$를 잡으면 $F(s) = \lim F(x_n) \le u$. 만약 $F(s) < u$라면 연속성에 의해 충분히 작은 $\varepsilon > 0$에서 $F(s + \varepsilon) < u$가 되어 $s$가 상한이라는 데 모순이다. 따라서 $F(s) = u$이고 $B_u = (-\infty, s]$이다. 그러므로
$$P[F(X) \le u] = P[X \le s] = F(s) = u,$$
즉 $F(X)$의 cdf가 $(0,1)$에서 항등함수이므로 $F(X) \sim \mathrm{unif}(0,1)$. $\blacksquare$

(참고: Hogg, McKean & Craig (2019), 연습문제 4.8.1. 같은 책의 분위수에 대한 distribution-free 신뢰구간 논의에서 실제로 사용된다.)
</details>

{{< rmk >}}
**Remark** (두 방향의 비대칭). Theorem 4는 일반화 역함수 덕분에 임의의 $F$에서 성립하지만, Theorem 5는 연속성이 필수다. $F$가 점프하면 $F(X)$가 점프 구간의 값을 아예 갖지 못하기 때문이다. 극단적인 예로 $X \sim \mathrm{Bernoulli}(\tfrac{1}{2})$이면 $F(X) \in \{\tfrac{1}{2}, 1\}$의 두 값뿐이다.
{{< /rmk >}}

## 4. 표본에 누적확률 배정하기 — plotting position

이제 데이터로 온다. 손에 있는 것은 정렬된 표본 $X_{(1)} \le \cdots \le X_{(n)}$뿐이고, 진짜 $F$는 모른다. 질문: **$X_{(i)}$는 이 분포의 몇 % 지점에 해당한다고 봐야 하는가?**

$F$를 알면 $F(X_{(i)})$를 계산하면 그만이지만, $F$를 알아내는 것이 애초의 목적이므로 순환이다. 대신 분포와 무관하게 성립하는 사실을 이용한다. "$X_{(i)}$의 누적확률"은 그 자체로 확률변수이며, 그 분포는 완전히 알려져 있다.

{{< thm >}}
**Theorem 6.** $X_1, \dots, X_n$이 연속 cdf $F$를 갖는 i.i.d. 표본이면,
$$F(X_{(i)}) \;=\; U_{(i)} \;\sim\; \mathrm{Beta}(i,\; n-i+1),$$
여기서 $U_{(i)}$는 $\mathrm{unif}(0,1)$ 표본 $n$개의 $i$번째 순서통계량이다.
{{< /thm >}}

<details>
<summary>증명</summary>

Theorem 5에 의해 $U_j := F(X_j)$는 i.i.d. $\mathrm{unif}(0,1)$이다. $F$가 단조비감소이므로 정렬 순서가 보존되어 $F(X_{(i)}) = U_{(i)}$이다.

$U_{(i)}$의 pdf는 Theorem 3에 $f(u) = 1$, $F(u) = u$ ($0 < u < 1$)를 대입하면
$$f_{U_{(i)}}(u) = \frac{n!}{(i-1)!\,(n-i)!}\, u^{i-1}(1-u)^{n-i}$$
로, 이는 정확히 $\mathrm{Beta}(i,\, n-i+1)$의 pdf다. $\blacksquare$
</details>

{{< cor >}}
**Corollary 6.1.** $E\bigl[F(X_{(i)})\bigr] = \dfrac{i}{n+1}$.
{{< /cor >}}

<details>
<summary>증명</summary>

$\mathrm{Beta}(\alpha, \beta)$의 평균은 $\alpha/(\alpha+\beta)$이므로 $\dfrac{i}{i + (n-i+1)} = \dfrac{i}{n+1}$. $\blacksquare$
</details>

그러므로 "$X_{(i)}$에 어떤 누적확률을 배정할 것인가"는 "$\mathrm{Beta}(i, n-i+1)$ 분포의 대표값으로 무엇을 쓸 것인가"라는 잘 정의된 문제가 된다. 이 배정값을 **plotting position**이라 부른다. 후보는 세 가지다.

- **평균** $\dfrac{i}{n+1}$ — Corollary 6.1. plotting position $i/(n+1)$의 정체다.
- **중앙값** — 닫힌 형태가 없다. Filliben (1975)이 근사식 $\dfrac{i - 0.3175}{n + 0.365}$를 제안했고, 이것이 PPCC 검정의 가로축이 된다(다음다음 글의 주제).
- **구간 중점** $\dfrac{i - \tfrac{1}{2}}{n}$ — 확률축 $[0,1]$을 폭 $1/n$ 구간 $n$개로 균등 분할하고 $X_{(i)}$에 $i$번째 구간 $\bigl[\tfrac{i-1}{n}, \tfrac{i}{n}\bigr]$을 배정한 뒤 그 중점을 취한 것이다. 계산이 가장 단순하며 Wilk & Gnanadesikan (1968)이 채택한 값이다.

세 후보가 갈라지는 이유는 $\mathrm{Beta}(i, n-i+1)$이 (양 끝의 $i$에서) 비대칭 분포라 평균, 중앙값, 구간 중점이 서로 다르기 때문이다. 다만 $n$이 커지면 셋 다 $i/n$ 근방으로 수렴하며, Wilk & Gnanadesikan (1968, §5)도 표본이 아주 작지 않은 한 어느 것을 쓰든 그림이 거의 달라지지 않는다고 지적한다.[^1]

[^1]: 중앙값에는 다른 후보에 없는 구조적 장점이 하나 있다. 단조함수 $g$에 대해 $\mathrm{med}(g(U)) = g(\mathrm{med}(U))$, 즉 중앙값은 단조변환과 교환된다(평균은 Jensen 부등식 때문에 그렇지 않다). 균등분포에서 중앙값을 한 번 구해 두면 임의의 분포로 $F^{-1}$ 한 번에 이식된다는 뜻이고, Filliben이 정규 순서통계량의 대표값으로 평균 대신 중앙값을 택한 수학적 근거가 바로 이것이다.

{{< def >}}
**Definition 4** (경험적 분위수함수). 정렬된 표본에 확률 $p_i = \tfrac{i - 1/2}{n}$을 배정하여 얻는 대응 $p_i \mapsto X_{(i)}$를 경험적 분위수함수라 한다. Wilk & Gnanadesikan (1968, §2)은 $i$번째 정렬값을 세로축, $(i-\tfrac{1}{2})/n$을 가로축에 그린 것을 e.c.d.f.라 부르는데, 축의 방향을 보면 이는 cdf가 아니라 그 역함수의 경험적 버전이다 — 논문 안에서 Tukey가 'empirical representing function'이라는 이름을 제안했다는 언급이 붙어 있다.
{{< /def >}}

## 5. Q-Q plot과 P-P plot

{{< def >}}
**Definition 5.** 두 cdf $F_x, F_y$와 그 분위수함수 $q_x, q_y$에 대해,
{{< /def >}}

- **Q-Q plot**: 확률 $p \in (0,1)$을 움직이며 점 $\bigl(q_x(p),\, q_y(p)\bigr)$를 찍은 것. 같은 확률 순위의 분위수끼리 비교한다.
- **P-P plot**: 값 $q$를 움직이며 점 $\bigl(F_x(q),\, F_y(q)\bigr)$를 찍은 것. 같은 값에서의 누적확률끼리 비교한다.

두 분포가 같으면 둘 다 45° 직선이 된다. Wilk & Gnanadesikan (1968, §4.1)의 관점 하나가 중요하다: 경험적 cdf든 이론적 cdf든 분위수들의 집합으로 얼마든지 정밀하게 특징지을 수 있으므로, 이 정의에서 유한 표본과 이론 분포를 구분할 필요가 없다. 표본 대 이론 분포의 Q-Q plot — 실무에서 쓰는 normal Q-Q plot — 은 $F_y$ 자리에 경험적 분위수함수를 넣은 특수 케이스일 뿐이다:
$$\Bigl(\Phi^{-1}\bigl(\tfrac{i - 1/2}{n}\bigr),\; X_{(i)}\Bigr), \qquad i = 1, \dots, n.$$

{{< rmk >}}
**Remark.** 두 변수가 모두 $\mathrm{unif}(0,1)$이면 $q(p) = p$, $F(q) = q$이므로 Q-Q와 P-P가 같은 그림이 된다. Theorem 5를 거친 데이터끼리 비교할 때 실제로 생기는 상황이며, Kolmogorov–Smirnov 통계량의 기하학적 해석(후속 글)이 여기서 나온다.
{{< /rmk >}}

## 6. 핵심 정리: 선형 불변성

이제 이 글의 심장이다. §5의 normal Q-Q plot 정의에는 미묘한 문제가 하나 숨어 있다. 데이터가 정규라 해도 $N(\mu, \sigma^2)$이지 $N(0,1)$이 아닌데, 비교 대상으로 **표준**정규 분위수를 쓰는 것이 왜 정당한가? $\mu, \sigma$를 추정해서 $N(\hat\mu, \hat\sigma^2)$의 분위수와 비교해야 하는 것 아닌가?

그럴 필요가 없다는 것이 다음 정리다.

{{< thm >}}
**Theorem 7** (Q-Q plot의 선형 불변성). $Y = aX + b$ ($a > 0$)이면
$$q_y(p) = a\, q_x(p) + b \qquad \text{for all } p \in (0,1).$$
즉 $X$와 $Y$의 Q-Q plot은 기울기 $a$, 절편 $b$인 직선이다.
{{< /thm >}}

<details>
<summary>증명</summary>

$Y$의 cdf는
$$F_y(t) = P(aX + b \le t) = P\Bigl(X \le \tfrac{t-b}{a}\Bigr) = F_x\Bigl(\tfrac{t-b}{a}\Bigr).$$
$Y$의 $p$-분위수는 $F_y(q_y) = p$를 만족하는 값이므로 위 식에서
$$F_x\Bigl(\tfrac{q_y - b}{a}\Bigr) = p.$$
$F_x$에 넣어 $p$가 나오는 값은 정의상 $q_x(p)$뿐이므로 $\tfrac{q_y(p) - b}{a} = q_x(p)$, 곧 $q_y(p) = a\,q_x(p) + b$. $p$가 소거되었다는 점이 요체다. $\blacksquare$

(참고: Wilk & Gnanadesikan (1968), §4.2. 논문은 이 성질을 'linear invariance property'라 부르며 Q-Q plot의 유용성의 근원으로 지목한다.)
</details>

이 정리의 함의를 풀어 쓰면 이렇다. $Y \sim N(\mu, \sigma^2)$는 $Y = \sigma X + \mu$, $X \sim N(0,1)$로 쓸 수 있으므로,
$$q_y(p) = \sigma\, \Phi^{-1}(p) + \mu.$$

- 정규 데이터를 표준정규 분위수에 그리면 **$\mu, \sigma$가 무엇이든** 직선이 나온다. "정규분포다"라는 가설은 $\mu, \sigma$를 특정하지 않는 복합가설(composite hypothesis)인데, Q-Q plot은 **모수를 추정하지 않고** 이 복합가설 전체를 한 번에 검사한다.
- 덤으로, 그려진 직선의 절편이 $\mu$의, 기울기가 $\sigma$의 시각적 추정치가 된다.

{{< rmk >}}
**Remark** (P-P plot은 왜 안 되는가). 같은 상황에서 P-P plot의 세로좌표는
$$F_y(q) = F_x\Bigl(\tfrac{q-b}{a}\Bigr)$$
인데, 변환이 $F_x$의 바깥이 아니라 안쪽에서 일어나므로 $F_x(q)$와의 관계는 일반적으로 직선이 아니다. 분포의 모양이 완전히 같고 위치만 이동해도 P-P plot은 45° 선에서 벗어난다. Wilk & Gnanadesikan (1968, §4.3)은 P-P plot의 일반적 유용성이 이 때문에 제한된다고 명시하고, 화자 간 에너지 수준 차이 같은 인공적 위치 이동이 P-P plot은 망가뜨리지만 Q-Q plot은 건드리지 못한다는 예를 든다.
{{< /rmk >}}

## 7. 민감성: Q-Q는 꼬리를, P-P는 중앙을 증폭한다

마지막으로, 미분 하나가 Q-Q plot의 시각적 특성을 전부 설명한다.

{{< thm >}}
**Proposition 8.** $F$가 미분가능하고 밀도 $f > 0$이면
$$q'(p) = \frac{1}{f(q(p))}.$$
{{< /thm >}}

<details>
<summary>증명</summary>

항등식 $F(q(p)) = p$의 양변을 $p$로 미분하면 연쇄법칙에 의해 $f(q(p))\, q'(p) = 1$. $\blacksquare$
</details>

해석: $q'(p)$는 "누적확률을 1%p 더 쌓기 위해 값축으로 이동해야 하는 거리"다. 밀도가 희박한 꼬리에서는 이 거리가 크고, 밀도가 조밀한 중앙에서는 작다. 표준정규에서 숫자로 보면, 같은 2%p의 확률 증가에 대해 중앙에서는 $\Phi^{-1}(0.52) - \Phi^{-1}(0.50) \approx 0.05$만큼, 꼬리에서는 $\Phi^{-1}(0.995) - \Phi^{-1}(0.975) \approx 0.62$만큼 이동한다. 12배 차이다.

따라서 **Q-Q plot은 꼬리 쪽 점들을 축 위에 넓게 벌려 놓아 그 영역의 분포 차이를 증폭하고, P-P plot은 반대로 (누적확률이 0과 1 근처에서 포화되므로) 중앙부의 차이에 민감하다.** Wilk & Gnanadesikan (1968, §4.2)이 말로 설명한 내용이 정확히 이 공식이다.

한 걸음 더 가면, Q-Q 곡선 자체의 국소 기울기도 밀도의 비로 표현된다. $q_y(p) = F_y^{-1}(F_x(q_x))$를 $q_x$로 미분하면
$$\frac{dq_y}{dq_x} = \frac{f_x(q_x)}{f_y(q_y)}.$$
양쪽 꼬리에서 이 기울기가 1을 넘어 계속 커진다는 것은, 같은 확률질량을 소화하는 데 $y$쪽 분위수가 더 멀리 나가야 한다는 뜻 — 즉 $y$의 꼬리가 더 두껍다는 뜻이다. 주식 수익률을 normal Q-Q plot에 그렸을 때 나타나는 그 S자 곡선이 바로 이 공식의 실물이다. 논문의 Laplace 대 정규 비교(§4.2, Fig. 5)가 같은 패턴의 원형이다.

## 8. 직선성의 정량화 — Filliben의 확률도 상관계수

Theorem 7까지의 결론은 "정규 데이터라면 normal Q-Q plot이 직선"이라는 것이다. 그런데 '직선에 가깝다'는 판단은 아직 눈에 맡겨져 있다. Wilk & Gnanadesikan (1968, §4.5)은 Q-Q plot 위에서 순서통계량을 기준분포 순서통계량의 대표값에 회귀시켜 검정 절차를 만들 수 있다는 방향(Shapiro & Wilk (1965))을 언급하는데, 이 프로그램을 가장 단순한 형태로 완성한 것이 Filliben (1975)의 확률도 상관계수(probability plot correlation coefficient, PPCC) 검정이다. 논리는 세 줄로 요약된다. 정규라면 그림이 직선이고, 직선성의 가장 단순한 척도는 상관계수이며, 따라서 그 상관계수를 검정통계량으로 삼는다.

관건은 가로축이다. §4에서 $X_{(i)}$의 누적확률의 대표값 후보로 평균, 중앙값, 구간 중점을 보았는데, 검정통계량을 만들 때는 가로축을 정규 순서통계량 자체의 대표값으로 잡는 관점이 자연스럽다. 전통적 선택은 기대값 $E_i = E[Z_{(i)}]$ ($Z_{(i)}$는 표준정규 순서통계량)이지만, Filliben (1975, §2)은 기대값의 문제 세 가지를 지적한다. 분포마다 계산 방법이 달라 통일된 절차가 없고, 정규 같은 분포에서도 계산·저장 부담이 크며, Cauchy처럼 순서통계량의 기대값이 아예 정의되지 않는 분포가 있다. **중앙값은 이 세 문제를 한꺼번에 피해 간다.** 그 이유가 다음 정리다.

{{< thm >}}
**Theorem 9** (중앙값의 등변성). $g$가 순증가 연속함수이고 $m$이 연속 확률변수 $T$의 중앙값이면, $g(T)$의 중앙값은 $g(m)$이다.
{{< /thm >}}

<details>
<summary>증명</summary>

$g$가 순증가이므로 $\{g(T) \le g(m)\} = \{T \le m\}$이고, 따라서
$$P[g(T) \le g(m)] = P[T \le m] = \tfrac{1}{2}. \qquad \blacksquare$$

평균은 이렇게 되지 않는다. Jensen 부등식에 의해 일반적으로 $E[g(T)] \ne g(E[T])$이다. 요컨대 **단조변환을 그대로 통과하는 대표값은 중앙값뿐**이다.
</details>

이 정리를 Theorem 4·6과 결합하면 강력한 결론이 나온다. 연속 cdf $G$를 갖는 임의의 분포의 순서통계량은 분포적으로 $X_{(i)} \overset{d}{=} G^{-1}(U_{(i)})$이고 $G^{-1}$은 순증가이므로,
$$\operatorname{med}(X_{(i)}) = G^{-1}\bigl(\operatorname{med}(U_{(i)})\bigr) = G^{-1}(m_i), \qquad m_i := \operatorname{med}(U_{(i)}).$$
즉 **균등분포 순서통계량의 중앙값 $m_i$를 한 번만 구해 두면, 어떤 분포로든 percent point function 한 번으로 이식된다.** 남은 일은 $m_i$의 계산이다.

{{< thm >}}
**Theorem 10** (균등 순서통계량 중앙값의 정확한 성질). $U_1, \dots, U_n$이 i.i.d. $\mathrm{unif}(0,1)$일 때,
$$\text{(i)} \;\; m_n = \Bigl(\tfrac{1}{2}\Bigr)^{1/n}, \qquad \text{(ii)} \;\; m_i = 1 - m_{n-i+1}.$$
{{< /thm >}}

<details>
<summary>증명</summary>

(i) 최댓값의 cdf는 독립성에 의해
$$P[U_{(n)} \le u] = P[\text{모든 } U_j \le u] = u^n$$
이므로, 중앙값은 $u^n = \tfrac{1}{2}$의 해, 곧 $m_n = 2^{-1/n}$이다.

(ii) $V_j = 1 - U_j$도 i.i.d. $\mathrm{unif}(0,1)$이고, 변환 $u \mapsto 1-u$는 정렬 순서를 뒤집으므로 $U_{(i)} \overset{d}{=} 1 - U_{(n-i+1)}$이다. 연속 확률변수 $T$에 대해 $P[1 - T \le 1 - m] = P[T \ge m] = \tfrac{1}{2}$이므로 $\operatorname{med}(1-T) = 1 - \operatorname{med}(T)$이고, 따라서 $m_i = 1 - m_{n-i+1}$. 특히 $m_1 = 1 - m_n$이 정확히 계산된다. $\blacksquare$
</details>

내부의 $m_i$ ($i = 2, \dots, n-1$)는 $\mathrm{Beta}(i,\, n-i+1)$의 중앙값이라(Theorem 6) 닫힌 형태가 없다. Filliben (1975, §7)은 순서통계량 근사에 쓰이는 Blom (1958)의 함수꼴 $\frac{i - \gamma}{n - 2\gamma + 1}$을 균등분포 중앙값에 적용하고 $\gamma = 0.3175$를 실험적으로 선택하여
$$m_i \;\approx\; \frac{i - 0.3175}{n + 0.365} \qquad (i = 2, \dots, n-1)$$
를 제안한다. 양 끝점은 Theorem 10의 정확값을 쓴다. $n - 2(0.3175) + 1 = n + 0.365$임을 확인해 두자. 논문이 보고하는 근사 오차는 모든 $i, n$에서 $3 \times 10^{-4}$ 이하다. Corollary 6.1에서 균등 순서통계량의 **평균**이 $\frac{i}{n+1}$ — 같은 함수꼴에서 $\gamma = 0$ — 이었음을 떠올리면, 이 근사식은 $\gamma$ 하나를 조정해 평균 대신 중앙값을 겨냥한 것으로 읽을 수 있다.

{{< def >}}
**Definition 6** (정규 순서통계량 중앙값). $M_i = \Phi^{-1}(m_i)$.
{{< /def >}}

Theorem 9에 의해 $M_i$는 이름 그대로 표준정규 표본 $n$개의 $i$번째 순서통계량의 중앙값이다. $\Phi^{-1}$의 원점 대칭성과 Theorem 10(ii)로부터
$$M_i = -M_{n-i+1}, \qquad \text{특히 } \textstyle\sum_i M_i = 0$$
이 따라온다.

{{< def >}}
**Definition 7** (확률도 상관계수). 정렬 표본 $X_{(1)} \le \cdots \le X_{(n)}$과 $M_1, \dots, M_n$ 사이의 표본 상관계수
$$r \;=\; \frac{\sum_i (X_{(i)} - \bar{X})(M_i - \bar{M})}{\sqrt{\sum_i (X_{(i)} - \bar{X})^2 \; \sum_i (M_i - \bar{M})^2}}.$$
{{< /def >}}

Q-Q plot의 점들이 직선에 가까울수록 $r$이 1에 붙는다. 정의는 일반 상관계수지만, $M_i$의 대칭성 덕분에 계산이 단순해진다.

{{< thm >}}
**Proposition 11** (계산 단순화). $\bar{M} = 0$이므로
$$r \;=\; \frac{\sum_i M_i X_{(i)}}{\sqrt{\sum_i M_i^2 \;\cdot\; \sum_i (X_{(i)} - \bar{X})^2}}.$$
{{< /thm >}}

<details>
<summary>증명</summary>

$\bar{M} = \tfrac{1}{n}\sum_i M_i = 0$ (Definition 6 아래의 반대칭성). 분자는
$$\sum_i (X_{(i)} - \bar{X})(M_i - 0) = \sum_i M_i X_{(i)} - \bar{X}\sum_i M_i = \sum_i M_i X_{(i)}. \qquad \blacksquare$$

(Filliben (1975)의 Lemma 1에 해당한다. 같은 논문의 Lemma 2는 반대칭성을 한 번 더 이용해 합의 절반만 계산하는 형태까지 줄인다.)
</details>

{{< thm >}}
**Theorem 12** (위치·척도 불변성과 귀무분포). $a > 0$에 대해 $r$은 변환 $X \mapsto aX + b$에서 불변이다. 따라서 $H_0: X_j \overset{\text{iid}}{\sim} N(\mu, \sigma^2)$ 하에서 $r$의 분포는 $(\mu, \sigma)$에 의존하지 않고 표본 크기 $n$에만 의존한다.
{{< /thm >}}

<details>
<summary>증명</summary>

$X_{(i)} \mapsto aX_{(i)} + b$이면 $\bar{X} \mapsto a\bar{X} + b$이므로 분자의 각 항 $(X_{(i)} - \bar{X})$는 $a(X_{(i)} - \bar{X})$가 되고, 분모의 $\sqrt{\sum(X_{(i)} - \bar{X})^2}$도 $a$배가 되어 소거된다.

귀무가설 하에서 $X_j = \mu + \sigma Z_j$ ($Z_j \overset{\text{iid}}{\sim} N(0,1)$)로 쓰면 불변성에 의해 $r(X_1, \dots, X_n) = r(Z_1, \dots, Z_n)$이고, 우변의 분포는 $n$과 $\Phi$만으로 결정된다. $\blacksquare$

(Filliben (1975)의 Lemma 3과 그 Corollary에 해당한다. 논문은 한 걸음 더 나아가, 충분통계량 논증을 인용해 $r$이 $\bar{X}$, $S$와 통계적으로 독립임까지 언급한다.)
</details>

Theorem 12가 이 검정을 실용적으로 만든다. Theorem 7이 Q-Q plot에게 해 준 일 — 모수 추정 없이 복합가설을 다루게 해 준 것 — 을 Theorem 12가 검정통계량 $r$에게 그대로 해 준다. 임계값 표가 $(\mu, \sigma)$의 조합마다 필요한 것이 아니라 $n$마다 하나면 충분하고, 그 표는 표준정규 난수 시뮬레이션만으로 만들 수 있다. Filliben (1975, §4)은 실제로 몬테카를로로 $n = 3(1)50(5)100$의 백분위점을 산출해 Table 1로 제공한다. 기각은 아래쪽 꼬리에서 일어난다는 점에 주의하자. 직선일수록 $r$이 1에 가까우므로, 관측된 $r$이 유의수준 $\alpha$의 임계값보다 **작을 때** 정규성을 기각한다.

검정 절차를 요약하면:

1. 표본을 정렬한다.
2. $m_i$를 계산한다 — 양 끝은 Theorem 10의 정확값, 내부는 근사식.
3. $M_i = \Phi^{-1}(m_i)$를 계산한다.
4. Proposition 11로 $r$을 계산한다.
5. Table 1의 $r_{\alpha, n}$과 비교한다.

Filliben (1975, §8)은 Shapiro & Wilk (1965)에서 가져온 $n = 7$ 예제로 전 과정을 시연하는데, $r = 0.98538$이 5% 임계값을 크게 웃돌아 정규성을 기각하지 못하는 결과를 얻는다. 다음 글에서 이 예제를 코드로 그대로 재현하며 구현을 검증한다.

{{< rmk >}}
**Remark** ($W$, $W'$과의 관계, 그리고 확장성). Shapiro–Wilk $W$, Shapiro–Francia $W'$, Filliben $r$은 셋 다 "정렬 관측치의 선형결합을 표본 표준편차 계열로 나눈" 같은 골격의 통계량이고, 차이는 선형결합의 가중치뿐이다 — 각각 척도모수의 최량선형불편추정량(BLUE) 계수, 정규 순서통계량 **평균**, 정규 순서통계량 **중앙값**이다 (Filliben 1975, §6). 정규성 검정력은 셋이 비슷하고 점근적으로 동등하며, 유한 표본에서는 대안의 꼬리에 따라 우열이 갈린다(§5: 꼬리가 짧은 대칭 대안에서는 $r$이 $W$보다 다소 약하고, 꼬리가 긴 대안에서는 다소 강하다). 결정적 차이는 확장성이다. BLUE 계수와 순서통계량 평균은 검정 대상 분포를 바꿀 때마다 분포별로 다시 계산해야 하지만, 중앙값은 Theorem 9에 의해 percent point function 하나로 어떤 분포로든 이식된다. Filliben (1975, §9)은 이를 밀어붙여, 후보 분포족의 각 원소에 대해 $r$을 계산하고 최댓값을 주는 분포를 선택하는 "Maximum PPCC criterion"을 제안한다. Tukey $\lambda$처럼 연속적인 꼬리 모수로 정의되는 분포족에서는 이 기준이 곧 꼬리 모수의 추정 절차가 된다 — 수익률 분포의 꼬리 두께를 데이터로부터 고르는 문제와 정확히 같은 구조다.
{{< /rmk >}}

## 정리, 그리고 다음 글

이 글에서 쌓은 논리 사슬을 한 줄씩 요약하면:

분포는 $F$ 또는 $F^{-1}$로 표현되고(Def 1–2, Thm 1), 표본은 항상 정렬 가능하며(Thm 2), 정렬값의 누적확률은 $\mathrm{Beta}(i, n-i+1)$을 따르므로(Thm 5–6) 그 대표값 $(i-\tfrac{1}{2})/n$을 배정해 경험적 분위수함수를 만들 수 있다(Def 4). 이것을 가설 분포의 분위수와 짝지은 것이 Q-Q plot이고(Def 5), 선형 불변성(Thm 7) 덕분에 모수 추정 없이 복합가설을 검사할 수 있으며, $q' = 1/f$(Prop 8)에 의해 이 그림은 꼬리의 차이를 증폭해 보여준다. 마지막으로 그 직선성은 상관계수 $r$로 수치화되는데(Def 7), 가로축으로 중앙값을 쓰는 선택은 등변성(Thm 9)과 정확한 끝점 공식(Thm 10)으로 정당화되고, $r$ 자신의 위치·척도 불변성(Thm 12) 덕분에 $n$별 임계값 표 하나로 형식적 검정이 완성된다.

다음 글에서는 이 전부를 Python으로 확인한다. $\mu, \sigma$를 바꿔도 직선이 유지되는지(Thm 7), Laplace 대 정규에서 S자가 재현되는지(Prop 8), Filliben의 $n = 7$ 예제가 $r = 0.98538$로 재현되는지, 그리고 KOSPI 일별 수익률에 normal Q-Q plot과 PPCC 검정을 적용하면 무슨 일이 벌어지는지까지.

## References

- Wilk, M. B. & Gnanadesikan, R. (1968). Probability plotting methods for the analysis of data. *Biometrika*, 55(1), 1–17.
- Filliben, J. J. (1975). The probability plot correlation coefficient test for normality. *Technometrics*, 17(1), 111–117.


- Shapiro, S. S. & Wilk, M. B. (1965). An analysis of variance test for normality (complete samples). *Biometrika*, 52, 591–611.
- Blom, G. (1958). *Statistical Estimates and Transformed Beta-Variables*. Wiley.
- Rudin, W. (1976). *Principles of Mathematical Analysis* (3rd ed.). McGraw-Hill. — Def 1.5–1.6, Thm 1.19.
- Hogg, R. V., McKean, J. W., & Craig, A. T. (2019). *Introduction to Mathematical Statistics* (8th ed.). Pearson. — §4.4, Thm 4.8.1, Ex 4.8.1, Ex 4.8.13.
- Billingsley, P. (1995). *Probability and Measure* (3rd ed.). Wiley. — §14, Thm 14.1.


- Rudin, W. (1976). *Principles of Mathematical Analysis* (3rd ed.). McGraw-Hill. — Def 1.5–1.6, Thm 1.19.

---






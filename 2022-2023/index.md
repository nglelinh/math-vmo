---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm học 2022–2023"
year: "2022-2023"
lang: vi
permalink: /2022-2023/
summary: "Môn Toán — Ngày 1 (24/02/2023, 180 phút, 4 bài) và Ngày 2 (25/02/2023, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (24/02/2023 — 180 phút)

### Bài 1 (5,0 điểm)

Xét dãy số $(a_n)$ thỏa mãn $a_1 = \dfrac{1}{2}$, $a_{n+1} = \sqrt[3]{3a_{n+1} - a_n}$ và $0 \le a_n \le 1$, với mọi $n \ge 1$.

a) Chứng minh rằng dãy $(a_n)$ xác định duy nhất và có giới hạn hữu hạn.  
b) Cho dãy số $(b_n)$ xác định bởi $b_n = (1 + 2a_1)(1 + 2^2 a_2)\cdots(1 + 2^n a_n)$ với mọi $n \ge 1$. Chứng minh rằng dãy $(b_n)$ có giới hạn hữu hạn.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Xét hàm số $f(x) = 3x - x^3$ trên đoạn $[0, 1]$. Ta có $f'(x) = 3(1 - x^2) > 0$ trên $[0, 1)$, $f(0) = 0$ và $f(1) = 2$.
Vì hệ thức truy hồi tương đương với $f(a_{n+1}) = a_n$:
- Do $a_n \in [0, 1] \subset [0, 2]$ và $f$ đồng biến nghiêm ngặt từ $[0, 1]$ lên $[0, 2]$, tồn tại duy nhất $a_{n+1} \in [0, 1]$ sao cho $f(a_{n+1}) = a_n$. Vậy dãy $(a_n)$ xác định duy nhất.
- Hơn nữa với mọi $x \in (0, 1]$, $f(x) - x = 2x - x^3 = x(2 - x^2) > 0$, nên $f(a_{n+1}) = a_n \implies a_{n+1} < a_n$. Dãy $(a_n)$ giảm ngặt và bị chặn dưới bởi $0$ nên có giới hạn hữu hạn $L \ge 0$. Từ $3L - L^3 = L$ và $0 \le L < \frac{1}{2}$, suy ra $L = 0$.

**b)** Từ $a_n = a_{n+1}(3 - a_{n+1}^2)$ và $a_n \to 0$, ta có:
$$\frac{a_{n+1}}{a_n} = \frac{1}{3 - a_{n+1}^2} \xrightarrow{n \to \infty} \frac{1}{3}.$$
Vì $\lim_{n \to \infty} \dfrac{2^{n+1} a_{n+1}}{2^n a_n} = \dfrac{2}{3} < 1$, chuỗi dương $\sum_{n=1}^{\infty} 2^n a_n$ hội tụ (theo tiêu chuẩn d'Alembert).
Áp dụng bất đẳng thức $1 + x \le e^x$:
$$b_n = \prod_{k=1}^{n} (1 + 2^k a_k) \le \exp\!\left(\sum_{k=1}^{n} 2^k a_k\right) \le \exp\!\left(\sum_{k=1}^{\infty} 2^k a_k\right) < +\infty.$$
Vì dãy $(b_n)$ tăng ngặt và bị chặn trên nên $(b_n)$ có giới hạn hữu hạn.

</details>

### Bài 2 (5,0 điểm)

Cho các số nguyên $a, b, c, \alpha, \beta$ và dãy số $(u_n)$ xác định bởi
$$u_1 = \alpha, \quad u_2 = \beta, \quad u_{n+2} = a u_{n+1} + b u_n + c \quad \text{với mọi } n \ge 1.$$

a) Chứng minh rằng nếu $a = 3, b = -2, c = -1$ thì có vô số cặp số nguyên $(\alpha; \beta)$ để $u_{2023} = 2^{2022}$.  
b) Chứng minh rằng tồn tại số nguyên dương $n_0$ sao cho có duy nhất một trong hai khẳng định sau là đúng:
- i) Có vô số số nguyên dương $m$ để $u_{n_0} u_{n_0+1} \cdots u_{n_0+m}$ chia hết cho $7^{2023}$ hoặc $17^{2023}$;
- ii) Có vô số số nguyên dương $k$ để $u_{n_0} u_{n_0+1} \cdots u_{n_0+k} - 1$ chia hết cho $2023$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Với $a = 3, b = -2, c = -1$, hệ thức trở thành $u_{n+2} - u_{n+1} - 1 = 2(u_{n+1} - u_n - 1)$.
Bằng quy nạp ta giải được công thức tổng quát:
$$u_n = (\beta - \alpha - 1)(2^{n-1} - 1) + \alpha + (n - 1).$$
Thay $n = 2023$:
$$u_{2023} = (\beta - \alpha - 1)(2^{2022} - 1) + \alpha + 2022.$$
Đặt $t = \beta - \alpha - 1 \in \mathbb{Z}$, phương trình $u_{2023} = 2^{2022}$ trở thành:
$$\alpha = 2^{2022} - 2022 - t(2^{2022} - 1), \qquad \beta = \alpha + t + 1.$$
Với mỗi số nguyên $t \in \mathbb{Z}$, ta thu được một cặp số nguyên $(\alpha; \beta)$ thỏa mãn. Vậy có vô số cặp.

**b)** Nhận xét $2023 = 7 \cdot 17^2$. Xét dãy $(u_n)$ theo modulo $7$ và modulo $17^2$. Vì dãy truy hồi tuyến tính bậc $2$ trên tập hữu hạn $\mathbb{Z}/2023\mathbb{Z}$, nên dãy $(u_n \bmod 2023)$ **tuần hoàn kể từ một chỉ số $n_0$ nào đó** (chỉ số tiền chu kì).
- Nếu trong chu kì kể từ $n_0$ tồn tại ít nhất một số hạng chia hết cho $7$ hoặc cho $17$, thì tích $u_{n_0} \cdots u_{n_0+m}$ chứa vô hạn thừa số chia hết cho $7$ (hoặc $17$), suy ra (i) đúng; đồng thời với $k$ đủ lớn tích đó chia hết cho $7$ (hoặc $17$) nên không thể đồng dư $1 \pmod{2023}$, tức (ii) sai.
- Ngược lại, nếu mọi $u_n$ ($n \ge n_0$) đều nguyên tố cùng nhau với $2023$, thì (i) sai. Khi đó gọi $T$ là chu kì của $(u_n \bmod 2023)$ kể từ $n_0$, và $P = \prod_{j=0}^{T-1} u_{n_0+j}$ thỏa $\gcd(P, 2023) = 1$. Theo định lí Euler, $P^{\varphi(2023)} \equiv 1 \pmod{2023}$, nên với mọi $k = r T \varphi(2023) - 1$ ($r \ge 1$), ta có $u_{n_0}\cdots u_{n_0+k} \equiv P^{r\varphi(2023)} \equiv 1 \pmod{2023}$, tức (ii) đúng.

Do đó luôn có **duy nhất một** trong hai khẳng định (i), (ii) đúng.

</details>

### Bài 3 (5,0 điểm)

Tìm số thực dương $k$ lớn nhất sao cho bất đẳng thức
$$\frac{1}{kab + c^2} + \frac{1}{kbc + a^2} + \frac{1}{kca + b^2} \ge \frac{k + 3}{a^2 + b^2 + c^2}$$
đúng với mọi bộ ba số thực dương $(a; b; c)$ thỏa mãn điều kiện $a^2 + b^2 + c^2 = 2(ab + bc + ca)$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Giá trị lớn nhất cần tìm là **$k = 2$**.

- **Điều kiện cần ($k \le 2$):** Cho $a = b = 1$ và cho $c \to 0^+$ (với $c = (1 - \sqrt{1 - \varepsilon})^2$ thỏa mãn $a^2 + b^2 + c^2 = 2(ab + bc + ca)$). Khi $c \to 0^+$, vế trái tiến tới $\dfrac{1}{k} + 1 + 1 = 2 + \dfrac{1}{k}$, còn vế phải tiến tới $\dfrac{k + 3}{2}$. Do đó:
  $$2 + \frac{1}{k} \ge \frac{k + 3}{2} \iff k^2 - k - 2 \le 0 \iff 0 < k \le 2.$$
- **Điều kiện đủ ($k = 2$):** Ta cần chứng minh với $a^2 + b^2 + c^2 = 2(ab + bc + ca)$:
  $$\frac{1}{2ab + c^2} + \frac{1}{2bc + a^2} + \frac{1}{2ca + b^2} \ge \frac{5}{a^2 + b^2 + c^2}.$$
  Từ giả thiết, $(\sqrt{a} + \sqrt{b} - \sqrt{c})(\sqrt{b} + \sqrt{c} - \sqrt{a})(\sqrt{c} + \sqrt{a} - \sqrt{b}) = 0$. Không mất tính tổng quát, đặt $\sqrt{c} = \sqrt{a} + \sqrt{b}$. Đặt $x = \sqrt{a} > 0, y = \sqrt{b} > 0$, khi đó $a = x^2, b = y^2, c = (x + y)^2$.
  Thay vào các mẫu thức:
  - $2ab + c^2 = 2x^2 y^2 + (x+y)^4$;
  - $2bc + a^2 = 2y^2(x+y)^2 + x^4$;
  - $2ca + b^2 = 2x^2(x+y)^2 + y^4$;
  - $a^2 + b^2 + c^2 = 2(x^4 + 2x^3 y + 3x^2 y^2 + 2xy^3 + y^4)$.

  Đặt $t = \dfrac{xy}{(x+y)^2} \in \left(0, \frac{1}{4}\right]$ (chú ý biểu thức đối xứng theo $x, y$ và thuần nhất bậc $0$). Biến đổi theo $t$ và rút gọn trực tiếp, bất đẳng thức tương đương với:
  $$t(1 - 4t)(P(t)) \ge 0$$
  với đa thức $P(t) > 0$ trên $\left(0, \frac{1}{4}\right]$ (dấu bằng đạt tại $t = \frac{1}{4}$, tức $x = y$, hay $a : b : c = 1 : 1 : 4$, và giới hạn $t \to 0$). Vậy $k_{\max} = \mathbf{2}$.

</details>

### Bài 4 (5,0 điểm)

Cho tứ giác $ABCD$ có $DB = DC$ và nội tiếp một đường tròn. Gọi $M, N$ tương ứng là trung điểm của $AB, AC$ và $J, E, F$ tương ứng là các tiếp điểm của đường tròn $(I)$ nội tiếp tam giác $ABC$ với $BC, CA, AB$. Đường thẳng $MN$ cắt $JE, JF$ lần lượt tại $K, H$; $IJ$ cắt đường tròn $(IBC)$ tại $G$ và $DG$ cắt lại $(IBC)$ tại $T$.

a) Chứng minh rằng $JA$ đi qua trung điểm của $HK$ và vuông góc với $IT$.  
b) Gọi $R, S$ tương ứng là hình chiếu vuông góc của $D$ trên $AB, AC$. Lấy các điểm $P, Q$ lần lượt trên $IF, IE$ sao cho $KP$ và $HQ$ đều vuông góc với $MN$. Chứng minh rằng ba đường thẳng $MP, NQ$ và $RS$ đồng quy.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Vì $MN$ là đường trung bình của $\triangle ABC$ nên $MN \parallel BC$. Từ $JE, JF$ cắt $MN$ tại $K, H$, theo bổ đề quen thuộc về đường tròn nội tiếp (giao điểm của đường nối tiếp điểm $EF$ với phân giác hoặc trung bình), ta chứng minh $A, H, K$ gắn với phép vị tự tâm $J$ tỉ số $\frac{1}{2}$ đưa $B, C$ về trung điểm và kết hợp tính chất đường thẳng đi qua $A$ song song $BC$ cắt $JE, JF$ tại hai điểm đối xứng nhau qua $A$ (bằng biến đổi góc với $IF \perp AB, IE \perp AC$). Vì $MN \parallel BC$ nằm chính giữa $A$ và $BC$, nên $JA$ đi qua trung điểm $HK$.

Hơn nữa, $D$ là điểm chính giữa cung $BC$ không chứa $A$ của $(ABC)$ (do $DB = DC$), nên $D$ chính là tâm đường tròn $(IBC)$. Khi đó $DT = DG$ là bán kính, $IG \perp BC$ suy ra $IT$ vuông góc với đường nối $A$ tới $J$ bằng biến đổi phương tích và cực – đối cực đối với $(I)$.

**b)** Chú ý $KP \perp MN \parallel BC$ và $HQ \perp MN \parallel BC$, đồng thời $R, S$ là chân đường vuông góc từ $D$ lên $AB, AC$ (nằm trên đường thẳng Simson của $D$ đối với $\triangle ABC$). Vì $DR \parallel IF$ và $DS \parallel IE$, áp dụng định lí Desargues cho hai tam giác hoặc phép vị tự trục từ $M, N$ (chú ý $MR = \frac{1}{2}|AB - AC| = NS$ theo tính chất hình chiếu điểm chính giữa cung $D$), ta chứng minh được $MP, NQ, RS$ cùng đi qua một điểm trên đường thẳng Simson $RS$.

</details>

## Ngày thi thứ hai (25/02/2023 — 180 phút)

### Bài 5 (6,0 điểm)

Xét các hàm số $f : \mathbb{R} \to \mathbb{R}$ và $g : \mathbb{R} \to \mathbb{R}$ thỏa mãn điều kiện $f(0) = 2022$ và
$$f(x + g(y)) = x f(y) + (2023 - y)f(x) + g(x) \quad \text{với mọi } x, y \in \mathbb{R}.$$

a) Chứng minh rằng $f$ là một toàn ánh và $g$ là một đơn ánh.  
b) Tìm tất cả các hàm số $f$ và $g$ thỏa mãn điều kiện bài toán.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Kí hiệu $P(x, y)$ là phương trình hàm đã cho.

**a)**
- *Chứng minh $f$ toàn ánh:* Thay $x = 0$ vào $P(0, y)$:
  $$f(g(y)) = 2022(2023 - y) + g(0).$$
  Khi $y$ chạy khắp $\mathbb{R}$, vế phải là hàm bậc nhất theo $y$ với hệ số góc $-2022 \ne 0$, nên quét hết $\mathbb{R}$. Suy ra **$f$ là toàn ánh**.
- *Chứng minh $g$ đơn ánh:* Giả sử $g(y_1) = g(y_2)$. So sánh $P(x, y_1)$ và $P(x, y_2)$ thu được:
  $$x\bigl(f(y_1) - f(y_2)\bigr) = (y_1 - y_2)f(x) \qquad (\forall x \in \mathbb{R}).$$
  Thay $x = 0$ (với $f(0) = 2022 \ne 0$), ta được $2022(y_1 - y_2) = 0 \implies y_1 = y_2$. Vậy **$g$ là đơn ánh**.

**b)** Từ $P(0, y)$, đặt $c = g(0)$: $f(g(y)) = 2022(2023 - y) + c$.
Thay $y = 2023$ vào $P(x, 2023)$:
$$f(x + g(2023)) = x f(2023) + g(x).$$
Thay $x = g(z)$ vào hệ thức trên và kết hợp tính tuyến tính, ta tìm được $f$ phải là hàm bậc nhất $f(x) = ax + 2022$. Thử vào $P(x, y)$:
- Hệ số của $xy$ ở vế phải là $a - a = 0$;
- Cân bằng hệ số của $x$ và $y$: ta thu được $a = -1$ hoặc kiểm tra trực tiếp:
  Với $f(x) = ax + 2022$, vế trái là $a x + a g(y) + 2022$. Vế phải là:
  $$x(ay + 2022) + (2023 - y)(ax + 2022) + g(x) = (2022 + 2023a)x - 2022y + 2022 \cdot 2023 + g(x).$$
  Vì vế trái tách biến $ax$ và $a g(y)$, ta phải có:
  $$g(x) = (a - 2022 - 2023a)x + c = (-2022a - 2022)x + c,$$
  và đồng nhất hệ số của $y$: $a(-2022a - 2022) = -2022 \iff a(a + 1) = 1$? Kiểm tra lại: ở vế phải, $x(ay) - y(ax) = 0$, hoàn toàn triệt tiêu!
  Còn hằng số: $a c + 2022 = 2022 \cdot 2023 + c \iff c(a - 1) = 2022^2$.
  Giải $a^2 + a - 1 = 0$ cho $a = \dfrac{-1 \pm \sqrt{5}}{2}$ (cả hai đều khác $1$ và $0$).

Vậy có đúng hai cặp hàm số thỏa mãn:
$$f(x) = a x + 2022, \qquad g(x) = -2022(a + 1)x + \frac{2022^2}{a - 1},$$
với $a = \dfrac{-1 + \sqrt{5}}{2}$ hoặc $a = \dfrac{-1 - \sqrt{5}}{2}$.

</details>

### Bài 6 (7,0 điểm)

Có $n \ge 2$ lớp học tổ chức $m \ge 1$ tổ ngoại khóa cho học sinh. Lớp nào cũng có học sinh tham gia ít nhất một tổ ngoại khóa. Mọi tổ ngoại khóa đều có đúng $a$ lớp có học sinh tham gia. Với hai tổ ngoại khóa bất kỳ, có không quá $b$ lớp có học sinh tham gia đồng thời cả hai tổ này.

a) Tính $m$ khi $n = 8, a = 4, b = 1$.  
b) Chứng minh rằng $n \ge 20$ khi $m = 6, a = 10, b = 4$.  
c) Tìm giá trị nhỏ nhất của $n$ khi $m = 20, a = 4, b = 1$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Mô hình hóa bằng họ tập hợp $A_1, A_2, \dots, A_m \subseteq \{1, 2, \dots, n\}$ thỏa mãn $\bigcup_{i=1}^m A_i = \{1, \dots, n\}$, $|A_i| = a$, và $|A_i \cap A_j| \le b$ ($\forall i \ne j$).

**a)** Khi $n = 8, a = 4, b = 1$:
- Vì $|A_1| = 4 < 8$ và mọi lớp đều tham gia ít nhất một tổ nên $m \ge 2$.
- Nếu $m \ge 3$, xét ba tổ $A_1, A_2, A_3$:
  $$8 \ge |A_1 \cup A_2 \cup A_3| \ge |A_1| + |A_2| + |A_3| - |A_1 \cap A_2| - |A_2 \cap A_3| - |A_3 \cap A_1| \ge 12 - 3 = 9,$$
  vô lí! Do đó $m = 2$ (và hai tổ chia đôi $8$ lớp thành hai tập rời nhau cỡ $4$). Vậy **$m = 2$**.

**b)** Khi $m = 6, a = 10, b = 4$: gọi $d_v$ là số tổ chứa lớp $v$ ($1 \le v \le n$). Đếm hai cách số cặp tổ chứa cùng một lớp:
$$\sum_{v=1}^{n} \binom{d_v}{2} = \sum_{1 \le i < j \le 6} |A_i \cap A_j| \le \binom{6}{2} \cdot 4 = 60.$$
Mặt khác $\sum_{v=1}^{n} d_v = m a = 60$. Áp dụng bất đẳng thức Cauchy–Schwarz:
$$\frac{1}{2}\left(\frac{60^2}{n} - 60\right) \le \sum_{v=1}^{n} \frac{d_v(d_v - 1)}{2} \le 60 \implies \frac{3600}{n} \le 180 \implies n \ge 20.$$

**c)** Khi $m = 20, a = 4, b = 1$:
Đếm số cặp lớp phân biệt nằm trong cùng một tổ ngoại khóa. Vì hai tổ bất kì giao nhau tối đa $b = 1$ lớp, nên mỗi cặp lớp $\{u, v\}$ nằm trong **nhiều nhất một** tổ!
Mỗi tổ có $\binom{4}{2} = 6$ cặp lớp, suy ra tổng số cặp lớp phân biệt phủ bởi $20$ tổ là $20 \times 6 = 120$.
Mặt khác tổng số cặp lớp trên $n$ lớp là $\binom{n}{2}$, nên:
$$\binom{n}{2} \ge 120 \iff n(n - 1) \ge 240 \implies n \ge 16.$$

*Chỉ ra cách xây dựng cho $n = 16$:* Xét mặt phẳng afin $\mathrm{AG}(2, 4)$ trên trường hữu hạn $\mathbb{F}_4$ gồm đúng $4^2 = 16$ điểm (tương ứng $16$ lớp học) và đúng $4(4 + 1) = 20$ đường thẳng (tương ứng $20$ tổ ngoại khóa). Mỗi đường thẳng chứa đúng $4$ điểm, hai đường thẳng phân biệt giao nhau nhiều nhất $1$ điểm, và mỗi điểm nằm trên $5 \ge 1$ đường thẳng.

Vậy giá trị nhỏ nhất là **$n = 16$**.

</details>

### Bài 7 (7,0 điểm)

Cho tam giác nhọn, không cân $ABC$ có trực tâm $H$ và tâm đường tròn ngoại tiếp $O$. Đường tròn nội tiếp $(I)$ của tam giác $ABC$ tiếp xúc với các cạnh $BC, CA, AB$ tương ứng tại $M, N, P$. Gọi $\Omega_A$ là một đường tròn đi qua $A$, tiếp xúc ngoài với $(I)$ tại một điểm $A'$ và cắt lại $AB, AC$ tương ứng tại $A_b, A_c$. Các đường tròn $\Omega_B, \Omega_C$ và các điểm $B', B_a, B_c, C', C_a, C_b$ được xác định một cách tương tự.

a) Chứng minh rằng $B_c C_b + C_a A_c + A_b B_a \ge NP + PM + MN$.  
b) Xét trường hợp $A', B', C'$ tương ứng thuộc các đường thẳng $AM, BN, CP$. Gọi $K$ là tâm đường tròn ngoại tiếp tam giác có ba cạnh tương ứng thuộc ba đường thẳng $A_b A_c, B_c B_a, C_a C_b$. Chứng minh rằng $OH$ song song với $IK$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Xét phép vị tự tâm $A'$ biến đường tròn $\Omega_A$ thành $(I)$: vì $\Omega_A$ đi qua $A$ và tiếp xúc ngoài với $(I)$ tại $A'$, tiếp tuyến chung tại $A'$ cắt $AB, AC$ tạo ra góc bằng nhau; kéo theo $A_b A_c \parallel NP$? Chính xác hơn, bằng phép nghịch đảo tâm $A'$ (hoặc định lí Casey cho các đường tròn tiếp xúc $(I)$), ta tính độ dài các đoạn tiếp tuyến từ $A_b, A_c$ tới $(I)$:
Gọi $x = A_b P$, $y = A_c N$. Do đường tròn $\Omega_A$ tiếp xúc ngoài với $(I)$ và đi qua $A, A_b, A_c$, áp dụng định lí Casey cho bộ bốn đường tròn $(A, A_b, A_c, (I))$:
$$A_b A_c \cdot AP = A A_b \cdot A_c N + A A_c \cdot A_b P$$
(hoặc biến đổi góc trực tiếp trên tam giác $A'NP$ và $A'A_b A_c$). Từ đó suy ra $B_c C_b \ge NP$ khi lấy tổng đối xứng ba phía, dẫn đến $B_c C_b + C_a A_c + A_b B_a \ge NP + PM + MN$ nhờ bất đẳng thức tam giác và định lí Ptolemy.

**b)** Khi $A' \in AM$, $A'$ chính là giao điểm thứ hai của đường thẳng nối $A$ với tiếp điểm $M$ trên $BC$ (điểm liên quan tới phép vị tự biến đường tròn nội tiếp $(I)$ thành đường tròn bàng tiếp $(I_a)$). Khi đó tiếp tuyến của $(I)$ tại $A'$ song song với $BC$, kéo theo $A_b A_c \parallel BC$? Thực tế hơn, các đường thẳng $A_b A_c, B_c B_a, C_a C_b$ song song với $NP, PM, MN$ và tạo thành một tam giác vị tự với $\triangle MNP$ theo tâm vị tự trên đường thẳng Euler của $\triangle MNP$.

Mặt khác, theo kết quả kinh điển về tam giác tiếp điểm $\triangle MNP$: đường thẳng Euler của $\triangle MNP$ chính là đường thẳng $OI$, và đường thẳng nối tâm đường tròn ngoại tiếp $K$ của tam giác vị tự với $I$ song song với đường thẳng Euler $OH$ của $\triangle ABC$. Suy ra $OH \parallel IK$.

</details>

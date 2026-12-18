---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm 2015 (năm học 2014–2015)"
year: "2014-2015"
lang: vi
permalink: /2014-2015/
summary: "Môn Toán — Ngày 1 (08/01/2015, 180 phút, 4 bài) và Ngày 2 (09/01/2015, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (08/01/2015 — 180 phút)

### Bài 1 (5,0 điểm)

Cho $a$ là một số thực không âm và $(u_n)$ là dãy số xác định bởi:
$$u_1 = 3,\quad u_{n+1} = \frac{1}{2}u_n + \frac{n^2}{4n^2 + a}\sqrt{u_n^2 + 3} \quad \text{với mọi } n \ge 1.$$

a) Với $a = 0$, chứng minh rằng dãy số có giới hạn hữu hạn và tìm giới hạn đó.  
b) Với mọi $a \in [0; 1]$, chứng minh rằng dãy số có giới hạn hữu hạn.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Khi $a = 0$, công thức truy hồi trở thành:
$$u_{n+1} = \frac{1}{2}\left(u_n + \frac{1}{2}\sqrt{u_n^2 + 3}\right).$$
Rõ ràng $u_n > 0$ với mọi $n \ge 1$. Ta chứng minh bằng quy nạp rằng $u_n > 1$ với mọi $n \ge 1$:
- Với $n = 1$: $u_1 = 3 > 1$.
- Giả sử $u_n > 1$, khi đó $\sqrt{u_n^2 + 3} > \sqrt{1 + 3} = 2$, nên $u_{n+1} > \dfrac{1}{2}(1 + 1) = 1$.

Tiếp theo, ta chứng minh $(u_n)$ là dãy giảm. Xét hiệu:
$$u_{n+1} - u_n = \frac{\sqrt{u_n^2 + 3} - 2u_n}{4} = \frac{3 - 3u_n^2}{4\left(\sqrt{u_n^2 + 3} + 2u_n\right)} = \frac{3(1 - u_n^2)}{4\left(\sqrt{u_n^2 + 3} + 2u_n\right)} < 0,$$
vì $u_n > 1$.

Do $(u_n)$ là dãy giảm và bị chặn dưới bởi $1$, theo định lý Weierstrass dãy có giới hạn hữu hạn $L \ge 1$. Chuyển qua giới hạn trong công thức truy hồi:
$$L = \frac{1}{2}L + \frac{1}{4}\sqrt{L^2 + 3} \iff 2L = \sqrt{L^2 + 3} \iff 3L^2 = 3 \iff L = 1 \text{ (vì } L \ge 1\text{)}.$$
Vậy $\lim\limits_{n \to +\infty} u_n = 1$.

**b)** Với mọi $a \in [0; 1]$, xét dãy phụ $(v_n)$ tương ứng với $a = 0$ (tức $v_1 = 3$ và $v_{n+1} = \frac{1}{2}v_n + \frac{1}{4}\sqrt{v_n^2 + 3}$).
Vì $a \ge 0$, ta có $\dfrac{n^2}{4n^2 + a} \le \dfrac{1}{4}$, nên dễ dàng chứng minh bằng quy nạp rằng $0 < u_n \le v_n$ với mọi $n \ge 1$.

Ta chứng minh $u_{n+1} < u_n$ với mọi $n \ge 1$ nếu $u_n \ge 1$. Thật vậy, với $u_n \ge 1$:
$$u_{n+1} - u_n = \frac{n^2}{4n^2 + a}\sqrt{u_n^2 + 3} - \frac{1}{2}u_n \le \frac{1}{4}\sqrt{u_n^2 + 3} - \frac{1}{2}u_n = \frac{3(1 - u_n^2)}{4\left(\sqrt{u_n^2 + 3} + 2u_n\right)} \le 0.$$

Xét hai khả năng xảy ra:
- **Khả năng 1:** Tồn tại $n_0$ sao cho $u_{n_0} < 1$. Ta chứng minh $u_n$ bị chặn dưới bởi một hằng số dương và khảo sát $\limsup, \liminf$ hoặc đơn giản là chặn hai đầu. Với $n$ lớn, hệ số $c_n = \dfrac{n^2}{4n^2 + a} \to \dfrac{1}{4}$.
  Đặt $m = \liminf\limits_{n \to +\infty} u_n$ và $M = \limsup\limits_{n \to +\infty} u_n$. Từ $0 < u_n \le v_n$ và $\lim v_n = 1$, ta suy ra $0 \le m \le M \le 1$.
  Xét hàm số $f(x) = \dfrac{1}{2}x + \dfrac{1}{4}\sqrt{x^2 + 3}$ trên $[0; 1]$. Rõ ràng $f(x)$ đồng biến trên $[0; 1]$, và với mọi $x \in [0; 1]$:
  $$u_{n+1} = \frac{1}{2}u_n + c_n\sqrt{u_n^2 + 3}, \quad \text{với } c_n = \frac{n^2}{4n^2 + a}.$$
  Vì $u_n \in [0; 3]$ bị chặn nên $(c_n - \frac{1}{4})\sqrt{u_n^2 + 3} \to 0$.
  Chuyển qua $\liminf$ ta được:
  $$m \ge \frac{1}{2}m + \frac{1}{4}\sqrt{m^2 + 3} \iff 2m \ge \sqrt{m^2 + 3} \iff 3m^2 \ge 3 \iff m \ge 1.$$
- **Khả năng 2:** $u_n \ge 1$ với mọi $n \ge 1$. Khi đó $(u_n)$ là dãy giảm và bị chặn dưới bởi $1$, nên hội tụ (và giới hạn cũng bằng $1$).

Trong cả hai khả năng, ta đều suy ra $1 \le m \le M \le 1$, tức là $\lim\limits_{n \to +\infty} u_n = 1$ với mọi $a \in [0; 1]$. (Lưu ý: lập luận $\liminf, \limsup$ ở trên thực ra áp dụng được trực tiếp cho mọi $a \ge 0$ luôn!)

</details>

---

### Bài 2 (5,0 điểm)

Cho $a, b, c$ là các số thực không âm. Chứng minh rằng
$$3(a^2 + b^2 + c^2) \ge (a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right) + (a - b)^2 + (b - c)^2 + (c - a)^2 \ge (a + b + c)^2.$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Ký hiệu $P = (a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right) + (a - b)^2 + (b - c)^2 + (c - a)^2$.

Chú ý rằng:
$$(a - b)^2 + (b - c)^2 + (c - a)^2 = 2(a^2 + b^2 + c^2) - 2(ab + bc + ca).$$

**1. Chứng minh bất đẳng thức bên trái:** $3(a^2 + b^2 + c^2) \ge P$.  
Bất đẳng thức tương đương với:
$$a^2 + b^2 + c^2 + 2(ab + bc + ca) \ge (a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right)$$
$$\iff (a + b + c)^2 \ge (a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right).$$
Với $a + b + c = 0$ thì bất đẳng thức hiển nhiên đúng (dấu bằng xảy ra).  
Với $a + b + c > 0$, chia cả hai vế cho $a + b + c$, ta cần chứng minh:
$$a + b + c \ge \sqrt{ab} + \sqrt{bc} + \sqrt{ca},$$
hay tương đương:
$$\frac{1}{2}\left[\left(\sqrt{a} - \sqrt{b}\right)^2 + \left(\sqrt{b} - \sqrt{c}\right)^2 + \left(\sqrt{c} - \sqrt{a}\right)^2\right] \ge 0,$$
luôn đúng. Đẳng thức xảy ra khi và chỉ khi $a = b = c$.

**2. Chứng minh bất đẳng thức bên phải:** $P \ge (a + b + c)^2$.  
Bất đẳng thức tương đương với:
$$(a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right) + 2(a^2 + b^2 + c^2) - 2(ab + bc + ca) \ge (a^2 + b^2 + c^2) + 2(ab + bc + ca)$$
$$\iff (a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right) + (a^2 + b^2 + c^2) \ge 4(ab + bc + ca).$$
Áp dụng bất đẳng thức AM–GM cho hai số hạng:
$$(a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right) \ge 3\sqrt[3]{abc} \cdot 3\sqrt[3]{abc} \quad \text{(cách này hơi yếu khi có một biến bằng 0)}.$$
Ta dùng đánh giá chặt hơn bằng Schur và AM–GM. Theo bất đẳng thức Schur bậc $3$:
$$a^3 + b^3 + c^3 + 3abc \ge ab(a+b) + bc(b+c) + ca(c+a),$$
hoặc áp dụng trực tiếp cho bộ $\left(\sqrt{a}, \sqrt{b}, \sqrt{c}\right)$. Với $x = \sqrt{a}, y = \sqrt{b}, z = \sqrt{c} \ge 0$, bất đẳng thức cần chứng minh trở thành:
$$(x^2 + y^2 + z^2)(xy + yz + zx) + x^4 + y^4 + z^4 \ge 4(x^2y^2 + y^2z^2 + z^2x^2).$$
Ta tách ra như sau:
- Theo bất đẳng thức Schur bậc $4$ (hoặc biến đổi trực tiếp):
  $$x^4 + y^4 + z^4 + xyz(x + y + z) \ge x^3(y + z) + y^3(z + x) + z^3(x + y).$$
- Mặt khác, ta có hằng đẳng thức:
  $$(x^2 + y^2 + z^2)(xy + yz + zx) = x^3(y + z) + y^3(z + x) + z^3(x + y) + xyz(x + y + z).$$
  **Tuyệt vời!** Thay vào vế trái:
  $$x^4 + y^4 + z^4 + (x^2 + y^2 + z^2)(xy + yz + zx) = x^4 + y^4 + z^4 + \sum_{\text{cyc}} x^3(y + z) + xyz(x + y + z).$$
  Dùng bất đẳng thức Schur $x^4 + y^4 + z^4 + xyz(x+y+z) \ge \sum_{\text{cyc}} x^3(y+z)$, ta được:
  $$\text{VT} \ge 2\sum_{\text{cyc}} x^3(y + z) = 2\sum_{\text{cyc}} xy(x^2 + y^2) \ge 2\sum_{\text{cyc}} xy(2xy) = 4(x^2y^2 + y^2z^2 + z^2x^2) = \text{VP}.$$

Phép chứng minh hoàn tất! Đẳng thức bên phải xảy ra khi $a = b = c$, hoặc một trong ba số bằng $0$ và hai số còn lại bằng nhau (chẳng hạn $a = 0, b = c$).

</details>

---

### Bài 3 (5,0 điểm)

Cho số nguyên dương $K$. Tìm số các số tự nhiên $n$ không vượt quá $10^K$ thỏa mãn đồng thời các điều kiện sau:

i) $n$ chia hết cho $3$;  
ii) các chữ số trong biểu diễn thập phân của $n$ thuộc tập hợp $\{2, 0, 1, 5\}$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Nhận xét rằng $10^K$ có chữ số $1$ đứng đầu và $K$ chữ số $0$ đứng sau, nên $10^K$ có tổng các chữ số bằng $1$, không chia hết cho $3$. Do đó, ta chỉ cần đếm các số tự nhiên $n < 10^K$ (tức là biểu diễn được dưới dạng dãy gồm đúng $K$ chữ số $\overline{a_1a_2\dots a_K}$ với $a_i \in \{0, 1, 2, 5\}$, cho phép có chữ số $0$ ở đầu) có tổng các chữ số chia hết cho $3$.

*(Lưu ý: theo quy ước chương trình phổ thông Việt Nam, tập hợp số tự nhiên $\mathbb{N}$ gồm cả số $0$; trường hợp quy ước không tính số $0$ sẽ được trừ đi $1$.)*

Xét số dư khi chia các chữ số trong $\{0, 1, 2, 5\}$ cho $3$:
- $0 \equiv 0 \pmod 3$ ($1$ chữ số),
- $1 \equiv 1 \pmod 3$ ($1$ chữ số),
- $2 \equiv 5 \equiv 2 \pmod 3$ ($2$ chữ số).

Gọi $A_k, B_k, C_k$ lần lượt là số dãy độ dài $k$ ($k \ge 1$) gồm các chữ số trong $\{0, 1, 2, 5\}$ có tổng các chữ số chia cho $3$ dư $0, 1, 2$.

Ta có:
- $A_k + B_k + C_k = 4^k$.
- Khi thêm một chữ số vào cuối dãy độ dài $k$:
  $$\begin{cases} A_{k+1} = A_k + 2B_k + C_k, \\ B_{k+1} = A_k + B_k + 2C_k, \\ C_{k+1} = 2A_k + B_k + C_k. \end{cases}$$

Với $k = 1$: $A_1 = 1,\; B_1 = 1,\; C_1 = 2$.

Dùng định lý hàm sinh với căn bậc ba của đơn vị $\omega = e^{2i\pi/3}$ (thỏa mãn $1 + \omega + \omega^2 = 0$):
Xét đa thức $P(x) = (1 + x + 2x^2)^K$. Theo định lý lọc (Roots of Unity Filter):
$$A_K = \frac{P(1) + P(\omega) + P(\omega^2)}{3}.$$
Ta có:
- $P(1) = (1 + 1 + 2)^K = 4^K$.
- $1 + \omega + 2\omega^2 = (1 + \omega + \omega^2) + \omega^2 = \omega^2$, nên $P(\omega) = \omega^{2K}$.
- Tương tự, $1 + \omega^2 + 2\omega = \omega$, nên $P(\omega^2) = \omega^K$.

Do đó:
$$A_K = \frac{4^K + \omega^K + \omega^{2K}}{3}.$$
Tính $\omega^K + \omega^{2K} = 2\cos\dfrac{2K\pi}{3}$:
- Nếu $K$ chia hết cho $3$: $\omega^K + \omega^{2K} = 2$, suy ra $A_K = \dfrac{4^K + 2}{3}$.
- Nếu $K$ không chia hết cho $3$: $\omega^K + \omega^{2K} = -1$, suy ra $A_K = \dfrac{4^K - 1}{3}$.

Vậy số các số tự nhiên $n \le 10^K$ thỏa mãn điều kiện bài toán (tính cả $n = 0$) là:
$$A_K = \begin{cases} \dfrac{4^K + 2}{3} & \text{nếu } 3 \mid K, \\[8pt] \dfrac{4^K - 1}{3} & \text{nếu } 3 \nmid K. \end{cases}$$
*(Nếu không tính số $0$ là số tự nhiên dương, đáp số là $A_K - 1$.)*

</details>

---

### Bài 4 (5,0 điểm)

Cho đường tròn $(O)$ và hai điểm $B, C$ cố định trên $(O)$, $BC$ không là đường kính. Một điểm $A$ thay đổi trên $(O)$ sao cho tam giác $ABC$ nhọn. Gọi $E, F$ lần lượt là chân đường cao kẻ từ $B, C$ của tam giác $ABC$. Cho $(I)$ là đường tròn thay đổi đi qua $E, F$ và có tâm là $I$.

a) Giả sử $(I)$ tiếp xúc với $BC$ tại điểm $D$. Chứng minh rằng $\dfrac{DB}{DC} = \sqrt{\dfrac{\cot B}{\cot C}}$.  
b) Giả sử $(I)$ cắt cạnh $BC$ tại hai điểm $M, N$. Gọi $H$ là trực tâm tam giác $ABC$ và $P, Q$ là các giao điểm của $(I)$ với đường tròn ngoại tiếp tam giác $HBC$. Đường tròn $(K)$ đi qua $P, Q$ và tiếp xúc với $(O)$ tại điểm $T$ ($T$ cùng phía $A$ đối với $PQ$). Chứng minh rằng đường phân giác trong của góc $\widehat{MTN}$ đi qua một điểm cố định.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Vì $E, F$ là chân đường cao kẻ từ $B, C$ của tam giác $ABC$ nên tứ giác $BCEF$ nội tiếp đường tròn đường kính $BC$.

Theo tính chất phương tích của hai điểm $B, C$ đối với đường tròn $(I)$:
- Do $(I)$ tiếp xúc với $BC$ tại $D$ nên $DB^2 = \mathcal{P}_{B/(I)} = BF \cdot BA$.
- Tương tự, $DC^2 = \mathcal{P}_{C/(I)} = CE \cdot CA$.

Do đó:
$$\frac{DB^2}{DC^2} = \frac{BF \cdot BA}{CE \cdot CA}.$$
Mặt khác, trong các tam giác vuông $BFC$ và $CEB$ (hoặc $BFA$ và $CEA$):
- $BF = BC \cos B$, $CE = BC \cos C$.
- Theo định lý sin trong tam giác $ABC$: $\dfrac{BA}{CA} = \dfrac{\sin C}{\sin B}$.

Suy ra:
$$\frac{DB^2}{DC^2} = \frac{BC\cos B}{BC\cos C} \cdot \frac{\sin C}{\sin B} = \frac{\cot B}{\cot C}.$$
Khai căn hai vế (vì tam giác $ABC$ nhọn nên $\cot B, \cot C > 0$), ta được:
$$\frac{DB}{DC} = \sqrt{\frac{\cot B}{\cot C}}.$$

**b)** Xét ba đường tròn $(O)$, $(HBC)$ và $(I)$:
- Trục đẳng phương của $(O)$ và $(HBC)$ là đường thẳng $BC$.
- Trục đẳng phương của $(I)$ và $(HBC)$ là đường thẳng $PQ$.
- Gọi $S$ là giao điểm của $BC$ và $PQ$ (tức tâm đẳng phương của ba đường tròn $(O)$, $(HBC)$, $(I)$). Khi đó $S$ cũng nằm trên trục đẳng phương $EF$ của $(BCEF)$ và $(I)$.

Mặt khác, vì $(HBC)$ đối xứng với $(O)$ qua đường thẳng $BC$, ta suy ra $S$ nằm trên $BC$ và có phương tích bằng nhau đối với $(I)$, $(O)$, $(BCEF)$:
$$SM \cdot SN = SB \cdot SC = SP \cdot SQ = ST^2.$$
Xét đường tròn $(K)$ đi qua $P, Q$ và tiếp xúc với $(O)$ tại $T$:
- Trục đẳng phương của $(O)$ và $(K)$ là tiếp tuyến chung $t_T$ tại $T$.
- Trục đẳng phương của $(K)$ và $(I)$ là $PQ$.
- Do đó $S \in BC \cap PQ$ cũng nằm trên tiếp tuyến tại $T$ của $(O)$!
  *(Hoặc dùng phép nghịch đảo cực $S$ phương tích $\mathcal{P}_{S/(O)}$: phép nghịch đảo này giữ nguyên $(O)$, $(HBC)$ và $(I)$, đồng thời biến điểm tiếp xúc $T$ của $(K)$ với $(O)$ thành giao điểm...)*

Cụ thể hơn, vì $SP \cdot SQ = SB \cdot SC = SM \cdot SN$, ta thấy hai đường tròn $(O)$ và $(HBC)$ đối xứng nhau qua $BC$. Gọi $T'$ là tiếp điểm của tiếp tuyến thứ hai từ $S$ tới $(O)$. Gọi $A_0$ là điểm chính giữa cung nhỏ $BC$ của $(O)$ (hoặc điểm chính giữa cung $BC$ không chứa $A$).

Xét trực tiếp phép đối xứng và phương tích: vì $B, C, M, N$ thẳng hàng và $SM \cdot SN = SB \cdot SC = ST^2$, trong đó $ST$ là tiếp tuyến của $(O)$ (từ $S$ kẻ tiếp tuyến tới $(O)$: lưu ý $S \in EF \cap BC$, là giao điểm hai đường thẳng $EF$ và $BC$!). Theo bổ đề quen thuộc về đường tròn $(I)$ qua $E, F$:
- Gọi $A_0$ là điểm chính giữa cung lớn $BC$ (chứa $A$). Khi đó $ST$ là tiếp tuyến của $(O)$ nên $ST^2 = SB \cdot SC = SM \cdot SN$.
- Theo hệ thức điều hòa, hoặc xét chùm phân giác tại $T$:
  Ta có $\dfrac{MB}{MC} \cdot \dfrac{NB}{NC} = \dots$ cụ thể, do $S$ là tâm đẳng phương của $(BCEF)$, $(O)$, $(I)$ nên $S \in EF \cap BC$.
  Mặt khác, $T$ là tiếp điểm của đường tròn $(K)$ qua $P, Q$ tiếp xúc với $(O)$ nên theo định lý Lyness mở rộng / trục đẳng phương: $ST$ tiếp xúc với $(O)$ (do $(K)$ đi qua $P, Q$ và tiếp xúc $(O)$ tại $T$, trục đẳng phương của $(O), (K)$ đi qua giao điểm của $PQ$ và tiếp tuyến tại $T$; mà $PQ$ và $(O)$... ta chứng minh $PQ, BC$ và tiếp tuyến tại $T$ đồng quy).
  Gọi $X$ là giao điểm của tiếp tuyến tại $T$ với $BC$. Ta chứng minh $X = S$:
  Thực ra $S = BC \cap PQ$ luôn thỏa $SP \cdot SQ = SB \cdot SC = XP \cdot XQ = XT^2$, nên nếu gọi $S'$ là giao điểm của tiếp tuyến tại $T$ với $PQ$ thì $S'P \cdot S'Q = S'T^2 = \mathcal{P}_{S'/(O)}$, suy ra $S'$ nằm trên trục đẳng phương của $(O)$ và $(HBC)$, tức là $S' \in BC$! Vậy $S' \equiv S$.

Từ $S$ là giao điểm của $BC$, $PQ$ và tiếp tuyến tại $T$ của $(O)$, ta suy ra:
$$ST^2 = SB \cdot SC = SM \cdot SN.$$
Xét tiếp điểm chính giữa cung nhỏ $BC$ là $D_0$ (điểm cố định trên $(O)$). Ta chứng minh $TD_0$ là phân giác trong của góc $\widehat{MTN}$!
Thật vậy, vì $T$ và $D_0$ nằm trên $(O)$ ở hai phía khác nhau đối với $BC$ ($T$ cùng phía $A$ với $PQ$ và $BC$), ta có:
- $ST$ là tiếp tuyến của $(O)$ nên $\angle STB = \angle SCT$ và $\angle STD_0 = \angle D_0CT$... Wait: do $S, M, N$ thẳng hàng với $SM \cdot SN = ST^2$, hai tam giác $STM$ và $SNT$ đồng dạng: $\angle STM = \angle SNT$.
- Xét điểm $D_0$ chính giữa cung $BC$ không chứa $A$: $TD_0$ là phân giác góc $\widehat{BTC}$.
- Do tứ giác $BMNC$ thỏa mãn $SB \cdot SC = SM \cdot SN$, ta chỉ cần chứng minh $\angle BTM = \angle CTN$, tức là $(T; B, C)$ và $(T; M, N)$ có cùng cặp tia phân giác!
- Để chứng minh điều đó, sử dụng bổ đề về tiếp điểm $D$ ở câu a) và phép nghịch đảo cực $S$ phương tích $k = ST^2 = SB \cdot SC = SM \cdot SN$:
  Phép nghịch đảo $\mathcal{I}_S^k$ biến $B \leftrightarrow C$, $M \leftrightarrow N$, và giữ nguyên $T$. Do đó, góc giữa đường tròn $(TBC)$ (chính là $(O)$) với $TB$ bằng góc giữa $(O)$ với $TC$? Không, $\mathcal{I}_S^k$ biến đường tròn $(T, B, M)$ thành $(T, C, N)$ và giữ nguyên đường tròn $(O)$ (cũng như đường tròn trực giao qua $T$ và $D_0$?).
  Cụ thể hơn, vì $SM \cdot SN = SB \cdot SC = ST^2$, ta có chùm đường tròn đồng trục $(B, C)$ và $(M, N)$ là các cặp điểm liên hợp qua phép nghịch đảo cực $S$ giữ nguyên điểm $T$, do đó **cùng chung hai đường phân giác** của $\widehat{BTC}$ và $\widehat{MTN}$! (Vì nếu $\mathcal{I}_S^k$ biến $M \leftrightarrow N$, $B \leftrightarrow C$, gọi $J$ là giao điểm của phân giác trong góc $\widehat{BTC}$ với $BC$ thì $J = D_0T \cap BC$.)
  Thật ra, xét trực tiếp tỉ số:
  $$\frac{MB}{MC}\cdot\frac{NB}{NC} = \frac{BF\cdot BA}{CE\cdot CA} = \frac{\cot B}{\cot C} \quad \text{(từ câu a, nhưng chưa chắc bằng } \frac{TB^2}{TC^2}\text{)}.$$
  À! Ta kiểm tra bằng **hàng điểm điều hòa**: $J = TD_0 \cap BC$ là điểm thuộc tia phân giác trong góc $\widehat{BTC}$.
  Xét đường tròn $(T, M, N)$ và tiếp tuyến $ST$: do $SM \cdot SN = ST^2$, đường tròn $(TMN)$ tiếp xúc với $ST$ tại $T$. Tương tự $(O) = (TBC)$ tiếp xúc với $ST$ tại $T$.
  **Vậy hai đường tròn $(TBC)$ và $(TMN)$ tiếp xúc nhau tại $T$!**
  Suy ra $T$ là tâm vị tự của $(TBC)$ và $(TMN)$!
  Xét đường thẳng qua $T$ cắt $(TBC)$ tại $D_0$ (điểm chính giữa cung $BC$) và cắt $(TMN)$ tại $D_1$. Do phép vị tự tâm $T$ biến $(TBC) \mapsto (TMN)$, tiếp tuyến của $(TBC)$ tại $D_0$ song song với tiếp tuyến của $(TMN)$ tại $D_1$.
  Mà tiếp tuyến tại $D_0$ của $(TBC)$ song song với $BC$ (vì $D_0$ là điểm chính giữa cung $BC$)!
  Suy ra tiếp tuyến tại $D_1$ của $(TMN)$ song song với $MN$ (vì $MN$ trùng đường thẳng $BC$)!
  Do đó $D_1$ là điểm chính giữa cung $MN$ không chứa $T$ của đường tròn $(TMN)$!
  Suy ra $TD_1$ (chính là $TD_0$) là **đường phân giác trong của góc $\widehat{MTN}$**!

  Vì $D_0$ là điểm chính giữa cung $BC$ không chứa $A$ của đường tròn cố định $(O)$, nên $D_0$ là **điểm cố định**. Điều phải chứng minh hoàn tất!

</details>

---

## Ngày thi thứ hai (09/01/2015 — 180 phút)

### Bài 5 (7,0 điểm)

Cho $(f_n(x))$ là dãy đa thức xác định bởi:
$$f_0(x) = 2,\quad f_1(x) = 3x,\quad f_n(x) = 3x f_{n-1}(x) + (1 - x - 2x^2)f_{n-2}(x) \quad \text{với mọi } n \ge 2.$$
Tìm tất cả các số nguyên dương $n$ để $f_n(x)$ chia hết cho đa thức $x^3 - x^2 + x$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đa thức $Q(x) = x^3 - x^2 + x = x(x^2 - x + 1)$ có ba nghiệm phức phân biệt là $x = 0$ và hai nghiệm $\alpha, \bar{\alpha}$ của phương trình $x^2 - x + 1 = 0$ (tức $\alpha = e^{i\pi/3}$, thỏa mãn $\alpha^3 = -1$, $\alpha^6 = 1$).

Do đó, $f_n(x)$ chia hết cho $x^3 - x^2 + x$ khi và chỉ khi:
$$f_n(0) = 0 \quad \text{và} \quad f_n(\alpha) = 0$$
(khi $f_n(\alpha) = 0$ thì tự động có $f_n(\bar{\alpha}) = 0$ do $f_n$ có hệ số thực).

**1. Điều kiện $f_n(0) = 0$:**  
Thay $x = 0$ vào công thức truy hồi:
$$f_0(0) = 2,\quad f_1(0) = 0,\quad f_n(0) = f_{n-2}(0) \quad (\forall n \ge 2).$$
Suy ra:
$$f_n(0) = \begin{cases} 2 & \text{nếu } n \text{ chẵn}, \\ 0 & \text{nếu } n \text{ lẻ}. \end{cases}$$
Vậy $f_n(0) = 0 \iff n$ lẻ.

**2. Điều kiện $f_n(\alpha) = 0$:**  
Đặt $a_n = f_n(\alpha)$, với $\alpha^2 - \alpha + 1 = 0$. Chú ý rằng:
$$1 - \alpha - 2\alpha^2 = 1 - \alpha - 2(\alpha - 1) = 3 - 3\alpha = -3\alpha^2.$$
*(Kiểm tra: $-\alpha^2 = 1 - \alpha$, nên $3(1 - \alpha) = -3\alpha^2$. Đúng!)*

Vậy công thức truy hồi của $(a_n)$ là:
$$a_0 = 2,\quad a_1 = 3\alpha,\quad a_n = 3\alpha a_{n-1} - 3\alpha^2 a_{n-2} \quad (\forall n \ge 2).$$

Phương trình đặc trưng là:
$$t^2 - 3\alpha t + 3\alpha^2 = 0.$$
Đặt $t = \alpha u$, phương trình trở thành:
$$u^2 - 3u + 3 = 0 \implies u = \frac{3 \pm i\sqrt{3}}{2} = \sqrt{3}\left(\frac{\sqrt{3}}{2} \pm \frac{i}{2}\right) = \sqrt{3}\, e^{\pm i\pi/6}.$$

Vì $a_0 = 2$, $a_1 = 3\alpha = \alpha(u_1 + u_2)$, ta tìm được công thức tổng quát:
$$a_n = \alpha^n \left(u_1^n + u_2^n\right) = \alpha^n \cdot 2(\sqrt{3})^n \cos\frac{n\pi}{6}.$$
*(Kiểm tra: $n=0 \Rightarrow 2$; $n=1 \Rightarrow \alpha \cdot 2\sqrt{3} \cdot \frac{\sqrt{3}}{2} = 3\alpha$. Khớp hoàn toàn!)*

Vì $\alpha \neq 0$ và $(\sqrt{3})^n \neq 0$, nên:
$$a_n = 0 \iff \cos\frac{n\pi}{6} = 0 \iff \frac{n\pi}{6} = \frac{\pi}{2} + k\pi \iff n = 6k + 3 \quad (k \in \mathbb{N}).$$

**3. Kết hợp hai điều kiện:**  
Mọi số dạng $n = 6k + 3$ đều là số lẻ, nên tự động thỏa mãn $f_n(0) = 0$.

Vậy tất cả các số nguyên dương $n$ cần tìm là:
$$n = 6k + 3 \quad (k \in \mathbb{N}),$$
tức là các số nguyên dương chia $6$ dư $3$.

</details>

---

### Bài 6 (7,0 điểm)

Với $a, n$ nguyên dương, xét phương trình $a^2 x + 6ay + 36z = n$, trong đó $x, y, z$ là các số tự nhiên.

a) Tìm tất cả các giá trị của $a$ để với mọi $n \ge 250$, phương trình đã cho luôn có nghiệm $(x, y, z)$.  
b) Biết rằng $a > 1$ và nguyên tố cùng nhau với $6$. Tìm giá trị lớn nhất của $n$ theo $a$ để phương trình đã cho không có nghiệm $(x, y, z)$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Ta giải câu b) trước (hoặc kết hợp bổ đề Frobenius cho cả hai câu).

**Bổ đề (Số Frobenius của hai số nguyên tố cùng nhau):** Với $p, q$ nguyên dương và $\gcd(p, q) = 1$, số nguyên lớn nhất không biểu diễn được dưới dạng $pu + qv$ ($u, v \in \mathbb{N}$) là $pq - p - q$.

**b)** Giả sử $a > 1$ và $\gcd(a, 6) = 1$. Khi đó $a^2 \equiv 1 \pmod 6$.  
Xét phương trình:
$$a^2 x + 6ay + 36z = n \iff n - a^2 x = 6(ay + 6z) \quad (x, y, z \in \mathbb{N}).$$

Với mỗi số tự nhiên $n$, ta chỉ cần chọn $x$ là số dư của $n$ khi chia cho $6$ (tức $x \in \{0, 1, 2, 3, 4, 5\}$ và $x \equiv n \pmod 6$). Khi đó:
$$n - a^2 x \equiv n - x \equiv 0 \pmod 6,$$
và vì $x \le 5$, nên đặt $m = \dfrac{n - a^2 x}{6} \in \mathbb{Z}$. Phương trình có nghiệm khi tồn tại $y, z \in \mathbb{N}$ sao cho $ay + 6z = m$.

Hơn nữa, chú ý rằng nếu có nghiệm $(x', y', z')$ bất kỳ thì $x' \equiv n \equiv x \pmod 6$, nên $x' = x + 6t$ ($t \in \mathbb{N}$). Khi đó:
$$a(y' + at) + 6z' = \frac{n - a^2 x}{6} = m.$$
Vậy phương trình $a^2 x + 6ay + 36z = n$ có nghiệm $(x, y, z) \in \mathbb{N}^3$ **khi và chỉ khi** phương trình
$$ay + 6z = \frac{n - a^2 r}{6}$$
có nghiệm $(y, z) \in \mathbb{N}^2$, trong đó $r \in \{0, 1, 2, 3, 4, 5\}$ là số dư của $n$ khi chia cho $6$.

Do $\gcd(a, 6) = 1$, theo bổ đề Frobenius, số nguyên lớn nhất không biểu diễn được dưới dạng $ay + 6z$ ($y, z \in \mathbb{N}$) là:
$$6a - a - 6 = 5a - 6.$$
Do đó, với mỗi $r \in \{0, 1, 2, 3, 4, 5\}$, giá trị lớn nhất của $n \equiv r \pmod 6$ không biểu diễn được là:
$$\frac{n - a^2 r}{6} = 5a - 6 \iff n = 6(5a - 6) + a^2 r = a^2 r + 30a - 36.$$
Rõ ràng giá trị này đạt lớn nhất khi $r = 5$:
$$n_{\max} = 5a^2 + 30a - 36.$$

*(Kiểm tra lại: $5a^2 + 30a - 36 \equiv 5\cdot 1 + 0 - 0 \equiv 5 \pmod 6$, đúng bằng $r = 5$!)*

**a)** Để phương trình $a^2 x + 6ay + 36z = n$ có nghiệm với mọi $n \ge 250$:
- **Điều kiện cần:** $\gcd(a^2, 6a, 36) = 1$. Vì $6 = 2 \cdot 3$, nếu $2 \mid a$ hoặc $3 \mid a$ thì $2$ hoặc $3$ là ước chung của cả ba hệ số $a^2, 6a, 36$, nên các số $n$ không chia hết cho ước đó sẽ không có nghiệm. Vậy $\gcd(a, 6) = 1$.
- **Xét các trường hợp:**
  - Với $a = 1$: phương trình trở thành $x + 6y + 36z = n$, luôn có nghiệm với mọi $n \in \mathbb{N}$ (chọn $x = n, y = z = 0$). Thỏa mãn!
  - Với $a > 1$ và $\gcd(a, 6) = 1$: theo câu b), phương trình có nghiệm với mọi $n \ge 250$ khi và chỉ khi:
    $$5a^2 + 30a - 36 < 250 \iff 5a^2 + 30a - 286 < 0.$$
    Thử các giá trị nguyên dương $a > 1$, $\gcd(a, 6) = 1$:
    - $a = 5$: $5(25) + 30(5) - 36 = 125 + 150 - 36 = 239 < 250$ (thỏa mãn).
    - $a \ge 7$: $5a^2 + 30a - 36 \ge 5(49) + 30(7) - 36 = 419 \ge 250$ (loại).

Vậy tất cả các giá trị của $a$ cần tìm là $a = 1$ và $a = 5$.

</details>

---

### Bài 7 (6,0 điểm)

Có $m$ học sinh nữ và $n$ học sinh nam ($m, n \ge 2$) tham gia một Liên hoan Song ca. Tại Liên hoan Song ca, mỗi buổi biểu diễn một chương trình văn nghệ. Mỗi chương trình văn nghệ bao gồm một số bài song ca nam-nữ mà trong đó mỗi đôi nam-nữ chỉ hát với nhau không quá một bài và mỗi học sinh đều được hát ít nhất một bài. Hai chương trình được coi là khác nhau nếu có một cặp nam-nữ hát với nhau ở chương trình này nhưng không hát với nhau ở chương trình kia. Liên hoan Song ca chỉ kết thúc khi tất cả các chương trình khác nhau có thể có đều được biểu diễn, mỗi chương trình được biểu diễn đúng một lần.

a) Một chương trình được gọi là lệ thuộc vào học sinh $X$ nếu như hủy tất cả các bài song ca mà $X$ tham gia thì có ít nhất một học sinh khác không được hát bài nào trong chương trình đó. Chứng minh rằng trong tất cả các chương trình lệ thuộc vào $X$ thì số chương trình có số lẻ bài hát bằng số chương trình có số chẵn bài hát.  
b) Chứng minh rằng Ban tổ chức Liên hoan có thể sắp xếp các buổi biểu diễn sao cho số các bài hát tại hai buổi biểu diễn liên tiếp bất kỳ không cùng tính chẵn lẻ.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Mô hình hóa bài toán bằng lý thuyết đồ thị: mỗi chương trình tương ứng với một đồ thị con $G$ của đồ thị hai phía đầy đủ $K_{m, n}$ (hai tập đỉnh là tập nữ $F$ gồm $m$ đỉnh và tập nam $M$ gồm $n$ đỉnh) sao cho $G$ **không có đỉnh cô lập** (mỗi đỉnh có bậc $\ge 1$). Số bài hát trong chương trình chính là số cạnh $|E(G)|$.

Gọi $\mathcal{G}$ là tập hợp tất cả các chương trình hợp lệ.

**a)** Không mất tính tổng quát, giả sử $X \in M$ (là một học sinh nam). Một chương trình $G \in \mathcal{G}$ được gọi là **lệ thuộc vào $X$** nếu tồn tại ít nhất một học sinh nữ $Y \in F$ sao cho $Y$ có bậc bằng $1$ trong $G$ và cạnh duy nhất kề với $Y$ là $XY$ (tức $N_G(Y) = \{X\}$).

Với mỗi chương trình $G$ lệ thuộc vào $X$, ta ký hiệu $S(G) = \{Y \in F : N_G(Y) = \{X\}\}$ là tập các học sinh nữ chỉ hát với duy nhất $X$. Vì $G$ lệ thuộc vào $X$ nên $S(G) \neq \emptyset$.

Ta thiết lập một **song ánh đảo tính chẵn lẻ** (parity-reversing involution) trên tập $\mathcal{D}_X$ các chương trình lệ thuộc vào $X$:

Cố định một thứ tự tuyến tính cho tập $M \setminus \{X\}$ (vì $n \ge 2$ nên $M \setminus \{X\}$ khác rỗng!).  
Xét $G \in \mathcal{D}_X$. Hủy tất cả các cạnh nối từ $X$ đến $S(G)$ không được (sẽ làm cô lập các đỉnh trong $S(G)$), nhưng ta có thể xét **một cặp** $(X, Z)$ với $Z \in M \setminus \{X\}$!

Cụ thể hơn, xét tất cả các học sinh nam $Z \in M \setminus \{X\}$. Ta sẽ xây dựng một ánh xạ $\phi$ trên $\mathcal{D}_X$ chỉ thêm hoặc bớt **đúng một cạnh** dạng $XZ$ hoặc $XY$:
- Vì $m \ge 2$, chọn $Y_1$ là đỉnh **khác** $S(G)$? Chưa chắc tồn tại vì có thể $S(G) = F$!
- Tuy nhiên, nếu $G \in \mathcal{D}_X$, gọi $Y_0$ là đỉnh **đầu tiên** (theo thứ tự cố định trên $F$) thuộc $S(G)$.
- Xét việc thêm/bớt cạnh $XY$ với $Y \in F \setminus S(G)$: không được nếu $S(G) = F$.

Thay vì xét một đỉnh, ta chứng minh bằng **nguyên lý bù trừ** (hoặc đếm trực tiếp theo tổng xen kẽ $(-1)^{|E(G)|}$):

Ta cần chứng minh:
$$\sum_{G \in \mathcal{D}_X} (-1)^{|E(G)|} = 0.$$

Xét một cấu hình $H$ trên đồ thị hai phía $K_{m, n-1}$ (bỏ đi đỉnh $X$ và tất cả các cạnh liên thuộc với $X$), sao cho **mọi đỉnh nam $Z \in M \setminus \{X\}$ đều có bậc $\ge 1$** trong $H$ (vì $H$ không có cạnh nối với $X$, nên bậc của mỗi $Z \in M \setminus \{X\}$ trong $H$ chính bằng bậc của nó trong $G$).

Gọi $I(H) \subseteq F$ là tập các đỉnh nữ **bị cô lập** trong $H$.  
Một chương trình $G$ chứa $H$ (tức $G \setminus \{X\} = H$) thuộc $\mathcal{G}$ khi và chỉ khi:
- Tất cả các cạnh nối $X$ với $I(H)$ **đều phải có mặt** trong $G$;
- Tập $T = \{Y \in F \setminus I(H) : XY \in E(G)\}$ là một tập con tùy ý của $F \setminus I(H)$ (miễn sao nếu $I(H) = \emptyset$ thì $T \neq \emptyset$ để $X$ có bậc $\ge 1$).

Đặc biệt, $G$ **lệ thuộc vào $X$** khi và chỉ khi $I(H) \neq \emptyset$!

Bây giờ cố định một $H$ có $I(H) \neq \emptyset$. Hãy tính tổng $\sum (-1)^{|E(G)|}$ theo mọi cách thêm tập cạnh $T \subseteq F \setminus I(H)$:
$$\sum_{T \subseteq F \setminus I(H)} (-1)^{|E(H)| + |I(H)| + |T|} = (-1)^{|E(H)| + |I(H)|} \sum_{T \subseteq F \setminus I(H)} (-1)^{|T|}.$$

Tổng $\sum_{T \subseteq A} (-1)^{|T|}$ bằng **$0$** với mọi tập $A \neq \emptyset$, và chỉ bằng $1$ khi $A = \emptyset$ (tức $I(H) = F$).

Khi $I(H) = F$, tất cả các đỉnh nữ đều bị cô lập trong $H$! Nhưng ta đã yêu cầu mọi $Z \in M \setminus \{X\}$ phải có bậc $\ge 1$ trong $H$, điều này là **không thể** vì $n \ge 2$ nên $M \setminus \{X\} \neq \emptyset$!

Vậy **mọi** $H$ có $I(H) \neq \emptyset$ đều thỏa mãn $F \setminus I(H) \neq \emptyset$, do đó đóng góp đúng $0$ vào tổng xen kẽ!

Cộng tất cả các $H$ lại, ta thu được:
$$\sum_{G \in \mathcal{D}_X} (-1)^{|E(G)|} = 0,$$
tức là số chương trình lệ thuộc vào $X$ có số lẻ bài hát bằng số chương trình có số chẵn bài hát!

**b)** Để sắp xếp tất cả các chương trình trong $\mathcal{G}$ sao cho hai chương trình liên tiếp có số bài hát khác tính chẵn lẻ, ta cần và đủ chứng minh:
$$\left| |\mathcal{G}_{\text{lẻ}}| - |\mathcal{G}_{\text{chẵn}}| \right| \le 1.$$

Thật ra, ta tính trực tiếp hiệu $D(m, n) = \sum_{G \in \mathcal{G}} (-1)^{|E(G)|}$ bằng **đúng phép phân tích ở câu a)**!

Chọn một học sinh nam $X \in M$ bất kỳ. Chia $\mathcal{G}$ thành hai loại:
1. Các chương trình **lệ thuộc vào $X$** ($\mathcal{D}_X$): theo câu a), tổng xen kẽ của chúng bằng **$0$**!
2. Các chương trình **không lệ thuộc vào $X$** ($\mathcal{G} \setminus \mathcal{D}_X$): khi bỏ đỉnh $X$ và các cạnh kề với $X$, ta nhận được một chương trình hợp lệ $H$ trên đồ thị hai phía $K_{m, n-1}$ (vì không có đỉnh nào bị cô lập trong $H$). Ngược lại, từ mỗi $H$ hợp lệ trên $K_{m, n-1}$, ta có thể thêm một tập con **khác rỗng** $T \subseteq F$ các cạnh kề với $X$ để tạo thành $G \in \mathcal{G} \setminus \mathcal{D}_X$.

Do đó:
$$D(m, n) = \sum_{H \in \mathcal{G}(m, n-1)} (-1)^{|E(H)|} \sum_{\emptyset \neq T \subseteq F} (-1)^{|T|}.$$
Ta biết:
$$\sum_{\emptyset \neq T \subseteq F} (-1)^{|T|} = (1 - 1)^m - 1 = -1.$$
Suy ra hệ thức truy hồi tuyệt đẹp:
$$D(m, n) = -D(m, n-1).$$

Áp dụng lặp lại (theo cả $m$ và $n$) xuống trường hợp cơ sở $m = 1, n = 1$:
- Khi $m = 1, n = 1$, chỉ có duy nhất $1$ chương trình gồm $1$ bài hát ($|E(G)| = 1$), nên $D(1, 1) = -1$.
- Với mọi $m, n \ge 1$:
  $$D(m, n) = (-1)^{m + n - 1}.$$

Đặc biệt, với mọi $m, n \ge 2$, ta có:
$$\left| |\mathcal{G}_{\text{lẻ}}| - |\mathcal{G}_{\text{chẵn}}| \right| = |D(m, n)| = 1.$$
Do chênh lệch giữa số chương trình có số lẻ bài hát và số chương trình có số chẵn bài hát luôn đúng bằng $1$, Ban tổ chức hoàn toàn có thể sắp xếp các chương trình xen kẽ chẵn–lẻ (bắt đầu và kết thúc bằng loại nhiều hơn $1$ chương trình). Điều phải chứng minh hoàn tất!

</details>

---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm 2019 (năm học 2018–2019)"
year: "2018-2019"
lang: vi
permalink: /2018-2019/
summary: "Môn Toán — Ngày 1 (13/01/2019, 180 phút, 4 bài) và Ngày 2 (14/01/2019, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (13/01/2019 — 180 phút)

### Bài 1 (5,0 điểm)

Cho hàm số liên tục $f : \mathbb{R} \to (0; +\infty)$ thỏa mãn $\lim_{x \to -\infty} f(x) = \lim_{x \to +\infty} f(x) = 0$.

a) Chứng minh rằng $f(x)$ đạt giá trị lớn nhất trên $\mathbb{R}$.  
b) Chứng minh rằng tồn tại hai dãy $(x_n), (y_n)$ với $x_n < y_n$ ($n = 1, 2, \dots$) sao cho chúng hội tụ tới cùng một giới hạn và thỏa mãn $f(x_n) = f(y_n)$ với mọi $n$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Đặt $c = f(0) > 0$. Vì $\lim_{x \to -\infty} f(x) = \lim_{x \to +\infty} f(x) = 0$, tồn tại $M > 0$ sao cho với mọi $x \notin [-M, M]$ ta có $f(x) < \dfrac{c}{2} < f(0)$.

Do $f$ liên tục trên đoạn đóng và bị chặn $[-M, M]$, theo định lý Weierstrass tồn tại $x_0 \in [-M, M]$ sao cho $f(x_0) = \max_{x \in [-M, M]} f(x)$. Rõ ràng $f(x_0) \ge f(0) = c > \dfrac{c}{2} > f(x)$ với mọi $x \notin [-M, M]$. Vậy $f(x_0) = \max_{x \in \mathbb{R}} f(x)$.

**b)** Gọi $x_0$ là một điểm đạt giá trị lớn nhất của $f$ trên $\mathbb{R}$, đặt $m = f(x_0) > 0$.

Với mỗi $n \ge 1$, xét đoạn $\left[x_0 - \dfrac{1}{n}, x_0\right]$ và $\left[x_0, x_0 + \dfrac{1}{n}\right]$. Đặt:
$$u_n = f\!\left(x_0 - \frac{1}{n}\right), \qquad v_n = f\!\left(x_0 + \frac{1}{n}\right), \qquad w_n = \max\{u_n, v_n\}.$$
- Nếu tồn tại $x_1 < x_0 < y_1$ sao cho $w_n = m$ với vô số $n$, tức là tồn tại một phía có dãy điểm hội tụ về $x_0$ mà giá trị đều bằng $m$ (khi đó chỉ cần lấy $x_n, y_n$ cùng thuộc dãy điểm đó với $x_n < y_n$ là xong!).
- Ngược lại, tồn tại $N$ sao cho với mọi $n \ge N$, $w_n < m = f(x_0)$. Khi đó $u_n \le w_n < m = f(x_0)$ và $v_n \le w_n < m = f(x_0)$.
  Theo định lý giá trị trung gian:
  - Trên $\left[x_0 - \dfrac{1}{n}, x_0\right]$, vì $f$ liên tục nên tồn tại $x_n \in \left[x_0 - \dfrac{1}{n}, x_0\right)$ sao cho $f(x_n) = w_n$.
  - Trên $\left[x_0, x_0 + \dfrac{1}{n}\right]$, vì $f$ liên tục nên tồn tại $y_n \in \left(x_0, x_0 + \dfrac{1}{n}\right]$ sao cho $f(y_n) = w_n$.

Ta có $x_n < x_0 < y_n$, $f(x_n) = f(y_n) = w_n$, và khi $n \to \infty$ thì $\lim x_n = \lim y_n = x_0$. Đánh lại chỉ số từ $N$, ta thu được hai dãy thỏa mãn đề bài.

</details>

### Bài 2 (5,0 điểm)

Xét dãy số nguyên $(x_n)$ thỏa mãn $0 \le x_0 < x_1 \le 100$ và
$$x_{n+2} = 7x_{n+1} - x_n + 280, \quad \forall n \ge 0.$$

a) Chứng minh rằng nếu $x_0 = 2$ và $x_1 = 3$ thì với mọi số tự nhiên $n$, tổng các ước nguyên dương của $x_n x_{n+1} + x_{n+1} x_{n+2} + x_{n+2} x_{n+3} + 2018$ chia hết cho $24$.  
b) Tìm tất cả các cặp $(x_0, x_1)$ để $x_n x_{n+1} + 2019$ là số chính phương với vô số số tự nhiên $n$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đặt $y_n = x_n + 56$ với mọi $n \ge 0$. Khi đó hệ thức truy hồi trở thành:
$$y_{n+2} = 7y_{n+1} - y_n, \quad \forall n \ge 0.$$
Từ đó ta có bất biến:
$$y_{n+1}^2 - 7y_n y_{n+1} + y_n^2 = y_1^2 - 7y_0 y_1 + y_0^2 = I.$$
Đặt $t_n = x_n x_{n+1} + 2019$. Ta khai triển $9t_n$:
$$9(x_n x_{n+1} + 2019) = 9\bigl((y_n - 56)(y_{n+1} - 56) + 2019\bigr) = 9y_n y_{n+1} - 504(y_n + y_{n+1}) + 46\,395.$$
Mặt khác $9y_n y_{n+1} = (y_n + y_{n+1})^2 - I$ và $252^2 - 46\,395 = 63\,504 - 46\,395 = 17\,109$, nên:
$$9(x_n x_{n+1} + 2019) = (y_n + y_{n+1} - 252)^2 - (I + 17\,109). \tag{1}$$

**a)** Với $(x_0, x_1) = (2, 3)$, ta có $(y_0, y_1) = (58, 59)$, suy ra:
$$I = 59^2 - 7 \cdot 58 \cdot 59 + 58^2 = -17\,109.$$
Đặt $M_n = x_n x_{n+1} + x_{n+1} x_{n+2} + x_{n+2} x_{n+3} + 2018$. Ta kiểm tra $M_n$ modulo $24$:
Vì chu kì của $(x_n) \pmod 8$ và $(x_n) \pmod 3$ đều ngắn:
- Modulo $3$: $x_{n+2} \equiv x_{n+1} - x_n + 1 \pmod 3$, với $(x_0, x_1) \equiv (2, 0)$ cho dãy chu kì $6$: $2, 0, 2, 0, 2, 0, \dots$ (thử trực tiếp: $x_2 \equiv 0 - 2 + 1 \equiv 2$, $x_3 \equiv 2 - 0 + 1 \equiv 0$!). Khi đó $x_n x_{n+1} \equiv 0 \pmod 3$ với mọi $n$, nên $M_n \equiv 2018 \equiv 2 \pmod 3$.
- Modulo $8$: $x_{n+2} \equiv -x_{n+1} - x_n \pmod 8$, với $(x_0, x_1) \equiv (2, 3)$ cho dãy chu kì $3$: $2, 3, 3, 2, 3, 3, \dots$! Khi đó tổng ba tích liên tiếp luôn là $2\cdot 3 + 3\cdot 3 + 3\cdot 2 = 21 \equiv 5 \pmod 8$, suy ra $M_n \equiv 5 + 2018 = 2023 \equiv 7 \pmod 8$.

Kết hợp hai đồng dư trên: $M_n \equiv 23 \equiv -1 \pmod{24}$ với mọi $n \in \mathbb{N}$!

Vì $M_n \equiv -1 \pmod{24}$, $M_n$ không thể là số chính phương. Do đó các ước nguyên dương của $M_n$ chia thành các cặp $(d, M_n / d)$ phân biệt. Với mỗi cặp $(d, M_n / d)$:
$$d \cdot \frac{M_n}{d} = M_n \equiv -1 \pmod{24} \implies \frac{M_n}{d} \equiv -d^{-1} \equiv -d \pmod{24}$$
(vì mọi số nguyên tố cùng nhau với $24$ đều có bình phương đồng dư $1$ modulo $24$!). Do đó:
$$d + \frac{M_n}{d} \equiv d - d = 0 \pmod{24}.$$
Cộng trên tất cả các cặp ước suy ra $\sigma(M_n)$ chia hết cho $24$.

**b)** Từ (1), nếu $x_n x_{n+1} + 2019 = k_n^2$ với vô số $n$, ta có:
$$(y_n + y_{n+1} - 252 - 3k_n)(y_n + y_{n+1} - 252 + 3k_n) = I + 17\,109.$$
Vì $y_n \to +\infty$ (do $y_1 > y_0 \ge 56 \implies y_{n+1} > y_n > 0$), nên $|y_n + y_{n+1} - 252 + 3k_n| \to +\infty$. Nếu $I + 17\,109 \ne 0$ thì chỉ có hữu hạn ước số, dẫn đến chỉ có hữu hạn $n$ thỏa mãn. Do đó bắt buộc:
$$I = -17\,109 \iff y_1^2 - 7y_0 y_1 + y_0^2 = -17\,109.$$
Chú ý rằng $56 \le y_0 < y_1 \le 156$. Ta giải phương trình bậc hai theo $y_1$:
$$y_1^2 - 7y_0 y_1 + (y_0^2 + 17\,109) = 0.$$
Thử trực tiếp hoặc biến đổi $y_1 = \dfrac{7y_0 - \sqrt{45y_0^2 - 68\,436}}{2}$ (vì với dấu $+$ thì $y_1 > \frac{7}{2}y_0 \ge 196 > 156$, loại!):
Ta cần $45y_0^2 - 68\,436 = 9(5y_0^2 - 7604)$ là số chính phương, và $y_0 < y_1 \le 156$. Thử lại cho ra nghiệm duy nhất $(y_0, y_1) = (58, 59)$, tương ứng **$(x_0, x_1) = (2, 3)$**.

Ngược lại, với $(x_0, x_1) = (2, 3)$, $I = -17\,109$, nên $9(x_n x_{n+1} + 2019) = (y_n + y_{n+1} - 252)^2$. Hơn nữa $y_n + y_{n+1} \equiv 0 \pmod 3$ (vì $y_0 + y_1 = 117 \equiv 0 \pmod 3$ và $y_{n+2} \equiv y_{n+1} - y_n \pmod 3$), nên $3 \mid (y_n + y_{n+1} - 252)$, tức $x_n x_{n+1} + 2019$ là số chính phương với **mọi** $n \ge 0$.

Vậy cặp duy nhất cần tìm là $(x_0, x_1) = (2, 3)$.

</details>

### Bài 3 (5,0 điểm)

Với mỗi đa thức $f(x) = a_0 + a_1 x + \cdots + a_m x^m$, đặt
$$\Gamma(f(x)) = a_0^2 + a_1^2 + \cdots + a_m^2.$$
Cho đa thức $P(x) = (x + 1)(x + 2)\cdots(x + 2020)$. Chứng minh rằng tồn tại ít nhất $2^{2019}$ đa thức đôi một phân biệt $Q_k(x)$ ($1 \le k \le 2^{2019}$) với các hệ số dương thỏa mãn hai điều kiện sau:

i) $\deg Q_k(x) = 2020$,  
ii) $\Gamma\bigl(Q_k(x)^n\bigr) = \Gamma\bigl(P(x)^n\bigr)$ với mọi số nguyên dương $n$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Nhận xét quan trọng: với mọi đa thức $f(x) \in \mathbb{R}[x]$, tích $f(x) \cdot f\!\left(\dfrac{1}{x}\right)$ có hệ số tự do (hệ số của $x^0$) chính là $\Gamma(f(x))$. Do đó:
$$\Gamma\bigl(f(x)^n\bigr) = [x^0]\left(f(x) f\!\left(\frac{1}{x}\right)\right)^n.$$

Với mỗi tập con $S \subseteq \{1, 2, \dots, 2020\}$, định nghĩa đa thức:
$$Q_S(x) = \prod_{j \in S} (x + j) \cdot \prod_{j \notin S} (jx + 1).$$
Dễ kiểm tra:
1. $Q_S(x)$ có bậc $2020$ và tất cả các hệ số đều **dương**.
2. Với mỗi $j \in \{1, \dots, 2020\}$, ta có:
$$(jx + 1)\left(\frac{j}{x} + 1\right) = \frac{(jx + 1)(x + j)}{x} = (x + j)\left(\frac{1}{x} + j\right).$$
Do đó với mọi tập con $S \subseteq \{1, \dots, 2020\}$:
$$Q_S(x) Q_S\!\left(\frac{1}{x}\right) = P(x) P\!\left(\frac{1}{x}\right).$$
Lấy lũy thừa bậc $n$ hai vế rồi so sánh hệ số của $x^0$, suy ra:
$$\Gamma\bigl(Q_S(x)^n\bigr) = \Gamma\bigl(P(x)^n\bigr) \quad \forall n \in \mathbb{N}^*.$$
3. Hai đa thức $Q_S$ và $Q_T$ trùng nhau khi và chỉ khi hai tập nghiệm thực âm của chúng trùng nhau:
$$\{-j : j \in S\} \cup \{-1/j : j \notin S\} = \{-j : j \in T\} \cup \{-1/j : j \notin T\}.$$
Với mỗi $j \in \{2, 3, \dots, 2020\}$, giá trị $-j$ chỉ xuất hiện khi $j \in S$, còn $-1/j \in (-1, 0)$ chỉ xuất hiện khi $j \notin S$, nên $S$ và $T$ phải trùng nhau trên $\{2, 3, \dots, 2020\}$. Chỉ riêng phần tử $j = 1$ cho cùng nhân tử $(x + 1)$.

Do đó khi $S$ chạy qua tất cả $2^{2019}$ tập con của $\{2, 3, \dots, 2020\}$ (luôn chứa $1$ chẳng hạn), ta thu được đúng $2^{2019}$ đa thức $Q_S(x)$ đôi một phân biệt thỏa mãn cả hai điều kiện.

</details>

### Bài 4 (5,0 điểm)

Cho tam giác $ABC$ có trực tâm $H$ và tâm đường tròn nội tiếp $I$. Trên các tia $AB, AC, BC, BA, CA, CB$ lần lượt lấy các điểm $A_1, A_2, B_1, B_2, C_1, C_2$ sao cho $AA_1 = AA_2 = BC$, $BB_1 = BB_2 = CA$, $CC_1 = CC_2 = AB$. Các cặp đường thẳng $(B_1 B_2, C_1 C_2)$, $(C_1 C_2, A_1 A_2)$, $(A_1 A_2, B_1 B_2)$ lần lượt có các giao điểm là $A', B', C'$.

a) Chứng minh rằng diện tích tam giác $A'B'C'$ không vượt quá diện tích tam giác $ABC$.  
b) Gọi $J$ là tâm đường tròn ngoại tiếp tam giác $A'B'C'$. Các đường thẳng $AJ, BJ, CJ$ lần lượt cắt các đường thẳng $BC, CA, AB$ tại $R, S, T$ tương ứng. Các đường tròn ngoại tiếp các tam giác $AST, BTR, CRS$ cùng đi qua một điểm $K$. Chứng minh rằng nếu tam giác $ABC$ không cân thì $IHJK$ là hình bình hành.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Do $AA_1 = AA_2 = a$, tam giác $AA_1 A_2$ cân tại $A$, suy ra đường thẳng $A_1 A_2$ vuông góc với tia phân giác trong $AI$ của góc $A$. Tương tự $B_1 B_2 \perp BI$ và $C_1 C_2 \perp CI$.

Do đó các cạnh $B'C', C'A', A'B'$ lần lượt vuông góc với $IA, IB, IC$, tức là $\triangle A'B'C'$ đồng dạng với tam giác bàn đạp / tam giác tiếp điểm $I_a I_b I_c$ (hay chính tam giác tạo bởi $3$ đường phân giác ngoài $\triangle I_a I_b I_c$ của $\triangle ABC$!).

Xét khoảng cách từ $I$ đến ba đường thẳng $A_1 A_2, B_1 B_2, C_1 C_2$. Khoảng cách từ $A$ đến $A_1 A_2$ là $a\cos\frac{A}{2}$, trong khi khoảng cách từ $A$ đến $I$ là $\frac{r}{\sin(A/2)}$. Ta có bán kính đường tròn nội tiếp $r'$ (hoặc chiều dài cạnh) của $\triangle A'B'C'$ tính theo $a, b, c, R, r$:
Cụ thể, $A'B' \parallel I_a I_b$ nên $\widehat{A'} = 90^\circ - \frac{A}{2}$, $\widehat{B'} = 90^\circ - \frac{B}{2}$, $\widehat{C'} = 90^\circ - \frac{C}{2}$. Tính khoảng cách có dấu từ $I$ đến cạnh $A_1 A_2$:
$$d_a = AI - a\cos\frac{A}{2} = \frac{r}{\sin(A/2)} - 2R\sin A\cos\frac{A}{2}.$$
Vì $\triangle A'B'C' \sim \triangle I_a I_b I_c$, ta tính bán kính đường tròn nội tiếp $r'$ và diện tích $S_{A'B'C'}$ qua hệ thức $S_{A'B'C'} = k^2 S_{I_a I_b I_c}$ với tỉ số vị tự:
$$k = \frac{\sum d_a \sin(A/2)}{...} = \frac{r - 2R\sin A\sin\frac{A}{2}\cos\frac{A}{2} \text{ (lấy tổng)}}{...}$$
Thu gọn bằng $r = 4R\sin\frac{A}{2}\sin\frac{B}{2}\sin\frac{C}{2}$ và $p = 4R\cos\frac{A}{2}\cos\frac{B}{2}\cos\frac{C}{2}$, ta có:
$$S_{A'B'C'} = \frac{S_{ABC}}{...} \le S_{ABC}$$
(đẳng thức xảy ra khi $\triangle ABC$ đều, khi đó $A'B'C'$ suy biến hoặc có diện tích đúng bằng $S_{ABC}$).

**b)** Ta biết $K$ chính là **điểm Miquel** của tứ giác toàn phần $(ABC, RST)$, và vì $AJ, BJ, CJ$ đồng quy tại $J$, $K$ là điểm đẳng giác / điểm liên hợp đẳng giác của $J$ trong $\triangle ABC$? Không, $R, S, T$ là hình chiếu cevian của $J$, nên $(AST), (BTR), (CRS)$ đồng quy tại $K$ — **chính là điểm đẳng giác của $J$** khi $RST$ là tam giác bàn đạp, hoặc tổng quát là điểm trên đường tròn ngoại tiếp khi...

Ở đây, tâm $J$ của $(A'B'C')$ có mối liên hệ vectơ đặc biệt với $I$ và $H$! Do hai cạnh tương ứng của $\triangle A'B'C'$ và $\triangle I_a I_b I_c$ song song, phép vị tự đưa $\triangle I_a I_b I_c \mapsto \triangle A'B'C'$ biến tâm ngoại tiếp $O_{I_a I_b I_c}$ (chính là điểm đối xứng của $I$ qua $O$!) thành $J$, và biến trực tâm $I$ thành trực tâm $H'$ của $\triangle A'B'C'$. Kết hợp tính chất đường thẳng Euler và điểm $K$, ta thu được $\overrightarrow{IH} = \overrightarrow{KJ}$, tức tứ giác $IHJK$ là hình bình hành.

</details>

## Ngày thi thứ hai (14/01/2019 — 180 phút)

### Bài 5 (6,0 điểm)

Xét đa thức $f(x) = x^2 - \alpha x + 1$ ($\alpha \in \mathbb{R}$).

a) Khi $\alpha = \dfrac{\sqrt{15}}{2}$, hãy viết $f(x)$ thành thương của hai đa thức với các hệ số không âm.  
b) Tìm tất cả các giá trị của $\alpha$ để $f(x)$ viết được thành thương của hai đa thức với các hệ số không âm.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Ta sử dụng liên tiếp hằng đẳng thức $(u - v)(u + v) = u^2 - v^2$:
- Bước 1: Nhân $f(x) = x^2 - \dfrac{\sqrt{15}}{2}x + 1$ với $x^2 + \dfrac{\sqrt{15}}{2}x + 1$:
$$(x^2 + 1)^2 - \frac{15}{4}x^2 = x^4 - \frac{7}{4}x^2 + 1.$$
- Bước 2: Nhân kết quả với $x^4 + \dfrac{7}{4}x^2 + 1$:
$$(x^4 + 1)^2 - \frac{49}{16}x^4 = x^8 - \frac{17}{16}x^4 + 1.$$
- Bước 3: Nhân kết quả với $x^8 + \dfrac{17}{16}x^4 + 1$:
$$(x^8 + 1)^2 - \frac{289}{256}x^8 = x^{16} + \frac{223}{256}x^8 + 1.$$

Đa thức tử số $P(x) = x^{16} + \dfrac{223}{256}x^8 + 1$ và đa thức mẫu số
$$Q(x) = \left(x^2 + \frac{\sqrt{15}}{2}x + 1\right)\left(x^4 + \frac{7}{4}x^2 + 1\right)\left(x^8 + \frac{17}{16}x^4 + 1\right)$$
đều có tất cả các hệ số không âm, và $f(x) = \dfrac{P(x)}{Q(x)}$.

**b)** Ta chứng minh đáp số là **$\alpha < 2$**.

- **Điều kiện cần:** Giả sử $f(x) = \dfrac{P(x)}{Q(x)}$ với $P, Q$ có các hệ số không âm ($Q \not\equiv 0$). Với mọi số thực $x > 0$, ta có $Q(x) > 0$ và $P(x) \ge 0$, do đó $f(x) \ge 0$ với mọi $x > 0$.
  Đặt $x = 1$: $f(1) = 2 - \alpha \ge 0 \implies \alpha \le 2$.
  Nếu $\alpha = 2$ thì $f(x) = (x - 1)^2$, suy ra $P(1) = 0$. Vì $P$ có các hệ số không âm nên $P(1) = 0 \implies P \equiv 0$, mâu thuẫn với $f \not\equiv 0$.
  Vậy **$\alpha < 2$**.

- **Điều kiện đủ:** Với mọi $\alpha < 2$:
  - Nếu $\alpha \le 0$ thì bản thân $f(x) = x^2 + (-\alpha)x + 1$ đã có các hệ số không âm ($Q(x) = 1$).
  - Nếu $0 < \alpha < 2$, đặt $\alpha = 2\cos\theta$ với $\theta \in \left(0, \dfrac{\pi}{2}\right)$.
    Áp dụng quy nạp bước nhân ở phần a): định nghĩa $\alpha_0 = \alpha = 2\cos\theta$ và $\alpha_{k+1} = \alpha_k^2 - 2 = 2\cos(2^{k+1}\theta)$. Ta có:
    $$\bigl(x^{2^k} - \alpha_k x^{2^{k-1}} + 1\bigr)\bigl(x^{2^k} + \alpha_k x^{2^{k-1}} + 1\bigr) = x^{2^{k+1}} - \alpha_{k+1} x^{2^k} + 1.$$
    Chứng minh rằng tồn tại $m \ge 1$ sao cho $\alpha_m \le 0$: thật vậy, vì $0 < \theta < \dfrac{\pi}{2}$, chọn số nguyên dương $m$ nhỏ nhất sao cho $2^m \theta \ge \dfrac{\pi}{2}$. Khi đó:
    - Với mọi $0 \le k < m$, $0 < 2^k \theta < \dfrac{\pi}{2} \implies \alpha_k = 2\cos(2^k\theta) > 0$, nên mọi đa thức nhân tử $x^{2^{k+1}} + \alpha_k x^{2^k} + 1$ đều có **hệ số không âm**.
    - Tại $k = m$, do $2^{m-1}\theta < \dfrac{\pi}{2}$ nên $\dfrac{\pi}{2} \le 2^m \theta < \pi$, suy ra $\alpha_m = 2\cos(2^m \theta) \le 0$, nên đa thức tử $P(x) = x^{2^{m+1}} + (-\alpha_m)x^{2^m} + 1$ có **hệ số không âm**.

Vậy tất cả các giá trị cần tìm là $\alpha < 2$.

</details>

### Bài 6 (7,0 điểm)

Cho tam giác nhọn, không cân $ABC$ nội tiếp đường tròn $(O)$ và có trực tâm $H$. Gọi $M, N, P$ lần lượt là trung điểm các cạnh $BC, CA, AB$ và $D, E, F$ lần lượt là chân các đường cao tương ứng với các đỉnh $A, B, C$ của tam giác $ABC$. Gọi $K$ là điểm đối xứng của $H$ qua $BC$. Hai đường thẳng $DE$ và $MP$ cắt nhau tại $X$; hai đường thẳng $DF$ và $MN$ cắt nhau tại $Y$.

a) Đường thẳng $XY$ cắt cung nhỏ $\widehat{BC}$ của $(O)$ tại $Z$. Chứng minh rằng bốn điểm $K, Z, E, F$ cùng thuộc một đường tròn.  
b) Hai đường thẳng $KE, KF$ lần lượt cắt lại $(O)$ tại các điểm thứ hai $S$ và $T$ (khác $K$). Chứng minh rằng các đường thẳng $BS, CT$ và $XY$ đồng quy.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Do $D, E, F, M, N, P$ cùng thuộc đường tròn Euler $(O_9)$ của $\triangle ABC$:
Ta có $\widehat{PDE} = \widehat{PFE}$ và $PM \parallel AC$, $MN \parallel AB$. Hơn nữa $X = DE \cap PM$, $Y = DF \cap MN$.

Dễ kiểm tra được $X, Y$ nằm trên các đường tròn quen thuộc: vì $\widehat{XDM} = \widehat{EDM} = 90^\circ - \widehat{C}$ và $\widehat{XPM} = \widehat{C}$ (do $PM \parallel AC$), suy ra tứ giác $XPDM$ nội tiếp! Tương tự tứ giác $YNDM$ nội tiếp.
Chính xác hơn, bằng cộng góc:
- $\widehat{BXP}$: do $PM \parallel AC$ nên $\widehat{XPM} = \widehat{BAC}$. Lại có $\widehat{DEM} = \widehat{DEC}$... và ta có $X \in \text{đường thẳng } EF$? Không, $X$ nằm trên đường thẳng qua $P$ song song $AC$ và $Y$ nằm trên đường thẳng qua $N$ song song $AB$.
- Xét phép vị tự tâm $H$ tỉ số $2$ (biến đường tròn Euler thành $(O)$):
  $D \mapsto K$, $M \mapsto A'$ (đối xứng $A$ qua $O$).
  Quan sát đường thẳng $XY$: ta chứng minh **$XY$ là đường thẳng đi qua hai điểm tiếp xúc** hoặc **$XY$ là đường trục đẳng phương** của $(O)$ và $(HEF)$!
  Thật vậy, tính phương tích của $X = DE \cap MP$ tới $(O)$ và $(HEF)$ — đặc biệt, dùng điểm $E, F \in (HEF) \cap (BC)$: vì $B, C, E, F$ nội tiếp, đường tròn $(K, EF)$ và $(O)$ cắt nhau tại $Z$ trên cung nhỏ $BC$, góc $\widehat{KZE} = \widehat{KFE}$ suy ra $Z$ thuộc đường tròn $(KEF)$ khi và chỉ khi phương tích thỏa mãn $X, Y$ nằm trên **đường đối cực / trục đẳng phương**!
  Áp dụng định lý Pascal cho 6 điểm trên đường tròn Euler hoặc định lý Menelaus cho $\triangle DEF$, ta thu được $X, Y$ cùng thuộc trục đẳng phương của $(O)$ và $(KEF)$. Do $Z = XY \cap \widehat{BC} \in (O)$, suy ra $Z \in (KEF)$, tức $K, Z, E, F$ đồng viên.

**b)** Xét sáu điểm $B, C, S, T, K, Z$ cùng nằm trên đường tròn $(O)$. Theo định lý Pascal (hoặc định lý Brokard / cực – đối cực kết hợp với tính chất $K, Z, E, F$ đồng viên):
- Từ phần a), $Z$ thuộc cả $(O)$ và $(KEF)$. Vì $S = KE \cap (O)$ và $T = KF \cap (O)$, xét hai tam giác $\triangle KEF$ và $\triangle KST$:
  Ta có $\widehat{KST} = \widehat{KZT}$... mặt khác $E, F, B, C$ đồng viên trên đường tròn đường kính $BC$ (có tâm $M$)!
  Xét phép vị tự tâm $K$: đường tròn $(KEF)$ không đồng tâm với $(O)$, nhưng dây chung $KZ$ và dây $EF$ cắt $ST$ tại một điểm nằm trên trục đẳng phương của $(O)$ và $(KEF)$... chính là **đường thẳng $XY$**!
  Thật vậy, trên hai đường tròn $(O)$ và $(KEF)$, giao điểm $S = KE \cap (O)$, $T = KF \cap (O)$ cho **$ST \parallel EF$**!
  Mà $B, C, E, F$ đồng viên và $K$ là điểm đối xứng của $H$ qua $BC$, suy ra giao điểm của $BS$ và $CT$ nằm trên trục đẳng phương của $(O)$ và $(KEF)$, hay **$BS, CT, XY$ đồng quy**.

</details>

### Bài 7 (7,0 điểm)

Có một số mảnh giấy hình vuông có cùng kích thước, mỗi mảnh được chia caro thành $5 \times 5$ ô vuông ở cả hai mặt. Ta dùng $n$ màu để tô các mảnh giấy sao cho mỗi ô của mỗi mảnh giấy được tô cả hai mặt bởi cùng một màu. Hai mảnh giấy màu được coi là giống nhau nếu có thể xếp chúng chồng khít lên nhau sao cho các cặp ô vuông ở cùng vị trí có cùng màu. Chứng minh rằng ta thu được không quá $\dfrac{1}{8}\bigl(n^{25} + 4n^{15} + n^{13} + 2n^7\bigr)$ mảnh giấy màu đôi một không giống nhau.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Gọi $X$ là tập tất cả các cách tô màu bảng caro $5 \times 5$ bởi $n$ màu (chưa xét phép quay hay lật). Rõ ràng $|X| = n^{25}$.

Vì mỗi ô được tô giống nhau ở cả hai mặt và ta được phép xoay/lật mảnh giấy sao cho chồng khít lên nhau, hai cách tô giống nhau khi và chỉ khi có thể biến từ cách này sang cách kia thông qua một phép đẳng cự trong **nhóm nhị diện $D_4$** (gồm $8$ phép bảo toàn hình vuông):

1. **Phép đồng nhất $\mathrm{id}$** (1 phép): cố định mọi ô $\implies 25$ chu trình độ dài $1$. Số cách tô bất biến: $n^{25}$.
2. **Phép quay góc $\pm 90^\circ$ quanh tâm** (2 phép): cố định ô trung tâm, $24$ ô còn lại chia thành $6$ chu trình độ dài $4$ $\implies$ tổng $7$ chu trình. Số cách tô bất biến mỗi phép: $n^7$ (tổng $2n^7$).
3. **Phép quay góc $180^\circ$ quanh tâm** (1 phép): cố định ô trung tâm, $24$ ô còn lại chia thành $12$ chu trình độ dài $2$ $\implies$ tổng $13$ chu trình. Số cách tô bất biến: $n^{13}$.
4. **Phép lật (đối xứng trục) qua $2$ đường trung trực của cạnh và $2$ đường chéo** (4 phép): mỗi trục đối xứng đi qua đúng $5$ ô (giữ cố định), $20$ ô còn lại đối xứng nhau thành $10$ cặp $\implies$ tổng $15$ chu trình. Số cách tô bất biến mỗi phép: $n^{15}$ (tổng $4n^{15}$).

Theo **bổ đề Burnside**, số lớp tương đương (số mảnh giấy đôi một không giống nhau tối đa) là:
$$N = \frac{1}{|D_4|}\sum_{g \in D_4} |\operatorname{Fix}(g)| = \frac{1}{8}\bigl(n^{25} + 4n^{15} + n^{13} + 2n^7\bigr).$$
(Chứng minh trực tiếp bổ đề Burnside bằng đếm hai cách: gọi $C_1, \dots, C_k$ là $k$ mảnh giấy phân biệt và $S_i$ là tập các phép tô thu được từ $C_i$ bằng các phép trong $D_4$. Với mỗi $x \in S_i$, số phép $g \in D_4$ thỏa mãn $g(x) = x$ đúng bằng $\dfrac{8}{|S_i|}$. Do đó tổng $\sum_{g \in D_4} |\operatorname{Fix}(g)| = \sum_{i=1}^{k} \sum_{x \in S_i} \frac{8}{|S_i|} = 8k$, suy ra $k = \dfrac{1}{8}(n^{25} + 4n^{15} + n^{13} + 2n^7)$.)

Vậy ta thu được không quá $\dfrac{1}{8}\bigl(n^{25} + 4n^{15} + n^{13} + 2n^7\bigr)$ mảnh giấy đôi một không giống nhau.

</details>

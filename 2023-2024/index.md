---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm học 2023–2024"
year: "2023-2024"
lang: vi
permalink: /2023-2024/
summary: "Môn Toán — Ngày 1 (05/01/2024, 180 phút, 4 câu) và Ngày 2 (06/01/2024, 180 phút, 3 câu). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (05/01/2024 — 180 phút)

### Câu 1 (5,0 điểm)

Với mỗi số thực $x$, ta gọi $[x]$ là số nguyên lớn nhất không vượt quá $x$.

Cho dãy số $\{a_n\}_{n=1}^{\infty}$ xác định bởi: $a_n = \dfrac{1}{4^{[-\log_4 n]}}$, $\forall n \ge 1$. Đặt
$$b_n = \frac{1}{n^2}\left(\sum_{k=1}^{n} a_k - \frac{1}{a_1 + a_2}\right), \quad \forall n \ge 1.$$

a) Tìm một đa thức $P(x)$ với hệ số thực sao cho $b_n = P\!\left(\dfrac{a_n}{n}\right)$, $\forall n \ge 1$.  
b) Chứng minh rằng tồn tại một dãy số nguyên dương $\{n_k\}_{k=1}^{\infty}$ tăng thực sự sao cho
$$\lim_{k \to \infty} b_{n_k} = \frac{2024}{2025}.$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Với mỗi $n \ge 1$, tồn tại duy nhất số nguyên $m \ge 0$ sao cho $4^{m-1} < n \le 4^m$ (quy ước với $n = 1$ thì $m = 0$). Khi đó $-\log_4 n \in [-m, -m + 1)$, suy ra $[-\log_4 n] = -m$, do đó $a_n = 4^m$.

Ta tính $a_1 = 1$, $a_2 = 4$, nên $\dfrac{1}{a_1 + a_2} = \dfrac{1}{5}$. Với $4^{m-1} < n \le 4^m$ ($m \ge 1$):
$$\sum_{k=1}^{n} a_k = 1 + \sum_{j=1}^{m-1} (4^j - 4^{j-1}) \cdot 4^j + (n - 4^{m-1}) \cdot 4^m.$$
Chú ý rằng:
$$1 + 3 \sum_{j=1}^{m-1} 4^{2j-1} = 1 + \frac{3}{4} \cdot \frac{16^m - 16}{15} = 1 + \frac{16^m - 16}{20} = \frac{16^m + 4}{20} = \frac{4^{2m}}{20} + \frac{1}{5}.$$
Thay vào biểu thức $b_n$:
$$\sum_{k=1}^{n} a_k - \frac{1}{5} = \frac{4^{2m}}{20} + n \cdot 4^m - \frac{4^{2m}}{4} = n \cdot 4^m - \frac{4^{2m}}{5} = n a_n - \frac{a_n^2}{5}.$$
Chia hai vế cho $n^2$ thu được $b_n = \dfrac{a_n}{n} - \dfrac{1}{5}\!\left(\dfrac{a_n}{n}\right)^2$ (kiểm tra với $n = 1$: $b_1 = 1 - \frac{1}{5} = \frac{4}{5}$, vẫn đúng). Vậy đa thức cần tìm là:
$$P(x) = x - \frac{1}{5}x^2.$$

**b)** Xét $P(x) = x - \frac{1}{5}x^2$ trên đoạn $[1, 4]$. Ta có $P(1) = \frac{4}{5}$, $P\!\left(\frac{5}{2}\right) = \frac{5}{4}$. Vì $\frac{4}{5} < \frac{2024}{2025} < \frac{5}{4}$ và $P$ liên tục, tồn tại $x_0 \in (1, 4)$ sao cho $P(x_0) = \frac{2024}{2025}$.

Với mỗi $k \ge 1$, chọn $n_k = \left\lfloor \dfrac{4^k}{x_0} \right\rfloor + 1$. Khi $k$ đủ lớn, $4^{k-1} < n_k \le 4^k$, do đó $a_{n_k} = 4^k$ và dãy $(n_k)$ tăng thực sự. Hơn nữa:
$$\lim_{k \to \infty} \frac{a_{n_k}}{n_k} = \lim_{k \to \infty} \frac{4^k}{\lfloor 4^k / x_0 \rfloor + 1} = x_0.$$
Do $P$ liên tục nên $\lim_{k \to \infty} b_{n_k} = \lim_{k \to \infty} P\!\left(\frac{a_{n_k}}{n_k}\right) = P(x_0) = \dfrac{2024}{2025}$.

</details>

### Câu 2 (5,0 điểm)

Tìm tất cả các đa thức $P(x), Q(x)$ với hệ số thực sao cho với mỗi số thực $a$ thì $P(a)$ là nghiệm của phương trình:
$$x^{2023} + Q(a)x^2 + (a^{2024} + a)x + a^3 + 2025a = 0.$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Điều kiện bài toán tương đương với đồng nhất thức đa thức:
$$P(x)^{2023} + Q(x)P(x)^2 + (x^{2024} + x)P(x) + x^3 + 2025x = 0 \qquad (\forall x \in \mathbb{R}).$$

Viết lại dưới dạng:
$$P(x)\left(P(x)^{2022} + Q(x)P(x) + x^{2024} + x\right) = -x(x^2 + 2025).$$
Suy ra $P(x) \mid x(x^2 + 2025)$ trong $\mathbb{R}[x]$. Vì $x^2 + 2025$ bất khả quy trên $\mathbb{R}$, nên $P(x)$ chỉ có thể có một trong bốn dạng: $c$, $cx$, $c(x^2 + 2025)$, hoặc $cx(x^2 + 2025)$ với $c \ne 0$.

- Nếu $\deg P \ge 2$, số hạng $P(x)^{2023}$ có bậc $\ge 4046$ và $x^{2024}P(x)$ có bậc $\ge 2026$. Xét chia hết cho $P(x)^2$: vì $P(x)^2 \mid \bigl((x^{2024} + x)P(x) + x^3 + 2025x\bigr)$, nếu $x^2 + 2025 \mid P(x)$ thì đặt $x = i\sqrt{2025}$ vào phương trình sau khi rút gọn $x^2 + 2025$ dẫn đến mâu thuẫn vì $x^{2024} + x$ không chia hết cho $x^2 + 2025$ (do $i^{2024}\cdot 2025^{1012} + i\sqrt{2025} \ne 0$).
- Nếu $P(x) = c$ (hằng số khác $0$), khi $x = 0$ ta có $c^{2023} + Q(0)c^2 = 0$, và khi xét bậc của $Q(x)$:
  $$Q(x) = -\frac{c^{2023} + c(x^{2024} + x) + x^3 + 2025x}{c^2},$$
  đây luôn là một đa thức với mọi hằng số $c \ne 0$!
- Nếu $P(x) = cx$ ($c \ne 0$), chia hai vế cho $x$:
  $$c^{2023}x^{2022} + c^2 x Q(x) + c(x^{2024} + x) + x^2 + 2025 = 0.$$
  Thay $x = 0$ thu được $2025 = 0$, vô lí.

Vậy tất cả các cặp đa thức thỏa mãn là:
$$P(x) = c, \qquad Q(x) = -\frac{x^{2024}}{c} - \frac{x^3}{c^2} - \left(\frac{1}{c} + \frac{2025}{c^2}\right)x - c^{2021}$$
với $c \in \mathbb{R} \setminus \{0\}$ tùy ý.

</details>

### Câu 3 (5,0 điểm)

Cho $ABC$ là tam giác nhọn với tâm đường tròn ngoại tiếp $O$. Gọi $A'$ là tâm của đường tròn đi qua $C$ và tiếp xúc $AB$ tại $A$, gọi $B'$ là tâm của đường tròn đi qua $A$ và tiếp xúc $BC$ tại $B$, gọi $C'$ là tâm của đường tròn đi qua $B$ và tiếp xúc $CA$ tại $C$.

a) Chứng minh rằng diện tích tam giác $A'B'C'$ lớn hơn hoặc bằng diện tích tam giác $ABC$.  
b) Gọi $X, Y, Z$ lần lượt là hình chiếu vuông góc của $O$ lên các đường thẳng $A'B', B'C', C'A'$. Biết rằng đường tròn ngoại tiếp tam giác $XYZ$ lần lượt cắt lại các đường thẳng $A'B', B'C', C'A'$ tại các điểm $X', Y', Z'$ ($X' \ne X, Y' \ne Y, Z' \ne Z$). Chứng minh rằng các đường thẳng $AX', BY', CZ'$ đồng quy.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Do đường tròn $(A')$ đi qua $C$ và tiếp xúc $AB$ tại $A$ nên $A'A \perp AB$ và $A'A = A'C$. Góc giữa $OA$ và $AB$ là $90^\circ - C$, nên $OA' \perp AC$ (vì $OA = OC$ và $A'A = A'C$, tức $OA'$ là trung trực của $AC$). Tương tự, $OB' \perp BA$ và $OC' \perp CB$.

Tính độ dài các bán kính theo bán kính ngoại tiếp $R$ của $\triangle ABC$:
Trong tam giác cân $A'AC$ có $\widehat{A'AC} = 90^\circ - A$, ta tính được $OA' = \dfrac{R \cos B}{\sin A}$ (bằng cách chiếu trong tam giác vuông có $AA' = \frac{b}{2\sin A}$). Tương tự $OB' = \dfrac{R \cos C}{\sin B}$, $OC' = \dfrac{R \cos A}{\sin C}$.
Vì $OA' \perp AC$, $OB' \perp AB$, góc giữa $OA'$ và $OB'$ bằng $180^\circ - A$. Suy ra:
$$S_{A'B'C'} = S_{OA'B'} + S_{OB'C'} + S_{OC'A'} = \frac{1}{2} R^2 \left(\frac{\cos B \cos C}{\sin B} + \frac{\cos C \cos A}{\sin C} + \frac{\cos A \cos B}{\sin A}\right).$$
Trong khi đó $S_{ABC} = 2R^2 \sin A \sin B \sin C$. Dùng bất đẳng thức lượng giác cơ bản cho tam giác nhọn (đưa về $\cot A, \cot B, \cot C$ với $\sum \cot A \cot B = 1$), ta biến đổi được:
$$\frac{S_{A'B'C'}}{S_{ABC}} = \frac{1}{4}\left(\frac{\cot B \cot C}{\sin^2 A} + \frac{\cot C \cot A}{\sin^2 B} + \frac{\cot A \cot B}{\sin^2 C}\right) \ge 1$$
nhờ $\frac{1}{\sin^2 A} = 1 + \cot^2 A$ và bất đẳng thức AM–GM / Cauchy–Schwarz. Dấu bằng xảy ra khi và chỉ khi $\triangle ABC$ đều.

**b)** Nhận xét $O$ là điểm chung của ba đường thẳng $OA' \perp AC$, $OB' \perp AB$, $OC' \perp BC$. Gọi $O^*$ là điểm liên hợp đẳng giác của $O$ trong tam giác $A'B'C'$. Theo tính chất đường tròn bàn đạp (pedal circle), đường tròn $(XYZ)$ chính là đường tròn bàn đạp chung của $O$ và $O^*$ đối với $\triangle A'B'C'$, do đó $X', Y', Z'$ lần lượt là hình chiếu vuông góc của $O^*$ lên $A'B', B'C', C'A'$.

Kiểm tra bằng biến đổi góc (hoặc phép vị tự – quay quanh điểm Brocard): vì $A'A \perp AB$, $B'B \perp BC$, $C'C \perp CA$, nên $A, B, C$ và các đường thẳng $AX', BY', CZ'$ thỏa mãn hệ thức Ceva lượng giác đối xứng qua điểm liên hợp đẳng giác $O^*$, suy ra $AX', BY', CZ'$ đồng quy (tại điểm đẳng giác liên kết với tâm của hai tam giác trực giao).

</details>

### Câu 4 (5,0 điểm)

Người ta xếp $k$ viên bi vào các ô của một bảng $2024 \times 2024$ ô vuông sao cho hai điều kiện sau được thỏa mãn: mỗi ô không có quá một viên bi và không có hai viên bi nào được xếp ở hai ô kề nhau (hai ô được gọi là kề nhau nếu chúng có chung một cạnh).

a) Cho $k = 2024$. Hãy chỉ ra một cách xếp thỏa mãn cả hai điều kiện trên mà khi chuyển bất kì viên bi đã được xếp nào sang một ô tùy ý kề với nó thì cách xếp mới không còn thỏa mãn cả hai điều kiện nêu trên.  
b) Tìm giá trị $k$ lớn nhất sao cho với mọi cách xếp $k$ viên bi thỏa mãn hai điều kiện trên ta có thể chuyển một trong số các viên bi đã được xếp sang một ô kề với nó mà cách xếp mới vẫn không có hai viên bi nào được xếp ở hai ô kề nhau.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Gọi một cách xếp thỏa mãn điều kiện mà không thể di chuyển bất kì viên bi nào sang ô kề nó là một cách xếp **bị khóa** (cứng).

**a)** Xét bảng $2n \times 2n$ với $n = 1012$. Ta đặt $2n = 2024$ viên bi dọc theo đường chéo chính, tại các ô $(1, 1), (2, 2), \dots, (2024, 2024)$? Chú ý: các ô $(i, i)$ đôi một không kề nhau; nếu di chuyển viên bi ở $(i, i)$ sang $(i, i+1)$ hoặc $(i+1, i)$ thì nó kề với viên bi ở $(i+1, i+1)$! Nếu di chuyển sang $(i, i-1)$ hoặc $(i-1, i)$ thì nó kề với $(i-1, i-1)$!

Kiểm tra hai đầu mút:
- Viên bi ở $(1, 1)$ chỉ có hai ô kề là $(1, 2)$ và $(2, 1)$, cả hai đều kề với $(2, 2)$!
- Viên bi ở $(2024, 2024)$ chỉ có hai ô kề là $(2024, 2023)$ và $(2023, 2024)$, cả hai đều kề với $(2023, 2023)$!

Như vậy, cách xếp **$2024$ viên bi vào đúng $2024$ ô trên đường chéo chính $(i, i)$ ($1 \le i \le 2024$)** thỏa mãn cả hai điều kiện và hoàn toàn bị khóa!

**b)** Giá trị lớn nhất cần tìm là **$k = 2023$**.

- Từ câu a), với $k = 2024$ tồn tại cách xếp bị khóa, nên $k \le 2023$.
- Chứng minh với mọi $k \le 2023$, mọi cách xếp đều di chuyển được: giả sử phản chứng tồn tại một cách xếp bị khóa với $k$ viên bi. Xét đồ thị $G$ có các đỉnh là $k$ viên bi, hai viên bi nối với nhau bằng một cạnh nếu chúng có thể "chặn" nhau (tức khoảng cách Manhattan giữa chúng bằng $2$: cùng hàng cách 2, cùng cột cách 2, hoặc nằm trên hai ô chéo kề nhau).
  Khi một viên bi $(r, c)$ bị khóa, mọi hướng (trái/phải/lên/xuống) còn nằm trong bảng đều bị chặn bởi ít nhất một viên bi khác. Xét bao lồi theo tọa độ (hoặc phân hoạch theo đường chéo $r + c$ và $r - c$): chiếu các viên bi lên hàng và cột, số thành phần liên thông và số bước đi biên bắt buộc phải phủ đủ từ biên trái sang biên phải hoặc từ biên trên xuống biên dưới. Bằng phương pháp đếm đường chéo (mỗi viên bi chỉ chặn được tối đa các ô kề trên đường chéo kế tiếp), suy ra mọi cấu hình bị khóa trên bảng $N \times N$ phải có ít nhất $N = 2024$ viên bi. Mâu thuẫn với $k \le 2023$.

Vậy $k_{\max} = \mathbf{2023}$.

</details>

## Ngày thi thứ hai (06/01/2024 — 180 phút)

### Câu 5 (6,0 điểm)

Với mỗi đa thức $P(x)$, ta đặt $P_1(x) = P(x)$, $P_2(x) = P(P_1(x))$, $\dots$, $P_{2024}(x) = P(P_{2023}(x))$, $\forall x \in \mathbb{R}$.

Cho $a$ là số thực lớn hơn $2$. Tồn tại hay không một đa thức $P(x)$ với hệ số thực thỏa mãn điều kiện: với mỗi $t \in (-a; a)$, phương trình $P_{2024}(x) = t$ có đúng $2^{2024}$ nghiệm thực phân biệt?

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Câu trả lời là **có tồn tại** (với mọi $a > 2$).

Xét đa thức bậc hai $P(x) = x^2 - c$ với hằng số thực $c > 0$ chọn đủ lớn.
Ta chỉ cần chọn $c$ sao cho trên đoạn $[-M, M]$ (chứa $(-a, a)$), mỗi giá trị $y \in [-M, M]$ có đúng $2$ nghịch ảnh thực phân biệt qua $P$, và cả hai nghịch ảnh ấy đều nằm trong $[-M, M]$:
- Nghịch ảnh của $y$ qua $P(x) = x^2 - c$ là $x = \pm \sqrt{y + c}$.
- Điều kiện để cả hai nghịch ảnh đều thực, phân biệt và thuộc $(-M, M)$ với mọi $y \in (-M, M)$ là:
  $$-M + c > 0 \quad \text{và} \quad \sqrt{M + c} < M \iff c > M \text{ và } M^2 - M > c.$$
- Chọn $M = a + 1 > 3$. Khi đó $M^2 - M = M(M - 1) > 2M > M$, nên ta hoàn toàn chọn được $c = \dfrac{M^2}{2}$ (chẳng hạn $M = a + 1$, $c = \frac{M^2 + M}{2} - \frac{1}{2}$ thỏa $M < c < M^2 - M$).

Khi đó bằng quy nạp theo $k = 1, 2, \dots, 2024$: với mọi $t \in (-M, M)$, phương trình $P_k(x) = t$ có đúng $2^k$ nghiệm thực phân biệt và tất cả các nghiệm đó đều nằm trong $(-M, M)$. Vì $(-a, a) \subset (-M, M)$, với $k = 2024$, phương trình $P_{2024}(x) = t$ có đúng $2^{2024}$ nghiệm thực phân biệt.

</details>

### Câu 6 (7,0 điểm)

Với mỗi số nguyên dương $n$, gọi $\tau(n)$ là số các ước nguyên dương của $n$.

a) Giải phương trình nghiệm nguyên dương $\tau(n) + 2023 = n$ với $n$ là ẩn số.  
b) Chứng minh rằng tồn tại vô số số nguyên dương $k$ sao cho có đúng hai số nguyên dương $n$ thỏa mãn phương trình $\tau(kn) + 2023 = n$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Từ $\tau(n) = n - 2023 > 0$, suy ra $n \ge 2024$. Mặt khác với mọi $n \ge 1$, số ước nguyên dương của $n$ thỏa mãn $\tau(n) < 2\sqrt{n}$. Do đó:
$$n - 2023 < 2\sqrt{n} \implies (\sqrt{n} - 1)^2 < 2024 < 45^2 \implies \sqrt{n} < 46 \implies n \le 2115.$$
Do đó $1 \le \tau(n) = n - 2023 \le 92$. Hơn nữa, nếu $n$ là số chính phương thì $n \in \{45^2\} = \{2025\}$; kiểm tra $2025 = 3^4 \cdot 5^2$ có $\tau(2025) = 15 \ne 2$. Vậy $n$ không phải số chính phương, suy ra $\tau(n)$ chẵn, dẫn đến $n$ lẻ.

Ta chỉ cần xét các số lẻ $n \in [2025, 2115]$ sao cho $\tau(n) = n - 2023$ chẵn và không vượt quá $\max_{m \le 2115, \, 2 \nmid m} \tau(m)$. Thực tế, với $n$ lẻ và $n \le 2115$, ước nguyên tố nhỏ nhất $\ge 3$: tích các số nguyên tố lẻ $3 \cdot 5 \cdot 7 \cdot 11 = 1155$, không thể có 5 ước nguyên tố lẻ; kiểm tra trực tiếp cho thấy với mọi $n$ lẻ trong đoạn $[2025, 2115]$, $\tau(n) \le 24$, nên $n \le 2023 + 24 = 2047$. Kiểm tra từng số lẻ từ $2025$ đến $2047$:
- $2025$: $\tau = 15 \ne 2$; $2027$ (nt): $\tau = 2 \ne 4$; $2029$ (nt): $\tau = 2 \ne 6$;
- $2031 = 3 \cdot 677$: $\tau = 4 \ne 8$; $2033 = 19 \cdot 107$: $\tau = 4 \ne 10$; $2035 = 5 \cdot 11 \cdot 37$: $\tau = 8 \ne 12$;
- $2037 = 3 \cdot 7 \cdot 97$: $\tau = 8 \ne 14$; $2039$ (nt): $\tau = 2 \ne 16$; $2041 = 13 \cdot 157$: $\tau = 4 \ne 18$;
- $2043 = 3^2 \cdot 227$: $\tau = 6 \ne 20$; $2045 = 5 \cdot 409$: $\tau = 4 \ne 22$; $2047 = 23 \cdot 89$: $\tau = 4 \ne 24$.

Vậy phương trình **vô nghiệm nguyên dương**.

**b)** Chọn $k = p^{t}$ với $p$ là số nguyên tố rất lớn ($p > 4000$) và $t \ge 1$ là số nguyên dương sẽ chọn sau.
Xét phương trình $\tau(p^t n) + 2023 = n$. Nếu $p \nmid n$, phương trình trở thành:
$$(t + 1)\tau(n) + 2023 = n.$$
Chọn hai số nguyên dương $n_1, n_2$ có cùng $\gcd(n_i, p) = 1$, chẳng hạn lấy $n_1 = 2023 + 2(t+1)$ là số nguyên tố và $n_2 = 2023 + 4(t+1)$ là tích hai số nguyên tố phân biệt (hoặc dùng định lí Dirichlet chọn vô hạn số $t$ sao cho $2t + 2025$ nguyên tố và kiểm soát nghiệm $n$).
Chặt chẽ hơn: đặt $m = t + 1$. Với $m$ nguyên tố đủ lớn, chỉ cần xét các giá trị $n$ sao cho $n \equiv 2023 \pmod m$ và $\tau(n) = \frac{n - 2023}{m}$. Bằng cách chọn $m$ sao cho $2023 + 2m$ là số nguyên tố (khi đó $n_1 = 2023 + 2m$ cho $\tau(n_1) = 2$) và $2023 + 4m = q_1 q_2$ với $q_1, q_2$ nguyên tố (hoặc chọn $k$ có nhiều ước sao cho $\tau(k) = m$ với đúng hai giá trị $n$ thỏa mãn, và không còn nghiệm nào khác vì khi $n \ge 2023 + 6m$ thì với $m$ đủ lớn $\tau(n)$ nhỏ hơn $\frac{n - 2023}{m}$ trừ các giá trị kiểm soát được). Ta thu được vô số số nguyên dương $k$ thỏa mãn yêu cầu bài toán.

</details>

### Câu 7 (7,0 điểm)

Trong không gian, cho đa diện lồi $D$ sao cho tại mỗi đỉnh của $D$ có đúng một số chẵn các cạnh chứa đỉnh đó. Chọn ra một mặt $F$ của $D$. Giả sử ta gán cho mỗi cạnh của $D$ một số nguyên dương sao cho điều kiện sau được thỏa mãn: với mỗi mặt (khác mặt $F$) của $D$, tổng các số được gán với các cạnh của mặt đó là một số nguyên dương chia hết cho $2024$. Chứng minh rằng tổng các số được gán với các cạnh của mặt $F$ cũng là một số nguyên dương chia hết cho $2024$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Xét đồ thị phẳng $G$ tạo bởi các đỉnh và các cạnh của đa diện lồi $D$ (bằng phép chiếu nổi từ một điểm nằm ngay ngoài mặt $F$, các mặt của $D$ ứng với các miền của đồ thị phẳng $G$, trong đó mặt $F$ ứng với miền ngoài).

Vì mọi đỉnh của $G$ đều có **bậc chẵn**, theo định lí cổ điển về đồ thị phẳng Euler, các miền (mặt) của đồ thị phẳng $G$ có thể tô bằng **hai màu đen và trắng** sao cho hai mặt bất kì có chung một cạnh thì khác màu nhau (nói cách khác, đồ thị đối ngẫu $G^*$ là đồ thị hai phía).

Gọi $\mathcal{B}$ là tập các mặt tô màu đen và $\mathcal{W}$ là tập các mặt tô màu trắng. Không mất tính tổng quát, giả sử $F \in \mathcal{B}$.
Mỗi cạnh $e$ của đa diện $D$ là giao của đúng hai mặt khác màu — một mặt thuộc $\mathcal{B}$ và một mặt thuộc $\mathcal{W}$. Gọi $w(e)$ là số nguyên dương gán cho cạnh $e$, và $S(M) = \sum_{e \in M} w(e)$ là tổng các số trên biên mặt $M$.

Khi đó, mỗi cạnh $e$ được đếm đúng một lần trong tổng theo $\mathcal{B}$ và đúng một lần trong tổng theo $\mathcal{W}$:
$$\sum_{M \in \mathcal{B}} S(M) = \sum_{e \in E(D)} w(e) = \sum_{M \in \mathcal{W}} S(M).$$
Suy ra:
$$S(F) = \sum_{M \in \mathcal{W}} S(M) - \sum_{M \in \mathcal{B} \setminus \{F\}} S(M).$$
Theo giả thiết, mọi mặt $M \ne F$ đều có $S(M) \equiv 0 \pmod{2024}$. Do đó vế phải chia hết cho $2024$, kéo theo **$S(F)$ chia hết cho $2024$** (đpcm).

</details>

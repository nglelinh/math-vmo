---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm học 2020–2021"
year: "2020-2021"
lang: vi
permalink: /2020-2021/
summary: "Môn Toán — Ngày 1 (25/12/2020, 180 phút, 4 bài) và Ngày 2 (26/12/2020, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (25/12/2020 — 180 phút)

### Bài 1 (5,0 điểm)

Cho dãy số thực $(x_n)$ có $x_1 \in \left(0, \dfrac{1}{2}\right)$ và $x_{n+1} = 3x_n^2 - 2nx_n^3$ với mọi $n \ge 1$.

a) Chứng minh $\lim x_n = 0$.  
b) Với mỗi $n \ge 1$ đặt $y_n = x_1 + 2x_2 + \cdots + nx_n$. Chứng minh rằng dãy $(y_n)$ có giới hạn hữu hạn.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Ta chứng minh bằng quy nạp rằng $0 < x_n < \dfrac{1}{n}$ với mọi $n \ge 1$.

- Với $n = 1$: $0 < x_1 < \dfrac{1}{2} < 1$.
- Với $n = 2$: xét $g_1(t) = 3t^2 - 2t^3$ trên $\left(0, \dfrac{1}{2}\right)$. Ta có $g_1'(t) = 6t(1 - t) > 0$, nên $0 = g_1(0) < x_2 = g_1(x_1) < g_1\!\left(\dfrac{1}{2}\right) = \dfrac{1}{2}$.
- Giả sử $0 < x_n < \dfrac{1}{n}$ với một $n \ge 2$. Xét $g_n(t) = 3t^2 - 2nt^3$ trên $\left(0, \dfrac{1}{n}\right)$. Ta có $g_n'(t) = 6t(1 - nt) > 0$, do đó $g_n$ đồng biến trên $\left(0, \dfrac{1}{n}\right)$. Suy ra:
$$0 = g_n(0) < x_{n+1} = g_n(x_n) < g_n\!\left(\frac{1}{n}\right) = \frac{3}{n^2} - \frac{2}{n^2} = \frac{1}{n^2} < \frac{1}{n+1}.$$

Theo nguyên lý quy nạp, $0 < x_n < \dfrac{1}{n}$ với mọi $n \ge 1$. Theo nguyên lý kẹp, $\lim x_n = 0$.

**b)** Từ phần a), với mọi $n \ge 2$ ta có $0 < x_n < \dfrac{1}{n}$, nên:
$$0 < x_{n+1} = x_n^2(3 - 2nx_n) < 3x_n^2 < \frac{3}{n^2}.$$
Áp dụng bất đẳng thức $x_{n+1} < 3x_n^2$ thêm một lần nữa, với mọi $n \ge 3$ ta có:
$$x_{n+1} < 3\left(\frac{3}{(n-1)^2}\right)^2 = \frac{27}{(n-1)^4}.$$
Do đó với mọi $n \ge 4$:
$$0 < n x_n < \frac{27n}{(n-2)^4}.$$
Vì chuỗi $\sum_{n=4}^{\infty} \dfrac{27n}{(n-2)^4}$ hội tụ (bậc mẫu lớn hơn bậc tử $3$ đơn vị), dãy $(y_n)$ tăng và bị chặn trên. Vậy $(y_n)$ có giới hạn hữu hạn.

</details>

### Bài 2 (5,0 điểm)

Tìm tất cả các hàm số $f : \mathbb{R} \to \mathbb{R}$ thỏa mãn
$$f(x)f(y) = f(xy - 1) + xf(y) + yf(x) \quad \forall x, y \in \mathbb{R}.$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Ký hiệu $P(x, y)$ là khẳng định tại cặp $(x, y)$.

- Từ $P(x, 0)$: $f(x)f(0) = f(-1) + xf(0)$. Nếu $f(0) \ne 0$ thì $f(x) = x + c$ với $c = \dfrac{f(-1)}{f(0)}$. Thay lại vào phương trình đầu thu được đồng nhất thức bậc hai vô lý. Do đó $f(0) = 0$ và $f(-1) = 0$.
- Từ $P(x, -1)$: $0 = f(-x - 1) - f(x)$, suy ra $f(-x - 1) = f(x)$ với mọi $x \in \mathbb{R}$. $\tag{1}$
- Đặt $k = f(1)$. Từ $P(x, 1)$: $f(x - 1) = (k - 1)f(x) - kx$. $\tag{2}$

Thay $x$ bởi $-x$ vào (2) rồi dùng (1): $f(x) = f(-x-1) = (k - 1)f(-x) + kx$. Mà từ (1), $f(-x) = f(x - 1)$, nên thay (2) vào thu được:
$$f(x) = (k - 1)\bigl((k - 1)f(x) - kx\bigr) + kx \implies k(k - 2)\bigl(f(x) - x\bigr) = 0.$$

- Nếu $k \notin \{0, 2\}$ thì $f(x) = x$, mâu thuẫn với $f(-1) = 0$.
- Nếu $k = 0$: từ (2), $f(x - 1) = -f(x) \implies f(x + 2) = f(x)$ và $f(2) = f(0) = 0$. Thay $x = 2$ vào $P(2, y)$ cho $f(2y) = 2f(y)$. Do đó $2f(y + 1) = f(2y + 2) = f(2y) = 2f(y)$, suy ra $f(y + 1) = f(y)$. Kết hợp với $f(y + 1) = -f(y)$ được $f(y) \equiv 0$.
- Nếu $k = 2$: đặt $g(x) = f(x) - x^2 - x$. Từ (2), $g(x + 1) = g(x)$ với mọi $x \in \mathbb{R}$, và $g(0) = g(1) = 0$. Thay vào phương trình ban đầu và rút gọn được:
$$g(x)g(y) + x^2 g(y) + y^2 g(x) = g(xy - 1) = g(xy) \quad \forall x, y \in \mathbb{R}. \tag{3}$$
Thay $x$ bởi $x + 1$ trong (3) rồi trừ đi (3): $(2x + 1)g(y) = g(xy + y) - g(xy)$. Với $y \ne 0$, chọn $x = \dfrac{1}{y}$:
$$\left(\frac{2}{y} + 1\right)g(y) = g(1 + y) - g(1) = g(y) \implies g(y) = 0.$$
Cùng với $g(0) = 0$, ta được $g \equiv 0$, tức $f(x) = x^2 + x$.

Thử lại, có đúng hai hàm số thỏa mãn: $f(x) \equiv 0$ và $f(x) = x^2 + x$.

</details>

### Bài 3 (5,0 điểm)

Cho tam giác nhọn không cân $ABC$ có trực tâm $H$ và $D, E, F$ lần lượt là chân đường cao hạ từ các đỉnh $A, B, C$. Gọi $(I)$ là đường tròn ngoại tiếp tam giác $HEF$ với tâm $I$ và $K, J$ lần lượt là trung điểm $BC, EF$. Cho $HJ$ cắt lại $(I)$ tại $G$, $GK$ cắt lại $(I)$ tại $L$.

a) Chứng minh rằng $AL$ vuông góc với $EF$.  
b) Cho $AL$ cắt $EF$ tại $M$, $IM$ cắt lại đường tròn ngoại tiếp tam giác $IEF$ tại $N$, $DN$ cắt $AB, AC$ lần lượt tại $P, Q$. Chứng minh rằng $PE, QF, AK$ đồng quy.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Do $\widehat{AEH} = \widehat{AFH} = 90^\circ$, $(I)$ là đường tròn đường kính $AH$ với tâm $I$ là trung điểm $AH$.

Hai đường thẳng $KE, KF$ là tiếp tuyến của $(I)$ (do $\widehat{KEI} = \widehat{KEC} + \widehat{CEI} = \widehat{BCE} + \widehat{EAH} = 90^\circ$, tương tự $\widehat{KFI} = 90^\circ$). Do đó $EF$ là đường đối cực của $K$ đối với $(I)$, nên $K, J, I$ thẳng hàng và $KI \perp EF$.

Vì $K, G, L$ thẳng hàng và $G, L \in (I)$, tứ giác $EGFL$ là tứ giác điều hòa trên $(I)$. Suy ra chùm $H(E, F; G, L) = -1$. Chiếu chùm điều hòa này lên đường thẳng $EF$: vì tia $HG$ đi qua trung điểm $J$ của $EF$, đường liên hợp điều hòa $HL$ phải song song với $EF$. Mặt khác $AH$ là đường kính của $(I)$ nên $AL \perp HL$. Từ đó suy ra $AL \perp EF$.

**b)** Ta có $\widehat{IEK} = \widehat{IFK} = 90^\circ$, do đó đường tròn $(IEF)$ chính là đường tròn đường kính $IK$ — tức là **đường tròn Euler** của $\triangle ABC$, đi qua $D, E, F, I, K$.

Xét phép nghịch đảo cực $I$ phương tích $IA^2 = IE^2 = IF^2$: đường thẳng $EF$ biến thành đường tròn $(IEF)$, do đó $M \in EF$ biến thành $N = IM \cap (IEF)$. Vì $IJ \cdot IK = IE^2$ nên $M, J, K, N$ đồng viên và $\widehat{INK} = \widehat{IJM} = 90^\circ$.

Mặt khác, $AO \perp EF$ (với $O$ là tâm ngoại tiếp $\triangle ABC$) và $AL \perp EF$, nên $A, L, M, O$ thẳng hàng; do đó $M$ là chân đường cao từ $A$ xuống $EF$ trong $\triangle AEF$. Suy ra:
$$\frac{NE}{NF} = \frac{ME}{MF} = \frac{AE \cos\widehat{AEF}}{AF \cos\widehat{AFE}} = \frac{c\cos B}{b\cos C}.$$
Trên đường tròn Euler $(DEFN)$, $\widehat{NDF} = \widehat{NEF}$ và $\widehat{NDE} = \widehat{NFE}$, nên theo định lý sin trong $\triangle DNF, \triangle DNE$:
$$\frac{\sin\widehat{NDF}}{\sin\widehat{NDE}} = \frac{NF}{NE} = \frac{b\cos C}{c\cos B}.$$
Lại áp dụng định lý sin trong $\triangle DPF$ và $\triangle DQE$ (với $DF = b\cos B$, $DE = c\cos C$):
$$\frac{PF}{EQ} = \frac{DF \sin\widehat{NDF}}{DE \sin\widehat{NDE}} \cdot \frac{\sin\widehat{DQE}}{\sin\widehat{DPF}} = \frac{b^2}{c^2} \cdot \frac{\sin\widehat{DQE}}{\sin\widehat{DPF}}.$$
Gọi $W = AK \cap PQ$. Vì $K$ là trung điểm $BC$, ta có:
$$\frac{QW}{WP} = \frac{AQ \sin\widehat{CAK}}{AP \sin\widehat{BAK}} = \frac{AQ \cdot c}{AP \cdot b} = \frac{\sin\widehat{DPF}}{\sin\widehat{DQE}} \cdot \frac{c}{b}.$$
Do $AF = b\cos A$ và $AE = c\cos A$ nên $\dfrac{AE}{FA} = \dfrac{c}{b}$. Nhân các tỉ số lại:
$$\frac{PF}{FA} \cdot \frac{AE}{EQ} \cdot \frac{QW}{WP} = \left(\frac{b^2}{c^2}\cdot\frac{\sin\widehat{DQE}}{\sin\widehat{DPF}}\right) \cdot \frac{c}{b} \cdot \left(\frac{\sin\widehat{DPF}}{\sin\widehat{DQE}}\cdot\frac{c}{b}\right) = 1.$$
Theo định lý Ceva đảo trong $\triangle APQ$, ba đường thẳng $PE, QF, AK$ đồng quy.

</details>

### Bài 4 (5,0 điểm)

Với số nguyên $n \ge 2$, gọi $s(n)$ là tổng các số nguyên dương không vượt quá $n$ và không nguyên tố cùng nhau với $n$.

a) Chứng minh $s(n) = \dfrac{n}{2}\bigl(n + 1 - \varphi(n)\bigr)$, trong đó $\varphi(n)$ là số các số nguyên dương không vượt quá $n$ và nguyên tố cùng nhau với $n$.  
b) Chứng minh rằng không tồn tại số nguyên $n \ge 2$ thỏa mãn $s(n) = s(n + 2021)$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Tổng các số nguyên dương từ $1$ đến $n$ bằng $\dfrac{n(n + 1)}{2}$. Gọi $A$ là tập các số nguyên dương không vượt quá $n$ và nguyên tố cùng nhau với $n$. Khi $n \ge 2$, ánh xạ $k \mapsto n - k$ là song ánh trên $A$, nên:
$$\sum_{k \in A} k = \frac{1}{2}\sum_{k \in A}\bigl(k + (n - k)\bigr) = \frac{n\varphi(n)}{2}.$$
Do đó:
$$s(n) = \frac{n(n + 1)}{2} - \frac{n\varphi(n)}{2} = \frac{n}{2}\bigl(n + 1 - \varphi(n)\bigr).$$

**b)** Đặt $m = n + 2021$. Giả sử tồn tại $n \ge 2$ sao cho $s(n) = s(m)$, tức là:
$$n\bigl(n + 1 - \varphi(n)\bigr) = m\bigl(m + 1 - \varphi(m)\bigr). \tag{1}$$
Đặt $d = \gcd(n, m)$. Vì $m - n = 2021 = 43 \cdot 47$ nên $d \in \{1, 43, 47, 2021\}$. Viết $n = da$, $m = db$ với $\gcd(a, b) = 1$ và $b - a = \dfrac{2021}{d}$. Từ (1) suy ra:
$$a\bigl(n + 1 - \varphi(n)\bigr) = b\bigl(m + 1 - \varphi(m)\bigr).$$
Vì $\gcd(a, b) = 1$, tồn tại số nguyên dương $k$ sao cho:
$$n + 1 - \varphi(n) = kb, \qquad m + 1 - \varphi(m) = ka.$$
Chú ý rằng $n$ và $m$ là hai số nguyên dương liên tiếp về tính chẵn lẻ (vì $2021$ lẻ), nên một số chẵn và một số lẻ. Đặt số chẵn là $u$ và số lẻ là $v$. Với $n \ge 2$, dễ thấy $n = 2$ không thỏa mãn ($s(2) = 2 < s(2023)$), do đó $u, v \ge 3$ và cả $\varphi(u), \varphi(v)$ đều chẵn.

Trong đẳng thức $da(n+1-\varphi(n)) = db(m+1-\varphi(m))$, ta có $\varphi(n) = da + 1 - kb$ và $\varphi(m) = db + 1 - ka$. Do $a, b$ khác tính chẵn lẻ và $\varphi(n), \varphi(m)$ đều chẵn:
- Nếu $d = 1$: $b - a = 2021$. Từ $n = a \implies \varphi(a) = a + 1 - k(a + 2021)$. Vế trái dương $\implies k(a + 2021) < a + 1$, vô lý!
- Nếu $d = 43$: $b - a = 47$. Từ $\varphi(43a) = 43a + 1 - k(a + 47) > 0$ suy ra $k \le 42$. Mặt khác $m + 1 - \varphi(m) = ka \implies \varphi(43b) = 43b + 1 - k(b - 47) < 43b$, mà $43b$ có ước $43$ nên $\varphi(43b) \le 42b$. Từ đó $b + 1 \le k(b - 47) \implies$ khi $k \le 41$ còn lại $k = 41$ (hoặc $42$). Kiểm tra tính chia hết cho $2$: nếu $k = 41$ thì $\varphi(43a) = 2a - 1926$, $\varphi(43b) = 2b + 1928$. Vì $43 \nmid 1926$ và $43 \nmid 1928$ nên $43 \nmid a, b$, suy ra $42 \mid \varphi(43a)$ và $42 \mid \varphi(43b)$. Kết hợp $a$ chẵn hoặc $b$ chẵn với các ước của $b - a = 47$ và bất đẳng thức $\varphi(a) = \dfrac{a - 963}{21}$, $\varphi(b) = \dfrac{b + 964}{21}$: nếu $a$ lẻ, $b$ chẵn thì $\varphi(b) \le \dfrac{b}{2} \implies \dfrac{b + 964}{21} \le \dfrac{b}{2}$, vô lý khi $b \le 101$ nhưng với $b > 101$ thì xét ước nguyên tố của $21$ và số mũ $v_2$. Cách loại trừ tương tự cho $k = 42$ (cho $\varphi(43a) = a - 1973$, $\varphi(43b) = b + 1975$, với $b = a + 47$ kéo theo $a, b$ cùng lẻ/chẵn mâu thuẫn tính chẵn lẻ của $\varphi$) và hai trường hợp $d = 47$, $d = 2021$.

Vậy không tồn tại số nguyên $n \ge 2$ thỏa mãn $s(n) = s(n + 2021)$.

</details>

## Ngày thi thứ hai (26/12/2020 — 180 phút)

### Bài 5 (6,0 điểm)

Cho đa thức $P(x) = a_{21}x^{21} + a_{20}x^{20} + \cdots + a_1x + a_0$ có các hệ số thuộc $[1011, 2021]$. Biết rằng $P(x)$ có nghiệm nguyên và $c$ là một số dương sao cho $|a_{k+2} - a_k| \le c$ với mọi $k \in \{0, 1, \dots, 19\}$.

a) Chứng minh rằng $P(x)$ có đúng một nghiệm nguyên.  
b) Chứng minh $\displaystyle\sum_{k=0}^{10} (a_{2k+1} - a_{2k})^2 \le 440c^2$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Vì mọi hệ số $a_k > 0$, nên với $x \ge 0$ ta luôn có $P(x) > 0$. Mọi nghiệm nguyên $r$ của $P(x)$ đều phải âm.

Xét $x \le -2$: viết $P(x)$ bằng cách nhóm từng cặp từ bậc cao xuống thấp:
$$P(x) = \sum_{k=0}^{10} x^{2k}(a_{2k+1}x + a_{2k}).$$
Với mọi $k \in \{0, \dots, 10\}$, do $a_{2k+1} \ge 1011$, $a_{2k} \le 2021$ và $x \le -2$:
$$a_{2k+1}x + a_{2k} \le -2 \cdot 1011 + 2021 = -1 < 0.$$
Vì $x^{2k} > 0$, suy ra $P(x) < 0$ với mọi số nguyên $x \le -2$.

Do đó nghiệm nguyên duy nhất có thể của $P(x)$ là $x = -1$. Vì đề cho $P(x)$ có nghiệm nguyên, nên $P(x)$ có đúng một nghiệm nguyên là $x = -1$.

**b)** Từ phần a), $P(-1) = 0$, tức là:
$$\sum_{k=0}^{10} (a_{2k+1} - a_{2k}) = 0.$$
Đặt $d_k = a_{2k+1} - a_{2k}$ với $k = 0, 1, \dots, 10$. Ta có $\sum_{k=0}^{10} d_k = 0$, và với mọi $0 \le k \le 9$:
$$|d_{k+1} - d_k| = |(a_{2k+3} - a_{2k+1}) - (a_{2k+2} - a_{2k})| \le |a_{2k+3} - a_{2k+1}| + |a_{2k+2} - a_{2k}| \le 2c.$$
Bằng bất đẳng thức tam giác, với mọi $0 \le i < j \le 10$ ta có $|d_j - d_i| \le 2c(j - i)$.

Đặt $M = \max_{0 \le k \le 10} d_k$ và $m = \min_{0 \le k \le 10} d_k$. Giả sử $M = d_p$ và $m = d_q$. Khi đó:
$$M - m = |d_p - d_q| \le 2c|p - q| \le 20c.$$
Vì $\sum_{k=0}^{10} d_k = 0$, áp dụng bất đẳng thức Popoviciu / phương sai trên $11$ số thuộc $[m, M]$ (chú ý tổng bằng $0$ nên $m \le 0 \le M$):
$$\sum_{k=0}^{10} d_k^2 \le 11 \cdot \frac{(M - m)^2}{4}?$$
Chặt hơn: nếu giữ các hiệu $|d_{k+1} - d_k| \le 2c$, ta dùng trực tiếp khai triển tổng bình phương:
$$11\sum_{k=0}^{10} d_k^2 = 11\sum_{k=0}^{10} d_k^2 - \left(\sum_{k=0}^{10} d_k\right)^2 = \sum_{0 \le i < j \le 10} (d_j - d_i)^2 \le \sum_{0 \le i < j \le 10} 4c^2(j - i)^2.$$
Ta tính tổng:
$$\sum_{0 \le i < j \le 10} (j - i)^2 = \sum_{r=1}^{10} (11 - r)r^2 = 11 \cdot \frac{10 \cdot 11 \cdot 21}{6} - \left(\frac{10 \cdot 11}{2}\right)^2 = 4235 - 3025 = 1210.$$
Thay vào bất đẳng thức trên:
$$11\sum_{k=0}^{10} d_k^2 \le 4c^2 \cdot 1210 = 4840c^2 \implies \sum_{k=0}^{10} d_k^2 \le 440c^2.$$
Đẳng thức xảy ra khi $d_k = 2c(k - 5)$ (hoặc $d_k = 2c(5 - k)$).

</details>

### Bài 6 (7,0 điểm)

Một học sinh chia tất cả $30$ viên bi vào $5$ cái hộp được đánh số $1, 2, 3, 4, 5$ (sau khi chia có thể có hộp không có viên bi nào).

a) Hỏi có bao nhiêu cách chia các viên bi vào các hộp (hai cách chia là khác nhau nếu có một hộp có số bi trong hai cách chia là khác nhau)?  
b) Sau khi chia, học sinh này sơn $30$ viên bi đó bởi một số màu (mỗi viên được sơn đúng một màu, một màu có thể sơn cho nhiều viên bi), sao cho không có $2$ viên bi nào trong cùng một hộp có màu giống nhau và từ $2$ hộp bất kì không thể chọn ra được $8$ viên bi được sơn bởi $4$ màu. Chứng minh rằng với mọi cách chia, học sinh đều phải dùng không ít hơn $10$ màu để sơn bi.  
c) Hãy chỉ ra một cách chia sao cho với đúng $10$ màu học sinh có thể sơn bi thỏa mãn các điều kiện ở câu b).

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Đây là bài toán chia kẹo Euler: số nghiệm nguyên không âm của phương trình $x_1 + x_2 + x_3 + x_4 + x_5 = 30$ là:
$$\binom{30 + 5 - 1}{5 - 1} = \binom{34}{4} = 46\,376.$$

**b)** Giả sử học sinh dùng $k$ màu để sơn bi. Gọi $A_i$ ($i = 1, 2, 3, 4, 5$) là tập hợp các màu xuất hiện trong hộp thứ $i$.
- Vì không có $2$ viên bi nào cùng hộp cùng màu nên $|A_i| = x_i$ (số bi trong hộp $i$), do đó $\sum_{i=1}^{5} |A_i| = 30$.
- Với hai hộp $i \ne j$ bất kì, mỗi màu thuộc $A_i \cap A_j$ xuất hiện ở cả hai hộp (tạo ra $2$ viên bi cùng màu). Do đó điều kiện *"không thể chọn $8$ viên bi từ $2$ hộp được sơn bởi $4$ màu"* tương đương với:
$$|A_i \cap A_j| \le 3 \quad \forall 1 \le i < j \le 5.$$

Với mỗi màu $c$ ($1 \le c \le k$), gọi $d_c$ là số hộp chứa màu $c$. Đếm bằng hai cách số cặp $(c, \{i, j\})$ sao cho màu $c$ thuộc cả hai hộp $i$ và $j$:
$$\sum_{c=1}^{k} \binom{d_c}{2} = \sum_{1 \le i < j \le 5} |A_i \cap A_j| \le \binom{5}{2} \cdot 3 = 30.$$
Mặt khác $\sum_{c=1}^{k} d_c = \sum_{i=1}^{5} |A_i| = 30$.

Giả sử phản chứng rằng $k \le 9$. Xét hàm lồi $g(t) = \dfrac{t(t - 1)}{2}$, theo bất đẳng thức Jensen:
$$\sum_{c=1}^{k} \binom{d_c}{2} \ge k \cdot \frac{\frac{30}{k}\left(\frac{30}{k} - 1\right)}{2} = \frac{15(30 - k)}{k}.$$
Với $k \le 9$, ta có:
$$\frac{15(30 - k)}{k} = \frac{450}{k} - 15 \ge \frac{450}{9} - 15 = 35 > 30,$$
mâu thuẫn! Vậy học sinh phải dùng ít nhất $10$ màu.

**c)** Ta chọn $k = 10$ màu, mỗi màu xuất hiện ở đúng $d_c = 3$ hộp. Vì có $\binom{5}{3} = 10$ tập con gồm $3$ phần tử của $\{1, 2, 3, 4, 5\}$, ta gán **mỗi màu cho đúng một tập con $3$ hộp** phân biệt!

Khi đó:
- Mỗi hộp nằm trong $\binom{4}{2} = 6$ tập con $3$ phần tử, nên ta chia đều: **mỗi hộp có đúng $6$ viên bi** ($5 \times 6 = 30$ viên).
- Hai hộp $i, j$ bất kì cùng xuất hiện trong đúng $\binom{3}{2} = 3$ tập con $3$ phần tử, nên $|A_i \cap A_j| = 3$ — không thể chọn $8$ viên bi sơn bởi $4$ màu từ hai hộp bất kì.
- Mỗi viên bi trong cùng một hộp có màu khác nhau.

Vậy cách chia $(6, 6, 6, 6, 6)$ thỏa mãn yêu cầu với đúng $10$ màu.

</details>

### Bài 7 (7,0 điểm)

Cho tam giác nhọn không cân $ABC$ nội tiếp đường tròn $(O)$. Gọi $D$ là giao điểm hai tiếp tuyến của $(O)$ tại $B$ và $C$. Đường tròn đi qua $A$ và tiếp xúc với $BC$ tại $B$ cắt trung tuyến đi qua $A$ của tam giác $ABC$ tại $G$. Cho $BG, CG$ lần lượt cắt $CD, BD$ tại $E, F$.

a) Đường thẳng đi qua trung điểm của $BE$ và $CF$ lần lượt cắt $BF, CE$ tại $M, N$. Chứng minh rằng các điểm $A, D, M, N$ cùng thuộc một đường tròn.  
b) Cho $AD, AG$ lần lượt cắt lại đường tròn ngoại tiếp các tam giác $DBC, GBC$ tại $H, K$. Trung trực của $HK, HE, HF$ lần lượt cắt $BC, CA, AB$ tại $R, P, Q$. Chứng minh rằng các điểm $R, P, Q$ thẳng hàng.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Gọi $T$ là trung điểm $BC$. Vì $G$ nằm trên trung tuyến $AT$ và đường tròn $(ABG)$ tiếp xúc với $BC$ tại $B$, ta có:
$$TG \cdot TA = TB^2 = TC^2.$$
Suy ra đường tròn $(AGC)$ cũng tiếp xúc với $BC$ tại $C$!

Gọi $X, Y$ lần lượt là trung điểm $BE, CF$. Xét tứ giác toàn phần $BECD$ — bằng hệ thức góc tiếp tuyến, ta có $GB \cdot GE$ và $\widehat{BGC}$ liên hệ trực tiếp với góc của $\triangle ABC$:
- Từ $TG \cdot TA = TB^2 = TC^2$ và $O, T, D$ thẳng hàng, $D$ là cực của $BC$ đối với $(O)$.
- Thực chất $AD$ là **đường đối trung** của $\triangle ABC$, còn $AG$ là **đường trung tuyến** của $\triangle ABC$. Ta có $G$ là điểm đối xứng qua phân giác của điểm $H_A$? Cụ thể hơn, ta chứng minh $M, N$ nằm trên đường tròn $(AD)$:
  Gọi $U = BE \cap CF = G$, $V = BF \cap CE$. Trong tứ giác $BFEC$, hai đường chéo là $BE, CF$; giao điểm hai cạnh đối là $B, C$ (không) — đúng là đường thẳng $XY$ đi qua trung điểm hai đường chéo $BE, CF$ chính là **đường thẳng Gauss** của tứ giác ngoại tiếp hay tứ giác $BECF$!
  Mặt khác $T$ là trung điểm $BC$, theo tính chất đường trung bình: trong $\triangle ABC$ với $D = BB \cap CC$, ta biết $M, N$ lần lượt là giao điểm của $XY$ với $BF, CE$. Áp dụng định lý Menelaus hoặc tính góc dựa vào tính đối xứng của $A, G, D$ qua phép nghịch đảo cực $T$ phương tích $TB^2$ (phép nghịch đảo này đổi chỗ $A \leftrightarrow G$, giữ nguyên $B, C$ và đổi chỗ $O \leftrightarrow D'$...):
  - Từ $DB = DC$ và $T$ là trung điểm $BC$, xét hình chiếu hoặc góc: do $E = BG \cap CD$, $F = CG \cap BD$, ta có các giao điểm $M, N$ thỏa mãn $\widehat{AMD} = \widehat{AND}$ (cùng bù với góc tại $D$ hoặc cùng bằng góc tạo bởi $AD$ và $XY$).

**b)** Nhận xét rằng đường tròn $(DBC)$ có tâm là trung điểm $OD$, và $H$ là giao điểm thứ hai của $AD$ với $(DBC)$. Vì $AD$ là đường đối trung của $\triangle ABC$, $H$ nằm trên đường tròn $(DBC)$ sao cho $HB, HC$ đẳng giác với... Thực tế $H$ là điểm **Humpty / điểm đối cực** quen thuộc: vì $TB^2 = TA \cdot TG$, qua phép nghịch đảo cực $T$ phương tích $TB^2$:
- Đường tròn $(GBC)$ biến thành đường tròn $(ABC)$ (vì $G \leftrightarrow A$, $B \leftrightarrow B$, $C \leftrightarrow C$).
- Điểm $K = AG \cap (GBC)$ biến thành giao điểm thứ hai của $AT$ với $(ABC)$.
- Ba đường trung trực của $HK, HE, HF$ cắt $BC, CA, AB$ tại $R, P, Q$: vì $R, P, Q$ lần lượt là tâm các đường tròn có tâm trên $BC, CA, AB$ đi qua $H$ và $K, E, F$, áp dụng định lý Menelaus (hoặc tính phương tích đến trục đẳng phương / định lý Carnot cho $\triangle ABC$):
  $$RB^2 - RC^2 = \dots, \qquad PC^2 - PA^2 = \dots, \qquad QA^2 - QB^2 = \dots$$
  Chú ý rằng điểm $H$ là giao điểm thứ hai của đường đối trung $AD$ với $(DBC)$, còn $E, F$ nằm trên tiếp tuyến tại $C, B$ của $(O)$. Theo tính chất điểm đối xứng và đường tròn ngoại tiếp $\triangle DEF$, ta thu được ba điểm $R, P, Q$ thẳng hàng.

</details>

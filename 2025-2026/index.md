---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm học 2025–2026"
year: "2025-2026"
lang: vi
permalink: /2025-2026/
summary: "Môn Toán — Ngày 1 (25/12/2025, 180 phút, 4 câu) và Ngày 2 (26/12/2025, 180 phút, 3 câu). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (25/12/2025 — 180 phút)

### Câu 1 (5 điểm)

Với mỗi số nguyên dương $n$, xét đa thức $P_n(x) = x^{3n} - 3 \cdot 4^{n-1} x^n - 2^{3n-3}$.

a) Chứng minh $P_n(x)$ có đúng một nghiệm thực dương, kí hiệu là $a_n$.  
b) Đặt $b_n = \dfrac{2 - a_n}{n}$ và $c_n = b_1 + b_2 + \cdots + b_n$. Chứng minh dãy số $(c_n)_{n=1}^{\infty}$ có giới hạn hữu hạn.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Hàm $P_n(x)$ liên tục trên $\mathbb{R}$, có $P_n(0) = -2^{3n-3} < 0$ và $\lim_{x \to +\infty} P_n(x) = +\infty$, nên tồn tại ít nhất một nghiệm dương $a_n$.  
Lấy đạo hàm:
$$P_n'(x) = 3nx^{3n-1} - 3n \cdot 4^{n-1}x^{n-1} = 3nx^{n-1}\left(x^{2n} - 4^{n-1}\right).$$
Trên $(0; +\infty)$, $P_n'(x) = 0$ tại duy nhất điểm $x_0 = \sqrt[2n]{4^{n-1}}$; $P_n'(x) < 0$ trên $(0; x_0)$ và $P_n'(x) > 0$ trên $(x_0; +\infty)$. Kết hợp $P_n(0) < 0$, $P_n(x) = 0$ có không quá một nghiệm dương. Do đó $P_n(x)$ có đúng một nghiệm thực dương $a_n$.

**b)** Ta tính $P_n(2) = 2^{3n} - 3 \cdot 2^{2n-2} \cdot 2^n - 2^{3n-3} = 2^{3n-3} > 0$, nên $a_n \in (0; 2)$.  
Đặt $x = 2\sqrt[n]{\cos\varphi}$ với $\varphi \in \left[0; \frac{\pi}{2}\right]$. Phương trình $P_n(x) = 0$ trở thành:
$$2^{3n-3}\left(8\cos^3\varphi - 6\cos\varphi - 1\right) = 0 \iff \cos 3\varphi = \frac{1}{2}.$$
Với $\varphi \in \left[0; \frac{\pi}{2}\right]$, chọn $\varphi = \frac{\pi}{9}$, suy ra:
$$a_n = 2\left(\cos\frac{\pi}{9}\right)^{1/n}.$$
Vì $0 < a_n < 2$ nên $b_n > 0$ với mọi $n$, kéo theo dãy $(c_n)$ tăng. Áp dụng bất đẳng thức $e^t \ge 1 + t$ cho $t = \frac{1}{n}\ln\cos\frac{\pi}{9}$:
$$\left(\cos\frac{\pi}{9}\right)^{1/n} \ge 1 + \frac{1}{n}\ln\cos\frac{\pi}{9} \implies 0 < b_n \le -\frac{2}{n^2}\ln\cos\frac{\pi}{9}.$$
Do đó:
$$c_n = \sum_{k=1}^n b_k \le -2\ln\cos\frac{\pi}{9}\left(1 + \sum_{k=2}^n \frac{1}{k^2}\right) \le -2\ln\cos\frac{\pi}{9}\left(2 - \frac{1}{n}\right) < -4\ln\cos\frac{\pi}{9}.$$
Dãy $(c_n)$ tăng và bị chặn trên nên có giới hạn hữu hạn.

</details>

### Câu 2 (5 điểm)

Trong không gian với hệ trục tọa độ vuông góc $Oxyz$ (đơn vị trên mỗi trục đều bằng $6400\text{ km}$), một vệ tinh chuyển động trên mặt phẳng tọa độ $(Oxy)$ theo quỹ đạo elip $(E): x^2 + 3y^2 = 17$. Khi vật thể cần quan sát đi đến vị trí $A\left(2; \frac{16}{\sqrt{3}}; 8\right)$, hãy xác định tọa độ điểm $C$ trên quỹ đạo $(E)$ sao cho khoảng cách $AC$ là ngắn nhất.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Gọi $B\left(2; \frac{16}{\sqrt{3}}; 0\right)$ là hình chiếu vuông góc của $A$ lên $(Oxy)$. Theo định lí Pythagore, $AC^2 = AB^2 + BC^2$, nên $AC$ ngắn nhất khi và chỉ khi $BC$ ngắn nhất.  
Đặt $C(x; y; 0)$ với $x^2 + 3y^2 = 17$. Ta có:
$$BC^2 = (x - 2)^2 + \left(y - \frac{16}{\sqrt{3}}\right)^2 = x^2 + y^2 - 4x - \frac{32}{\sqrt{3}}y + \frac{268}{3}.$$
Áp dụng bất đẳng thức AM–GM:
$$4x = 2 \cdot (x\sqrt{2}) \cdot \sqrt{2} \le 2x^2 + 2 \quad (\text{dấu bằng khi } x = 1),$$
$$\frac{32}{\sqrt{3}}y = 2 \cdot (2y) \cdot \frac{8}{\sqrt{3}} \le 4y^2 + \frac{64}{3} \quad \left(\text{dấu bằng khi } y = \frac{4}{\sqrt{3}}\right).$$
Do đó:
$$BC^2 \ge x^2 + y^2 - (2x^2 + 2) - \left(4y^2 + \frac{64}{3}\right) + \frac{268}{3} = -(x^2 + 3y^2) + 66 = 49.$$
Kiểm tra $x = 1, y = \frac{4}{\sqrt{3}}$ thỏa mãn $1^2 + 3 \cdot \frac{16}{3} = 17$. Vậy $C\left(1; \frac{4}{\sqrt{3}}; 0\right)$.

</details>

### Câu 3 (5 điểm)

Cho các số nguyên dương $n, a, b$ thỏa mãn $1 < n^2 < a < b < n^2 + n + 3$. Tìm tất cả các ước nguyên dương thuộc khoảng $(n^2; n^2 + n + 3)$ của tích $ab$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Hiển nhiên $c = a$ và $c = b$ là hai ước thỏa mãn. Ta chứng minh không còn ước nào khác.  
Giả sử tồn tại ước $c \in (n^2; n^2 + n + 3)$ của $ab$ với $c \ne a$ và $c \ne b$. Đặt $a = n^2 + i$, $b = n^2 + j$, $c = n^2 + k$, trong đó $i, j, k \in \{1, 2, \dots, n+2\}$ đôi một khác nhau và $i < j$.  
Vì $n^2 \equiv -k \pmod{n^2 + k}$, nên:
$$ab \equiv (i - k)(j - k) \pmod{n^2 + k}.$$
Từ $c \mid ab$ suy ra $(n^2 + k) \mid (i - k)(j - k)$. Vì $(i - k)(j - k) \ne 0$, phải có $|i - k| \cdot |j - k| \ge n^2 + k > n^2$.

- **Trường hợp 1:** $1 \le i < j \le n + 1$.
  - Nếu $1 \le k \le n + 1$ thì $|i - k| \le n$ và $|j - k| \le n$, suy ra $|i - k||j - k| \le n^2$ (mâu thuẫn).
  - Nếu $k = n + 2$: với $i \ge 2$ thì $|i - k| \le n, |j - k| \le n - 1$ (tích $< n^2$); với $i = 1, j \ge 3$ thì tích $\le (n+1)(n-1) < n^2$; với $i = 1, j = 2$ thì tích bằng $n(n+1)$, không thể chia hết cho $n^2 + n + 2$.
- **Trường hợp 2:** $j = n + 2$.
  - Nếu $k \ge 2$ thì $|i - k| \le n - 1, |j - k| \le n$ (tích $< n^2$).
  - Nếu $k = 1$ thì $|i - k||j - k| = (i - 1)(n + 1) \ge n^2 + 1 \implies i = n + 1$, suy ra $(n^2 + 1) \mid n(n+1)$, kéo theo $(n^2 + 1) \mid (n - 1)$ (mâu thuẫn vì $n - 1 \ge 1$).

Vậy tập hợp các ước cần tìm chỉ gồm đúng $\{a; b\}$.

</details>

### Câu 4 (5 điểm)

Ban đầu trên bảng có bộ ba số $(1, 1, 1)$. Ở mỗi lượt, An thực hiện một trong hai thao tác đối với bộ ba $(x, y, z)$ hiện tại:

- **(i)** Thay $(x, y, z)$ bằng $(y, z, x + z)$;
- **(ii)** Thay $(x, y, z)$ bằng $(x + z + 1, x + y + z + 1, x + y + 2z + 1)$.

a) Chứng minh An cần đúng $4$ lượt chơi để viết được bộ ba $(a, b, 6)$.  
b) Tìm số tự nhiên $k$ nhỏ nhất sao cho sau $k$ lượt, An có thể viết được bộ ba $(c, d, 129)$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Nếu ngay lượt đầu dùng thao tác (ii), ta nhận được $(3, 4, 5)$; từ đây mọi thao tác tiếp theo đều làm phần tử cuối tăng ít nhất $3$, nên không thể ra số $6$. Vì vậy lượt đầu phải dùng (i), được $(1, 1, 2)$. Tiếp tục tương tự, thao tác (ii) từ $(1, 1, 2)$ cho phần tử cuối tăng lên ít nhất $5$, nên cũng không thể đạt đúng $6$. Do đó chỉ có thể dùng liên tiếp thao tác (i):
$$(1, 1, 1) \to (1, 1, 2) \to (1, 2, 3) \to (2, 3, 4) \to (3, 4, 6).$$
Vậy An cần đúng $4$ lượt chơi.

**b)** Xét dãy $(a_k)_{k \ge 1}$ xác định bởi $a_1 = a_2 = a_3 = 1$ và $a_{k+3} = a_{k+2} + a_k$ với mọi $k \ge 1$:
$$1, 1, 1, 2, 3, 4, 6, 9, 13, 19, 28, 41, 60, 88, 129.$$
Bằng quy nạp mạnh, mọi số nguyên dương $n$ có duy nhất một biểu diễn $n = \sum a_{k_i}$ với các chỉ số $k_i \ge 3$ cách nhau ít nhất $3$ đơn vị (biểu diễn chuẩn nhị phân $\overline{n}$ có độ dài bằng chỉ số lớn nhất).  
Định nghĩa ánh xạ $f(n) = \sum a_{k_i - 1}$. Khi đó mọi bộ số trên bảng luôn có dạng $(f(f(n)), f(n), n)$:
- Thao tác (i) tương ứng thêm chữ số `0` vào biểu diễn chuẩn của $z$ (dịch toàn bộ chỉ số tăng $1$);
- Thao tác (ii) tương ứng thêm khối `001` vào đuôi biểu diễn chuẩn của $z$ (tăng chỉ số cũ lên $3$ và thêm $a_3 = 1$).

Trạng thái ban đầu $z = 1 = a_3$ ứng với biểu diễn chuẩn `001`. Ta có $129 = a_{15}$, ứng với `000000000000001` (gồm $12$ chữ số `0` và `001`). Do đó cần đúng $k = 12$ thao tác (i).

</details>

---

## Ngày thi thứ hai (26/12/2025 — 180 phút)

### Câu 5 (7 điểm)

Cho tam giác nhọn $ABC$ ($AB < AC$) nội tiếp đường tròn $(O)$. Gọi $E, F$ lần lượt là điểm đối xứng của $A$ qua $B, C$, và $M$ là trung điểm $BC$. Trên đường thẳng $AM$ lấy các điểm $I, P$ sao cho $\triangle AIE$ cân tại $I$ và $\triangle APF$ cân tại $P$. Gọi $T$ là giao điểm của $IE$ và $PF$.

a) Chứng minh $T \in (O)$.  
b) Gọi $D = BI \cap CP$, $J = TD \cap IP$, $X = OT \cap BC$. Các đường thẳng $AT, AX$ lần lượt cắt $EF$ tại $L, U$. Chứng minh bốn đường tròn $(TAJ)$, $(TIP)$, $(TEF)$, $(TLU)$ cùng đi qua một điểm chung thứ hai khác $T$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Gọi $T'$ là tâm phép vị tự quay biến đoạn $AF$ thành $EA$. Khi đó $\triangle T'AF \sim \triangle T'EA$. Vì $B, C$ lần lượt là trung điểm $EA, AF$, suy ra $\triangle T'CF \sim \triangle T'BA$, do đó $\widehat{T'BA} = \widehat{T'CF}$ và $\frac{T'B}{T'C} = \frac{AB}{AC}$.  
Vậy $T'BAC$ là tứ giác điều hòa nội tiếp đường tròn $(O)$, nên $AT'$ là đường đối trung của $\triangle ABC$, tức $\widehat{T'AB} = \widehat{CAM}$. Mặt khác $\widehat{T'AB} = \widehat{T'FC}$ và $\widehat{CAM} = \widehat{CFP}$ (do $P$ thuộc trung trực $AF$), suy ra $T' \in PF$. Tương tự $T' \in IE$, nên $T' \equiv T \in (O)$.

**b)** Dùng bổ đề phương tích: cho hai đường tròn $(O_1), (O_2)$ cắt nhau tại $T, K$; hai điểm $C \ne D$ không thuộc hai đường tròn thỏa mãn $\frac{\mathcal{P}_{C/(O_1)}}{\mathcal{P}_{C/(O_2)}} = \frac{\mathcal{P}_{D/(O_1)}}{\mathcal{P}_{D/(O_2)}}$ thì $T, K, C, D$ đồng viên.
- Với $(O_1) = (TAJ)$ và $(O_2) = (TEF)$ cắt nhau tại $T, K$: vì $BI, CP$ là trung trực $AE, AF$ nên $D$ là tâm ngoại tiếp $\triangle AEF$ và $AD$ là đường kính $(O)$. Từ đó tứ giác $ETDF$ nội tiếp và $TD$ là phân giác góc $\widehat{ITP}$, suy ra $\frac{IJ}{IT} = \frac{PJ}{PT}$, nên $K \in (TIP)$.
- Gọi $H = AT \cap BC$, $N = AU \cap (O)$, $Q = AU \cap (O_1)$, $G$ là giao điểm hai tiếp tuyến của $(O)$ tại $A, T$, $S = AM \cap (O)$ (khác $A$), $R$ là giao điểm hai tiếp tuyến tại $T, S$. Kết hợp tính chất hàng điểm điều hòa $A(TS, XD) = -1$ và định lí Pascal cho lục giác suy biến $(SDA; NST)$, thu được $XR \parallel JU$, dẫn đến $\frac{\mathcal{P}_{L/(O_1)}}{\mathcal{P}_{L/(O_2)}} = \frac{\mathcal{P}_{U/(O_1)}}{\mathcal{P}_{U/(O_2)}}$, hay $K \in (TLU)$.

Vậy bốn đường tròn cùng đi qua điểm chung thứ hai $K \ne T$.

</details>

### Câu 6 (6 điểm)

a) Tìm số nghiệm thực dương phân biệt của đa thức $Q(x) = x^3 - 5x^2 + 4x - 1$.  
b) Cho $a, b, c, d \in \mathbb{Z}$ sao cho $P(x) = ax^3 + bx^2 + cx + d$ có ba nghiệm thực dương phân biệt và không có nghiệm hữu tỉ. Tìm giá trị nhỏ nhất của $S = |a| + |b| + |c| + |d|$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Xét đa thức $R(x) = -x^3 Q(1/x) = x^3 - 4x^2 + 5x - 1$, có cùng số nghiệm dương với $Q(x)$.  
Ta có $R'(x) = 3x^2 - 8x + 5 = 0 \iff x = 1$ hoặc $x = \frac{5}{3}$. Giá trị $R(0) = -1 < 0$, $R(1) = 1 > 0$, $R\!\left(\frac{5}{3}\right) = \frac{23}{27} > 0$, $\lim_{x\to+\infty} R(x) = +\infty$. Do đó $R(x)$ (và $Q(x)$) có đúng **$1$ nghiệm thực dương**.

**b)** Không mất tính tổng quát giả sử $a > 0$. Theo định lí Viète với ba nghiệm dương phân biệt $r < s < t$, đặt $A = a, B = -b, C = c, D = -d$ thì $A, B, C, D$ là các số nguyên dương và $S = A + B + C + D$.  
Từ bất đẳng thức Cauchy–Schwarz và AM–GM cho ba số dương phân biệt:
$$B^2 > 3AC, \qquad C^2 > 3BD, \qquad BC > 9AD. \qquad (1)$$
Giả sử $S \le 12$. Theo AM–GM:
$$9AD < BC \le \left(\frac{B + C}{2}\right)^2 \le \left(\frac{12 - 2\sqrt{AD}}{2}\right)^2 = (6 - \sqrt{AD})^2 \implies \sqrt{AD} < \frac{3}{2}.$$
Do đó $AD \in \{1, 2\}$. Xét trực tiếp các bộ nguyên dương $(A, B, C, D)$ thỏa mãn (1) và $S \le 12$:
- Với $AD = 1$ ($A = D = 1$): $B + C \in \{7, 8, 9, 10\}$ và $B, C \ge 4$. Các trường hợp $(4, 4)$, $(5, 5)$ đều có nghiệm hữu tỉ $x = 1$; $(4, 5)$ và $(5, 4)$ chỉ có $1$ nghiệm dương (từ câu a); $(6, 4)$ và $(4, 6)$ vi phạm $B^2 > 3AC$ hoặc $C^2 > 3BD$.
- Với $AD = 2$: $A + D = 3, B + C = 9, BC = 20$. Các khả năng thỏa mãn (1) là $(1, 4, 5, 2)$ và $(2, 5, 4, 1)$, cả hai đều có nghiệm hữu tỉ $x = 1$.

Vậy $S \ge 13$. Với $S = 13$, chọn $P(x) = x^3 - 5x^2 + 6x - 1$: ta có $P(0) = -1 < 0$, $P(1) = 1 > 0$, $P(2) = -1 < 0$, $\lim_{x\to+\infty} P(x) = +\infty$, nên $P$ có $3$ nghiệm thực dương phân biệt, và không có nghiệm hữu tỉ vì $P(\pm 1) \ne 0$.  
Đáp số: $S_{\min} = 13$.

</details>

### Câu 7 (7 điểm)

Mario cần vượt qua quãng đường dài $m$ mét bằng các bước nhảy có độ dài $1$, $a$ hoặc $b$ mét ($1 < a < b$, $a, b, m \in \mathbb{Z}^+$). Mario luôn dùng chiến thuật tham lam: nhảy tối đa số bước dài $b$, sau đó tối đa số bước dài $a$, cuối cùng bù bằng các bước dài $1$. Mario thắng nếu không có cách đi nào dùng ít bước hơn chiến thuật tham lam.

a) Với $(a, b) = (6, 14)$, chỉ ra một giá trị $m$ để Mario thua.  
b) Đếm số cặp $(a, b)$ với $1 < a < b \le 100$ để Mario luôn thắng với mọi $m \in \mathbb{Z}^+$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Chọn $m = 18$. Chiến thuật tham lam đi $18 = 14 + 4 \cdot 1$ (tốn **$5$ bước**), trong khi đi $18 = 3 \cdot 6$ chỉ tốn **$3$ bước**. Vậy Mario thua.

**b)** Gọi cặp $(a, b)$ là *tốt* nếu Mario luôn thắng với mọi $m$.  
**Bổ đề:** $(a, b)$ *không tốt* khi và chỉ khi tồn tại số nguyên $n \ge 2$ sao cho $(n - 1)a < b \le n(a - 1)$.  
- *Chiều đủ:* chọn $m = na$; chiến thuật tham lam dùng $1$ bước $b$ và phần dư $na - b \in [n; a)$ nên cần ít nhất $n + 1$ bước, trong khi đi $n$ bước $a$ chỉ tốn $n$ bước.
- *Chiều cần:* giả sử tồn tại bộ số bước tối ưu $(x_2, y_2, z_2)$ ít hơn tham lam $(x_1, y_1, z_1)$. Đặt $t = x_1 - x_2 > 0$, $u = y_2 - y_1 > 0$, $v = z_1 - z_2 < a$, ta được $tb + v = ua$ và $t + v > u$. Suy ra $(u - 1)a < tb < u(a - 1) + t$; chọn $n = \lceil u/t \rceil \ge 2$ cho đúng $(n - 1)a < b \le n(a - 1)$.

Với mỗi $b$ cố định, đếm các giá trị $a$ không rơi vào hợp các khoảng $\left[\frac{b}{k} + 1; \frac{b}{k - 1}\right)$ ($2 \le k \le l$ với $l(l - 1) < b \le l(l + 1)$). Số cặp *tốt* ứng với mỗi $b$ là:
$$K(b) = \lceil 2\sqrt{b} \rceil - 3.$$
Tổng số cặp *tốt* với $1 < a < b \le 100$ là:
$$T = \sum_{b=3}^{100} \left(\lceil 2\sqrt{b} \rceil - 3\right) = (20 - 3) \cdot 10 + \sum_{c=4}^{19} (c - 3)\left\lfloor \frac{c}{2} \right\rfloor.$$
Gom cặp $c = 2d - 1, 2d$ với $d = 2, \dots, 9$:
$$T = 170 + \sum_{d=2}^9 (4d - 5)d = 171 + 4\cdot\frac{9\cdot 10\cdot 19}{6} - 5\cdot\frac{9\cdot 10}{2} = 171 + 1140 - 225 = 1086.$$
Đáp số: **$1086$ cặp**.

</details>

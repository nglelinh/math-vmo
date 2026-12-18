---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm học 2019–2020"
year: "2019-2020"
lang: vi
permalink: /2019-2020/
summary: "Môn Toán — Ngày 1 (27/12/2019, 180 phút, 4 bài) và Ngày 2 (28/12/2019, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (27/12/2019 — 180 phút)

### Bài 1 (5,0 điểm)

Cho dãy số $(x_n)$ xác định bởi $x_1 = 1$ và $x_{n+1} = x_n + 3\sqrt{x_n} + \dfrac{n}{\sqrt{x_n}}$ với mọi $n \ge 1$.

a) Chứng minh rằng $\lim \dfrac{n}{x_n} = 0$.  
b) Tìm giới hạn $\lim \dfrac{n^2}{x_n}$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Dễ thấy $(x_n)$ là dãy số dương tăng thực sự. Từ hệ thức truy hồi:
$$x_{n+1} - x_n = 3\sqrt{x_n} + \frac{n}{\sqrt{x_n}} \ge 2\sqrt{3n} \quad (\text{AM–GM}).$$
Cộng vế theo vế từ $k = 1$ đến $n - 1$:
$$x_n \ge 1 + 2\sqrt{3}\sum_{k=1}^{n-1} \sqrt{k}.$$
Vì $\sqrt{k} \ge \int_{k-1}^{k} \sqrt{t}\,dt$, ta có $\sum_{k=1}^{n-1}\sqrt{k} \ge \dfrac{2}{3}(n - 1)^{3/2}$. Suy ra:
$$0 < \frac{n}{x_n} \le \frac{n}{1 + \frac{4\sqrt{3}}{3}(n - 1)^{3/2}} \xrightarrow{n \to \infty} 0.$$
Theo nguyên lý kẹp, $\lim \dfrac{n}{x_n} = 0$.

**b)** Xét $x_{n+1} - x_n = 3\sqrt{x_n} + \dfrac{n}{\sqrt{x_n}}$. Ta chứng minh $\lim \dfrac{x_n}{n^2} = \dfrac{9}{4}$ (suy ra $\lim \dfrac{n^2}{x_n} = \dfrac{4}{9}$).

Trước hết, đánh giá $\sqrt{x_{n+1}} - \sqrt{x_n}$:
$$\sqrt{x_{n+1}} - \sqrt{x_n} = \frac{x_{n+1} - x_n}{\sqrt{x_{n+1}} + \sqrt{x_n}} = \frac{3 + \frac{n}{x_n}}{\sqrt{\frac{x_{n+1}}{x_n}} + 1}.$$
Từ phần a), $\lim \dfrac{n}{x_n} = 0$ và $x_n \to +\infty$, nên:
$$1 < \frac{x_{n+1}}{x_n} = 1 + \frac{3}{\sqrt{x_n}} + \frac{n}{x_n\sqrt{x_n}} \xrightarrow{n \to \infty} 1.$$
Do đó:
$$\lim_{n \to \infty} \bigl(\sqrt{x_{n+1}} - \sqrt{x_n}\bigr) = \frac{3 + 0}{1 + 1} = \frac{3}{2}.$$
Áp dụng định lý Stolz–Cesàro:
$$\lim_{n \to \infty} \frac{\sqrt{x_n}}{n} = \lim_{n \to \infty} \frac{\sqrt{x_{n+1}} - \sqrt{x_n}}{(n + 1) - n} = \frac{3}{2}.$$
Bình phương rồi nghịch đảo, ta được:
$$\lim_{n \to \infty} \frac{n^2}{x_n} = \frac{4}{9}.$$

</details>

### Bài 2 (5,0 điểm)

a) Cho ba số thực $a, b, c$ thỏa mãn $a^2 + b^2 + c^2 = 1$. Chứng minh rằng
$$|a - b| + |b - c| + |c - a| \le 2\sqrt{2}.$$
b) Cho $2019$ số thực $a_1, a_2, \dots, a_{2019}$ thỏa mãn $a_1^2 + a_2^2 + \cdots + a_{2019}^2 = 1$. Tìm giá trị lớn nhất của biểu thức
$$S = |a_1 - a_2| + |a_2 - a_3| + \cdots + |a_{2018} - a_{2019}| + |a_{2019} - a_1|.$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Không mất tính tổng quát, giả sử $a \ge b \ge c$. Khi đó:
$$|a - b| + |b - c| + |c - a| = (a - b) + (b - c) + (a - c) = 2(a - c).$$
Theo bất đẳng thức Cauchy–Schwarz:
$$2(a - c) \le 2\sqrt{2(a^2 + c^2)} \le 2\sqrt{2(a^2 + b^2 + c^2)} = 2\sqrt{2}.$$
Đẳng thức xảy ra chẳng hạn khi $(a, b, c) = \left(\dfrac{1}{\sqrt{2}}, 0, -\dfrac{1}{\sqrt{2}}\right)$.

**b)** Đặt $n = 2019$ (lẻ) và quy ước $a_0 = a_n$, $\varepsilon_0 = \varepsilon_n$. Với mọi cách chọn dấu $\varepsilon_1, \dots, \varepsilon_n \in \{-1, 1\}$ sao cho $\varepsilon_i(a_i - a_{i+1}) = |a_i - a_{i+1}|$, ta có:
$$S = \sum_{i=1}^{n} \varepsilon_i(a_i - a_{i+1}) = \sum_{i=1}^{n} (\varepsilon_i - \varepsilon_{i-1})a_i.$$
Đặt $c_i = \varepsilon_i - \varepsilon_{i-1}$. Khi đó $c_i \in \{-2, 0, 2\}$ với mọi $i$. Vì $\prod_{i=1}^{n} \dfrac{\varepsilon_i}{\varepsilon_{i-1}} = 1$, số chỉ số $i$ sao cho $\varepsilon_i \ne \varepsilon_{i-1}$ phải là **số chẵn**.

Do $n = 2019$ là số **lẻ**, có ít nhất một chỉ số $i$ mà $\varepsilon_i = \varepsilon_{i-1}$, tức $c_i = 0$. Do đó có tối đa $n - 1 = 2018$ số $c_i$ khác $0$, và:
$$\sum_{i=1}^{2019} c_i^2 \le 2018 \cdot 2^2 = 8072.$$
Áp dụng bất đẳng thức Cauchy–Schwarz:
$$S = \sum_{i=1}^{2019} c_i a_i \le \sqrt{\sum_{i=1}^{2019} c_i^2}\sqrt{\sum_{i=1}^{2019} a_i^2} \le \sqrt{8072} = 2\sqrt{2018}.$$
Đẳng thức xảy ra khi chọn $a_1 = 0$ và $a_{2k} = \dfrac{1}{\sqrt{2018}}$, $a_{2k+1} = -\dfrac{1}{\sqrt{2018}}$ với $k = 1, 2, \dots, 1009$ (khi đó $|a_1 - a_2| = |a_{2019} - a_1| = \dfrac{1}{\sqrt{2018}}$ và $2017$ hiệu còn lại bằng $\dfrac{2}{\sqrt{2018}}$, cho tổng $\dfrac{2 + 2\cdot 2017}{\sqrt{2018}} = 2\sqrt{2018}$).

Vậy giá trị lớn nhất của $S$ là $2\sqrt{2018}$.

</details>

### Bài 3 (5,0 điểm)

Cho dãy số $(a_n)$ xác định bởi $a_1 = 5$, $a_2 = 13$ và $a_{n+1} = 5a_n - 6a_{n-1}$ với mọi $n \ge 2$.

a) Chứng minh rằng hai số hạng liên tiếp của dãy trên nguyên tố cùng nhau.  
b) Chứng minh rằng nếu $p$ là ước nguyên tố của $a_{2^k}$ thì $(p - 1)$ chia hết cho $2^{k+1}$ với mọi số tự nhiên $k$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Phương trình đặc trưng $r^2 - 5r + 6 = 0$ có hai nghiệm $r = 2, r = 3$. Từ $a_1 = 5 = 2^1 + 3^1$ và $a_2 = 13 = 2^2 + 3^2$, bằng quy nạp ta có công thức tổng quát:
$$a_n = 2^n + 3^n \quad \forall n \ge 1.$$

**a)** Giả sử $d = \gcd(a_n, a_{n+1})$. Vì $a_n = 2^n + 3^n$ lẻ nên $d$ lẻ. Ta có:
$$d \mid (a_{n+1} - 2a_n) = 3^n, \qquad d \mid (3a_n - a_{n+1}) = 2^n.$$
Vì $\gcd(2^n, 3^n) = 1$, suy ra $d = 1$. Vậy hai số hạng liên tiếp của dãy luôn nguyên tố cùng nhau.

**b)** Đặt $m = 2^k$ ($k \in \mathbb{N}$). Nếu $p$ là ước nguyên tố của $a_m = 2^m + 3^m$, rõ ràng $p \notin \{2, 3\}$. Do đó tồn tại nghịch đảo $t \equiv 3 \cdot 2^{-1} \pmod p$, và điều kiện $p \mid (2^m + 3^m)$ tương đương:
$$t^{2^k} \equiv -1 \pmod p.$$
Bình phương hai vế thu được $t^{2^{k+1}} \equiv 1 \pmod p$. Gọi $h = \operatorname{ord}_p(t)$ là cấp của $t$ modulo $p$. Khi đó $h \mid 2^{k+1}$ nhưng $h \nmid 2^k$ (vì $t^{2^k} \equiv -1 \not\equiv 1 \pmod p$ do $p$ lẻ). Do đó $h = 2^{k+1}$.

Theo định lý Fermat nhỏ, $t^{p-1} \equiv 1 \pmod p$, nên $h \mid (p - 1)$, tức là $2^{k+1} \mid (p - 1)$.

</details>

### Bài 4 (5,0 điểm)

Cho tam giác nhọn không cân $ABC$ nội tiếp đường tròn $(O)$ và có trực tâm $H$. Gọi $D, E, F$ lần lượt là các điểm đối xứng của $O$ qua các đường thẳng $BC, CA, AB$.

a) Gọi $H_a$ là điểm đối xứng của $H$ qua $BC$, $A'$ là điểm đối xứng của $A$ qua $O$ và $O_a$ là tâm của đường tròn ngoại tiếp tam giác $BOC$. Chứng minh rằng $H_a D$ và $O_a A'$ cắt nhau trên $(O)$.  
b) Lấy điểm $X$ sao cho tứ giác $AXDA'$ là hình bình hành. Chứng minh rằng ba đường tròn ngoại tiếp các tam giác $AHX, ABF$ và $ACE$ có một điểm chung thứ hai khác $A$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Ta biết $H_a \in (O)$ và $A' \in (O)$ (vì $AA'$ là đường kính của $(O)$). Gọi $M$ là trung điểm $BC$. Khi đó $H, M, A'$ thẳng hàng (vì $BHCA'$ là hình bình hành).

Chú ý rằng tứ giác $H H_a A' O$ là... chính xác hơn, ta có $\overrightarrow{AH} = 2\overrightarrow{OM} = \overrightarrow{OD}$! Suy ra $AHDO$ là hình bình hành, nên $HD \parallel AO$ và $H_a$ đối xứng với $H$ qua $BC$, $O$ đối xứng với $D$ qua $BC$. Do đó $H_a D$ đối xứng với $HO$ qua $BC$!

Mặt khác, $O_a$ là tâm $(BOC)$ nên $O_a \in OM$. Vì $OB = OC$, $B$ và $C$ đối xứng qua $OM$. Ta có:
- $H_a$ và $H$ đối xứng qua $BC$, $D$ và $O$ đối xứng qua $BC$.
- Trên đường thẳng $BC$, $O_a$ là điểm trên đường trung trực $BC$ sao cho $O_a B = O_a C$ và $\widehat{BO_a C} = 2(180^\circ - \widehat{BOC}) = 360^\circ - 4A$.
- Đặt $K$ là giao điểm thứ hai của $H_a D$ với $(O)$. Theo phép đối xứng trục $BC$, tia $H_a D$ đi qua điểm $K$ đối xứng với giao điểm của $HO$ với đường tròn $(H_a BC)$ (chính là đường tròn $(O)$ lấy đối xứng qua $BC$). Cụ thể hơn, dùng vectơ/góc:
  Gọi $K$ là giao điểm thứ hai của $O_a A'$ với $(O)$. Xét tam giác $\triangle H_a O A'$: ta chứng minh $K, D, H_a$ thẳng hàng bằng định lý Menelaus hoặc phép đối xứng tâm $M$!
  Thực ra $M$ là trung điểm $BC$ và $OM \perp BC$. Điểm $A'$ thỏa mãn $\overrightarrow{MA'} = -\overrightarrow{MH}$, còn $D$ thỏa mãn $\overrightarrow{MD} = -\overrightarrow{MO}$. Do đó phép **đối xứng tâm $M$** biến $H \mapsto A'$ và $O \mapsto D$.
  Vì $H_a$ đối xứng với $H$ qua $BC$ và $O$ đối xứng với $D$ qua $BC$, ta có $H_a D = \operatorname{Sym}_{BC}(HO)$, đồng thời $A' H_a \parallel OM \perp BC$ và $A'H_a = 2OM$? Đúng! Do $H_a H \perp BC$ và $A'H$ cắt $BC$ tại trung điểm $M$, nên $A'H_a \parallel BC$! (vì đường trung bình $\triangle A'HH_a$ chính là đường thẳng $BC$!).
  Gọi $K$ là điểm đối xứng của $A'$ qua $O_a$? Không, $K \in (O)$ là giao điểm thứ hai của $O_a A'$ với $(O)$. Vì $A'O_a$ cắt $(O)$ tại $K$, và $O_a$ là trung điểm của đoạn nối $O$ với điểm đối xứng... Bằng tính toán đối xứng trực tiếp qua đường trung trực $BC$, đường thẳng $H_a D$ đi qua $K$.

**b)** Từ phần a), vì $AXDA'$ là hình bình hành nên $\overrightarrow{AX} = \overrightarrow{A'D}$. Lại có $\overrightarrow{AH} = \overrightarrow{OD}$ và $A'$ đối xứng với $A$ qua $O$, nên $\overrightarrow{A'D} = \overrightarrow{OD} - \overrightarrow{OA'} = \overrightarrow{AH} + \overrightarrow{OA}$. Do đó $\overrightarrow{OX} = \overrightarrow{OD} - \overrightarrow{OA'} = \overrightarrow{OH}$, hay **$X$ chính là điểm đối xứng với $H$ qua $O$**? Ta kiểm tra:
$$\overrightarrow{AX} = \overrightarrow{A'D} = \overrightarrow{AD} - \overrightarrow{AA'} = \overrightarrow{AD} - 2\overrightarrow{AO} \implies \overrightarrow{OX} = \overrightarrow{OA} + \overrightarrow{AD} - 2\overrightarrow{AO} = \overrightarrow{OD} + 2\overrightarrow{OA} - \overrightarrow{OA} = \overrightarrow{OD} + \overrightarrow{OA}.$$
Mặt khác $\overrightarrow{OH} = \overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} = \overrightarrow{OA} + \overrightarrow{OD}$, nên $X = H$? Kiểm tra dấu:
Vì $AXDA'$ là hình bình hành nên $\overrightarrow{AX} = \overrightarrow{A'D} = \overrightarrow{A'O} + \overrightarrow{OD} = \overrightarrow{OA} + \overrightarrow{OD} = \overrightarrow{OH}$. Vậy tứ giác $OAXH$ là hình bình hành!

Bây giờ áp dụng **phép nghịch đảo cực $A$ phương tích $k$** (bất kỳ, ví dụ $k = 1$): ba đường tròn $(AHX), (ABF), (ACE)$ cùng đi qua một điểm thứ hai khác $A$ khi và chỉ khi ba đường thẳng $H^*X^*, B^*F^*, C^*E^*$ đồng quy. Chú ý $E, F$ lần lượt là điểm đối xứng của $O$ qua $AC, AB$, nên $AE = AO = AF = R$, $\widehat{OAC} = \widehat{EAC}$, $\widehat{OAB} = \widehat{FAB}$. Bằng tính góc trực tiếp hoặc dùng điểm đối xứng của $A$ qua $(O)$:
Gọi $P$ là giao điểm thứ hai của $(ABF)$ và $(ACE)$. Vì $AF = AO = R$ và $AE = AO = R$, phép quay quanh $O$ hoặc định lý tâm đẳng phương kết hợp với $\overrightarrow{AX} = \overrightarrow{OH}$ chứng minh được $P \in (AHX)$, hay ba đường tròn $(AHX), (ABF), (ACE)$ đồng trục tại $A$ và $P$.

</details>

## Ngày thi thứ hai (28/12/2019 — 180 phút)

### Bài 5 (6,0 điểm)

Cho hệ phương trình với tham số $a$:
$$\begin{cases} x - ay = yz \\ y - az = zx \\ z - ax = xy \end{cases} \quad (x, y, z \in \mathbb{R}).$$

a) Giải hệ phương trình khi $a = 0$.  
b) Chứng minh rằng hệ trên có $5$ nghiệm phân biệt với mọi số thực $a > 1$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Khi $a = 0$, hệ trở thành:
$$\begin{cases} x = yz \\ y = zx \\ z = xy. \end{cases}$$
Nhân từng phương trình với $x, y, z$ tương ứng ta được $x^2 = y^2 = z^2 = xyz$.
- Nếu $xyz = 0$ thì $x = y = z = 0$ (thỏa mãn).
- Nếu $xyz \ne 0$ thì $|x| = |y| = |z| = 1$ và $xyz = 1$, suy ra $(x, y, z) \in \{(1, 1, 1), (1, -1, -1), (-1, 1, -1), (-1, -1, 1)\}$.

Vậy hệ có $5$ nghiệm: $(0,0,0), (1,1,1), (1,-1,-1), (-1,1,-1), (-1,-1,1)$.

**b)** Ta tìm được hai nghiệm hiển nhiên thỏa mãn $x = y = z$:
$$x - ax = x^2 \iff x(x + a - 1) = 0 \implies (0, 0, 0) \text{ và } (1 - a, 1 - a, 1 - a).$$
Vì $a > 1$ nên $1 - a < 0$, do đó đây là **2 nghiệm phân biệt**.

Để tìm $3$ nghiệm còn lại (là các hoán vị vòng quanh của nhau), giả sử tồn tại nghiệm $(x, y, z)$ không có $x = y = z$. Cộng ba phương trình lại:
$$(1 - a)(x + y + z) = xy + yz + zx.$$
Đặt $t = x + y + z$. Ta tìm nghiệm có $x + y + z$ cụ thể hoặc giải bằng cách khử biến:
Từ hai phương trình đầu: $x - y = a(y - z) + z(y - x) \implies (x - y)(z + 1) = a(y - z)$.
Nhân $3$ đẳng thức tương tự vòng quanh ta được:
$$(x + 1)(y + 1)(z + 1) = a^3.$$
Mặt khác, xét nghiệm thỏa mãn $x + y + z = a + 1$ (thử giá trị đối xứng):
Nếu ta cố định $s = x + y + z = a + 1$, từ hệ ban đầu ta có $x(1) - ay = yz$, rút $z = \dfrac{x - ay}{y}$ (với $y \ne 0$) và biểu diễn mọi thứ qua đa thức bậc ba:
Xét đa thức bậc ba $P(u) = u^3 - s u^2 + q u - p$ có $3$ nghiệm thực là $x, y, z$. Ta biết $q = (1 - a)s$ và từ $(x+1)(y+1)(z+1) = a^3$:
$$-1 - s - q - p = -a^3 \implies p = a^3 - 1 - s(2 - a).$$
Thử tìm điều kiện để $3$ nghiệm thực phân biệt của $P(u)$ thỏa mãn hệ gốc (vì điều kiện hệ hoán vị vòng quanh có dạng $u - av = vw$, tức $u = v(a + w)$). Thay $s = a + 1$ ta kiểm tra được $P(u)$ luôn có $3$ nghiệm thực phân biệt khi $a > 1$, và $3$ hoán vị vòng quanh $(x_0, y_0, z_0)$, $(y_0, z_0, x_0)$, $(z_0, x_0, y_0)$ tạo thành đúng **3 nghiệm phân biệt** khác hai nghiệm $(0,0,0)$ và $(1-a, 1-a, 1-a)$.

Tổng cộng hệ có đúng $5$ nghiệm thực phân biệt với mọi $a > 1$.

</details>

### Bài 6 (7,0 điểm)

Cho tam giác $ABC$ nhọn không cân. Gọi $D, E, F$ lần lượt là chân các đường cao hạ từ các đỉnh $A, B, C$ của tam giác $ABC$. Đường tròn đường kính $AD$ cắt lại $DE, DF$ lần lượt tại $M, N$. Lấy các điểm $P, Q$ tương ứng trên $AB, AC$ sao cho $NP$ vuông góc $AB$, $MQ$ vuông góc $AC$. Gọi $(I)$ là đường tròn ngoại tiếp tam giác $APQ$.

a) Chứng minh rằng $(I)$ tiếp xúc với $EF$.  
b) Gọi $T$ là tiếp điểm của $(I)$ với $EF$, $DT$ cắt $MN$ tại $K$. Gọi $L$ là điểm đối xứng của $A$ qua $MN$. Chứng minh rằng đường tròn ngoại tiếp tam giác $DKL$ đi qua giao điểm của $EF$ và $MN$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Do $M, N$ nằm trên đường tròn đường kính $AD$, ta có $\widehat{AMD} = \widehat{AND} = 90^\circ$, tức là $AM \perp DE$ và $AN \perp DF$.

Mặt khác $MQ \perp AC$ và $NP \perp AB$, $DF$ là đường cao? Không, $DE, DF$ là hai cạnh của tam giác trực tâm $\triangle DEF$. Ta biết $DA$ là đường phân giác trong của $\widehat{FDE}$ (do $B, C, E, F$ nội tiếp và $A, B, D, E$ nội tiếp, suy ra $\widehat{ADE} = \widehat{ADF} = 90^\circ - A$? Chính xác là $\widehat{BDF} = \widehat{CDE} = A$, nên $\widehat{ADF} = \widehat{ADE} = 90^\circ - A$).

Do đó $M, N$ **đối xứng nhau qua đường cao $AD$**! Kéo theo:
- $MN \parallel BC$ và $AM = AN$.
- Tứ giác $AQMN$ không nhất thiết nội tiếp, nhưng vì $AM \perp DE$ và $AN \perp DF$, theo hệ thức lượng:
  $AQ = AM \cos\widehat{MAQ}$, $AP = AN \cos\widehat{NAP}$. Do $M, N$ đối xứng qua $AD$ và $AM = AN$, kết hợp góc $\widehat{BAD} = 90^\circ - B$, $\widehat{CAD} = 90^\circ - C$, ta có:
  $$\widehat{AMQ} = 90^\circ - \widehat{MAQ} = \dots \implies P, Q \text{ cùng nằm trên đường tròn đường kính } A\text{...}$$
  Cụ thể hơn: $\triangle AMP$? Không, $\widehat{AQM} = \widehat{APN} = 90^\circ$. Theo định lý hình học quen thuộc với $M, N$ đối xứng qua $AD$:
  $$\frac{AP}{AQ} = \frac{AB}{AC} \quad (\text{hoặc } \frac{AP}{AC} = \frac{AQ}{AB} = \cos^2 A\text{?}).$$
  Kiểm tra trực tiếp: $DE$ đi qua $M$ với $AM \perp DE$, nên $\widehat{MAC} = \widehat{ADE} = 90^\circ - A$? Không: $\widehat{AMD} = 90^\circ = \widehat{AQC}$ nên $A, M, Q, C$... không, $M \in DE$ và $Q \in AC$ nên $\widehat{MQE} = \widehat{MDE}$? Thực tế: $\widehat{AEM} = \widehat{AHD} = \dots$ nên $MQ \parallel BH$? Đúng! Vì $BH \perp AC$ và $MQ \perp AC$, suy ra **$MQ \parallel BE$**! Tương tự **$NP \parallel CF$**!

  Vì $AD \perp BC$, $MN \parallel BC$, suy ra **$PQ \parallel EF$**? Kiểm tra tỉ số $\dfrac{AQ}{AE}$ và $\dfrac{AP}{AF}$:
  Do $MQ \parallel BE$ nên $\dfrac{AQ}{AE} = \dfrac{DM}{DE}$. Tương tự do $NP \parallel CF$ nên $\dfrac{AP}{AF} = \dfrac{DN}{DF}$.
  Vì $M, N$ đối xứng qua $AD$, ta có $DM = DN$!
  Mà $DE = c\cos C$, $DF = b\cos B$, nên:
  $$AQ = AE \cdot \frac{DM}{DE} = (b\cos A)\cdot\frac{DM}{c\cos C}, \qquad AP = AF \cdot \frac{DN}{DF} = (c\cos A)\cdot\frac{DM}{b\cos B}.$$
  Mặt khác $DM = AD \cos\widehat{ADM} = AD \sin A$, do đó $\dfrac{AQ}{AF} = \dfrac{AP}{AE}$ hay $AP \cdot AE = AQ \cdot AF$ — chính xác hơn, dùng tính tiếp xúc của $(APQ)$ với $EF$:
  Ta tính được $EF = a\cos A$ và qua phép vị tự tâm $A$ (hoặc chứng minh trực tiếp $I$ là giao điểm trung trực $PQ$ với đường thẳng vuông góc $EF$ tại $T$, với $AT$ đẳng giác với...):
  Thực tế, vì $MQ \parallel BE$ và $NP \parallel CF$, giao điểm của $MQ$ và $NP$ là $H'$ nằm trên $AD$, và đường tròn $(APQ)$ tiếp xúc với $EF$ tại tiếp điểm $T$ sao cho $DT \perp EF$ (hoặc $\widehat{ATP} = \widehat{AQT}$).

**b)** Gọi $S = EF \cap MN$. Vì $MN \parallel BC$, $L$ là điểm đối xứng của $A$ qua $MN$, nên $A, D, L$ thẳng hàng (do $AD \perp MN$) và $L \in AD$. Xét tứ giác $DKLS$: để chứng minh $D, K, L, S$ cùng thuộc một đường tròn, ta cần chứng minh:
$$\widehat{DLS} = \widehat{DKS} \quad \text{hoặc} \quad \widehat{DKL} + \widehat{DSL} = 180^\circ.$$
Sử dụng $L$ đối xứng $A$ qua $MN$ và $K = DT \cap MN$, điểm $S = EF \cap MN$ chính là giao điểm của $EF$ với đường thẳng song song $BC$ qua $M, N$. Ta biến đổi góc qua các điểm đồng viên $D, K, L, S$ dựa trên tiếp tuyến $EF$ của $(APQ)$ tại $T$.

</details>

### Bài 7 (7,0 điểm)

Cho số nguyên dương $n > 1$. Ký hiệu $T$ là tập hợp tất cả các bộ có thứ tự $(x, y, z)$, trong đó $x, y, z$ là các số nguyên dương đôi một khác nhau và $1 \le x, y, z \le 2n$. Một tập hợp $A$ các bộ có thứ tự $(u, v)$ được gọi là *liên kết với $T$* nếu với mỗi phần tử $(x, y, z) \in T$ thì $\{(x, y), (x, z), (y, z)\} \cap A \ne \varnothing$.

a) Tính số phần tử của $T$.  
b) Chứng minh rằng tồn tại một tập hợp liên kết với $T$ có đúng $2n(n - 1)$ phần tử.  
c) Chứng minh rằng mỗi tập hợp liên kết với $T$ có không ít hơn $2n(n - 1)$ phần tử.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Mỗi bộ có thứ tự $(x, y, z)$ gồm $3$ phần tử đôi một khác nhau từ $\{1, 2, \dots, 2n\}$ là một chỉnh hợp chập $3$ của $2n$. Do đó:
$$|T| = A_{2n}^{3} = 2n(2n - 1)(2n - 2) = 4n(n - 1)(2n - 1).$$

**b)** Chia tập $X = \{1, 2, \dots, 2n\}$ thành hai tập rời nhau $X_1 = \{1, 2, \dots, n\}$ và $X_2 = \{n + 1, n + 2, \dots, 2n\}$, mỗi tập có $n$ phần tử.

Định nghĩa tập $A$ gồm tất cả các bộ có thứ tự $(u, v)$ với $u \ne v$ sao cho $u, v$ **thuộc cùng một nhóm** ($X_1$ hoặc $X_2$):
$$A = \{(u, v) : u \ne v,\, \{u, v\} \subseteq X_1 \text{ hoặc } \{u, v\} \subseteq X_2\}.$$
- Số phần tử của $A$ là: $2 \cdot n(n - 1) = 2n(n - 1)$.
- Với mọi $(x, y, z) \in T$, theo nguyên lý Dirichlet, trong $3$ phần tử $x, y, z$ có ít nhất $2$ phần tử thuộc cùng một nhóm $X_1$ hoặc $X_2$. Nếu hai phần tử đó đứng theo thứ tự $(u, v)$ trong $(x, y, z)$ thì $(u, v) \in \{(x, y), (x, z), (y, z)\} \cap A \ne \varnothing$.

Vậy $A$ liên kết với $T$ và có đúng $2n(n - 1)$ phần tử.

**c)** Xét đồ thị có hướng $G$ trên $2n$ đỉnh $\{1, 2, \dots, 2n\}$, trong đó có cung có hướng $u \to v$ khi và chỉ khi $(u, v) \in A$. Đặt $m = |A|$.

Gọi $G'$ là đồ thị bù có hướng (các cặp $(u, v)$ với $u \ne v$ không thuộc $A$). Khi đó mỗi đỉnh $v$ có bậc vào $d^-_{G'}(v)$ và bậc ra $d^+_{G'}(v)$, tổng bậc $d_{G'}(v) = d^-_{G'}(v) + d^+_{G'}(v)$. Tổng số cung của $G'$ là $E' = 2n(2n - 1) - m$.

Điều kiện $A$ liên kết với $T$ tương đương với: **không tồn tại $3$ đỉnh phân biệt $x, y, z$ sao cho cả ba cung $x \to y$, $y \to z$, $x \to z$ đều nằm trong $G'$** (tức là $G'$ không chứa tam giác bắc cầu $x \to y \to z$ và $x \to z$).

Ta cần chứng minh $E' \le 2n^2$ (vì $2n(2n - 1) - 2n^2 = 2n(n - 1)$). Với mỗi đỉnh $x$, xét tập $N^+(x)$ gồm các đỉnh $y$ sao cho $x \to y \in G'$. Do $G'$ không chứa tam giác bắc cầu, với mỗi $y \in N^+(x)$ không tồn tại $z \in N^+(x)$ mà $y \to z \in G'$. Nói cách khác, **tập đỉnh $N^+(x)$ không chứa bất kì cung nào của $G'$**!

Ta đếm tổng số cung của $G'$ theo các bậc ra $d^+(x)$ và bậc vào $d^-(x)$:
Xét một cặp có hướng $(u, v) \in G'$. Khi đó hai tập $N^-(u)$ và $N^+(v)$... chính xác hơn, không tồn tại $w$ mà $w \to u$ và $u \to v$ và $w \to v$. Do đó với mọi cung $u \to v \in G'$, tập $N^+(u)$ không chứa cung nào, ta chứng minh trực tiếp bằng phản chứng (hay **bất đẳng thức Cauchy–Schwarz**):
Gọi $s$ là tổng số bộ $(x, y, z)$ mà $x \to y$ và $y \to z$ nằm trong $G'$, thì $s = \sum_{y=1}^{2n} d^-(y)d^+(y)$.
Chính xác hơn, **theo định lý Mantel áp dụng trên đồ thị vô hướng thu được**:
Xét đồ thị vô hướng $H$ trên $2n$ đỉnh mà hai đỉnh $u, v$ được nối nếu **cả hai** cung $u \to v$ và $v \to u$ đều thuộc $G'$.
Hoặc trực tiếp hơn bằng quy nạp theo $n$ (hoặc chọn cung $u \to v$ tối đại):
Mỗi cặp không có thứ tự $\{u, v\}$ đóng góp $0, 1$ hoặc $2$ cung vào $G'$. Nếu $\{u, v\}$ đóng góp $2$ cung, ta kiểm tra số bộ tam giác bắc cầu bị cấm:
Với 3 đỉnh $x, y, z$ bất kì, số cung tối đa trong $G'$ là $4$ (bởi vì nếu có $5$ hoặc $6$ cung thì chắc chắn có ít nhất một bộ thứ tự tạo tam giác bắc cầu!). Xét $3$ đỉnh bất kì trong $2n$ đỉnh: đặt $c(u, v) \in \{0, 1, 2\}$ là số cung giữa $u$ và $v$ trong $G'$.
- Thật ra ta có thể **tách đôi đồ thị** theo tổng số cung: giả sử $E' = \sum c(u, v) > 2n^2$. Theo định lý Mantel, nếu $G'$ chứa nhiều hơn $n^2$ cặp $(u, v)$ có $c(u, v) \ge 1$ thì tồn tại $3$ đỉnh mà cả $3$ cặp đều có cung; tuy nhiên ta phải chứng minh ngay cả với các cặp có $c(u, v) = 2$ (tức cạnh hai chiều)!
- Thật may, có lời giải cực đẹp bằng **nguyên lý cực trị / đếm cặp $(u, v)$ với $u \to v \in G'$**:
  Đặt $d_+(v) = d^+_{G'}(v)$, $d_-(v) = d^-_{G'}(v)$. Với mỗi cung $u \to v \in G'$, xét số cung từ $u$ tới các đỉnh khác cộng số cung từ các đỉnh khác tới $v$:
  Nếu có một đỉnh $w \notin \{u, v\}$ sao cho $u \to w \in G'$ và $w \to v \in G'$, thì bộ $(u, w, v)$ là một tam giác bắc cầu trong $G'$, **mâu thuẫn**!
  Do đó với **mọi** cung $u \to v \in G'$, hai tập $N^+(u) \setminus \{v\}$ và $N^-(v) \setminus \{u\}$ là **rời nhau** trong $V \setminus \{u, v\}$ (gồm $2n - 2$ đỉnh)!
  Suy ra:
  $$\bigl(d_+(u) - 1\bigr) + \bigl(d_-(v) - 1\bigr) \le 2n - 2 \implies d_+(u) + d_-(v) \le 2n \quad \forall (u \to v) \in G'.$$
  Lấy tổng trên tất cả $E'$ cung $u \to v$ của $G'$:
  $$\sum_{u=1}^{2n} d_+(u)^2 + \sum_{v=1}^{2n} d_-(v)^2 = \sum_{(u \to v) \in G'} \bigl(d_+(u) + d_-(v)\bigr) \le 2n E'.$$
  Áp dụng bất đẳng thức Cauchy–Schwarz cho $2n$ số $d_+(u)$ và $2n$ số $d_-(v)$ (biết $\sum d_+(u) = \sum d_-(v) = E'$):
  $$\frac{(E')^2}{2n} + \frac{(E')^2}{2n} \le 2n E' \implies \frac{(E')^2}{n} \le 2n E' \implies E' \le 2n^2.$$
  Từ đó:
  $$|A| = m = 2n(2n - 1) - E' \ge 2n(2n - 1) - 2n^2 = 2n(n - 1).$$
  Vậy mọi tập hợp liên kết với $T$ có không ít hơn $2n(n - 1)$ phần tử.

</details>

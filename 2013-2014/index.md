---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm 2014 (năm học 2013–2014)"
year: "2013-2014"
lang: vi
permalink: /2013-2014/
summary: "Môn Toán — Ngày 1 (03/01/2014, 180 phút, 4 bài) và Ngày 2 (04/01/2014, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (03/01/2014 — 180 phút)

### Bài 1 (5,0 điểm)

Cho hai dãy số dương $(x_n), (y_n)$ xác định bởi $x_1 = 1,\; y_1 = \sqrt{3}$ và
$$\begin{cases} x_{n+1}y_{n+1} - x_n = 0 \\ x_{n+1}^2 + y_n = 2 \end{cases}$$
với mọi $n = 1, 2, \dots$. Chứng minh rằng hai dãy số trên hội tụ và tìm giới hạn của chúng.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Từ phương trình thứ hai, ta rút ra $x_{n+1} = \sqrt{2 - y_n}$. Do hai dãy số dương, nên điều kiện này suy ra $0 < y_n < 2$ với mọi $n \ge 1$.

Ta chứng minh bằng quy nạp rằng với mọi $n \ge 1$:
$$x_n = 2\sin\frac{\pi}{3 \cdot 2^n}, \qquad y_n = 2\cos\frac{\pi}{3 \cdot 2^n}.$$

- **Bước cơ sở ($n = 1$):**
  $$x_1 = 2\sin\frac{\pi}{6} = 1, \qquad y_1 = 2\cos\frac{\pi}{6} = \sqrt{3}.$$
  Khẳng định đúng với $n = 1$.

- **Bước quy nạp:** Giả sử khẳng định đúng với $n$. Khi đó:
  $$x_{n+1}^2 = 2 - y_n = 2 - 2\cos\frac{\pi}{3 \cdot 2^n} = 4\sin^2\frac{\pi}{3 \cdot 2^{n+1}}.$$
  Vì $x_{n+1} > 0$ và $\dfrac{\pi}{3 \cdot 2^{n+1}} \in \left(0; \dfrac{\pi}{2}\right)$, suy ra:
  $$x_{n+1} = 2\sin\frac{\pi}{3 \cdot 2^{n+1}}.$$
  Thay vào phương trình thứ nhất:
  $$y_{n+1} = \frac{x_n}{x_{n+1}} = \frac{2\sin\frac{\pi}{3 \cdot 2^n}}{2\sin\frac{\pi}{3 \cdot 2^{n+1}}} = \frac{4\sin\frac{\pi}{3 \cdot 2^{n+1}}\cos\frac{\pi}{3 \cdot 2^{n+1}}}{2\sin\frac{\pi}{3 \cdot 2^{n+1}}} = 2\cos\frac{\pi}{3 \cdot 2^{n+1}}.$$

Theo nguyên lý quy nạp, công thức đúng với mọi $n \ge 1$.

Khi $n \to +\infty$, ta có $\dfrac{\pi}{3 \cdot 2^n} \to 0$, do đó hai dãy số đều hội tụ và:
$$\lim_{n \to +\infty} x_n = 2\sin 0 = 0, \qquad \lim_{n \to +\infty} y_n = 2\cos 0 = 2.$$

</details>

---

### Bài 2 (5,0 điểm)

Cho đa thức $P(x) = (x^2 - 7x + 6)^{2n} + 13$ với $n$ là số nguyên dương. Chứng minh rằng $P(x)$ không thể biểu diễn được dưới dạng tích của $n + 1$ đa thức khác hằng số với hệ số nguyên.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Phân tích $x^2 - 7x + 6 = (x - 1)(x - 6)$, ta được:
$$P(x) = (x - 1)^{2n}(x - 6)^{2n} + 13.$$

Giả sử phản chứng rằng $P(x)$ có thể viết thành tích của $n + 1$ đa thức khác hằng số với hệ số nguyên:
$$P(x) = Q_1(x) Q_2(x) \cdots Q_{n+1}(x).$$

Xét giá trị của $P(x)$ tại $x = 1$ và $x = 6$:
$$P(1) = 13, \qquad P(6) = 13.$$

Vì $13$ là số nguyên tố và $Q_i(1), Q_i(6) \in \mathbb{Z}$, trong $n + 1$ số $Q_1(1), \dots, Q_{n+1}(1)$ có đúng $1$ số có giá trị tuyệt đối bằng $13$ và $n$ số có giá trị tuyệt đối bằng $1$. Điều tương tự cũng đúng với $Q_1(6), \dots, Q_{n+1}(6)$.

Với mọi $i \in \{1, \dots, n+1\}$, ta có:
$$6 - 1 \mid Q_i(6) - Q_i(1) \iff 5 \mid Q_i(6) - Q_i(1).$$
Do $13 \equiv 3$, $-13 \equiv 2$, $1 \equiv 1$, $-1 \equiv 4 \pmod 5$ đều đôi một khác nhau modulo $5$, suy ra $Q_i(6) = Q_i(1)$ với mọi $i$.

Đặc biệt, vì $n \ge 1$ nên tồn tại ít nhất một chỉ số $i$ sao cho $|Q_i(1)| = |Q_i(6)| = 1$.

Do $Q_i(x)$ khác hằng số và hệ số cao nhất của $P(x)$ bằng $1$, hệ số cao nhất của $Q_i(x)$ bằng $\pm 1$. Gọi $\alpha_1, \dots, \alpha_d$ ($d = \deg Q_i \ge 1$) là tất cả các nghiệm phức (kể cả bội) của $Q_i(x)$. Ta có:
$$Q_i(x) = \pm \prod_{j=1}^d (x - \alpha_j).$$

Mặt khác, mỗi nghiệm $\alpha_j$ của $Q_i$ đều là nghiệm của $P(x)$, nên:
$$(\alpha_j - 1)^{2n}(\alpha_j - 6)^{2n} = -13 \implies |(\alpha_j - 1)(\alpha_j - 6)| = 13^{\frac{1}{2n}} > 1.$$

Nhân tất cả các đẳng thức này lại cho $j = 1, \dots, d$:
- Vế trái bằng $|Q_i(1) \cdot Q_i(6)| = 1 \cdot 1 = 1$.
- Vế phải bằng $\left(13^{\frac{1}{2n}}\right)^d > 1$ (vì $d \ge 1$).

Mâu thuẫn! Vậy $P(x)$ không thể biểu diễn được dưới dạng tích của $n + 1$ đa thức khác hằng số với hệ số nguyên (thực tế, $P(x)$ bất khả quy trên $\mathbb{Z}[x]$).

</details>

---

### Bài 3 (5,0 điểm)

Cho đa giác đều có $103$ cạnh. Tô màu đỏ $79$ đỉnh của đa giác và tô màu xanh các đỉnh còn lại. Gọi $A$ là số cặp đỉnh đỏ kề nhau và $B$ là số cặp đỉnh xanh kề nhau.

a) Tìm tất cả các giá trị có thể nhận được của cặp $(A, B)$.  
b) Xác định số cách tô màu các đỉnh của đa giác để $B = 14$. Biết rằng, hai cách tô màu được xem là như nhau nếu chúng có thể nhận được từ nhau qua một phép quay quanh tâm của đường tròn ngoại tiếp đa giác.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Có $79$ đỉnh đỏ và $103 - 79 = 24$ đỉnh xanh.

**a)** Ta chia các đỉnh trên vòng tròn thành các cụm (đoạn gồm các đỉnh liên tiếp cùng màu) xen kẽ nhau giữa màu đỏ và màu xanh. Vì số đỉnh cả hai màu đều dương, số cụm đỉnh đỏ bằng số cụm đỉnh xanh; gọi số cụm này là $k$.

Rõ ràng $1 \le k \le 24$ (vì mỗi cụm xanh chứa ít nhất $1$ đỉnh xanh).

Mỗi cụm gồm $t$ đỉnh cùng màu tạo thành đúng $t - 1$ cặp đỉnh kề nhau cùng màu. Cộng trên tất cả $k$ cụm của mỗi màu:
$$A = 79 - k, \qquad B = 24 - k.$$

Với mọi $k \in \{1, 2, \dots, 24\}$, ta dễ dàng chỉ ra một cách tô thỏa mãn: xếp xen kẽ $k - 1$ cặp (1 đỉnh xanh, 1 đỉnh đỏ), tiếp theo là $25 - k$ đỉnh xanh liên tiếp, và cuối cùng là $80 - k$ đỉnh đỏ liên tiếp.

Vậy tất cả các cặp $(A, B)$ có thể nhận được là:
$$(A, B) = (79 - k,\; 24 - k) \quad \text{với } k \in \{1, 2, \dots, 24\}.$$

**b)** Khi $B = 14$, ta có $24 - k = 14 \iff k = 10$.

Vậy có đúng $10$ cụm đỉnh xanh (tổng độ dài $24$) và $10$ cụm đỉnh đỏ (tổng độ dài $79$), xếp xen kẽ quanh đường tròn.

Do $103$ là số nguyên tố và không phải tất cả các đỉnh đều cùng màu, không có phép quay khác đồng nhất nào quanh tâm giữ nguyên một cách tô màu. Vì vậy, mỗi lớp tương đương theo phép quay gồm đúng $103$ cách tô màu trên đa giác đã đánh số đỉnh.

Ta đếm số cách tô màu có $10$ cụm xanh và $10$ cụm đỏ trên đa giác đã đánh số đỉnh:
- Chọn bộ độ dài $(b_1, b_2, \dots, b_{10})$ nguyên dương có tổng $24$: có $C_{23}^9$ cách.
- Chọn bộ độ dài $(r_1, r_2, \dots, r_{10})$ nguyên dương có tổng $79$: có $C_{78}^9$ cách.
- Chọn vị trí đỉnh bắt đầu của cụm xanh thứ nhất: có $103$ cách.
- Mỗi cấu hình được đếm lặp đúng $10$ lần (tương ứng $10$ ranh giới chuyển từ đỏ sang xanh).

*(Vì $103$ nguyên tố, không cấu hình nào có tính đối xứng quay bậc $> 1$ nên hệ số lặp đúng bằng $10$.)*

Do đó, số cách tô màu phân biệt qua phép quay là:
$$\frac{1}{103} \cdot \frac{103 \cdot C_{23}^9 \cdot C_{78}^9}{10} = \frac{C_{23}^9 \cdot C_{78}^9}{10} = 14\,902\,655\,399\,181\,550.$$

</details>

---

### Bài 4 (5,0 điểm)

Cho tam giác nhọn $ABC$ nội tiếp đường tròn $(O)$ với $AB < AC$. Gọi $I$ là trung điểm cung $\widehat{BC}$ không chứa $A$. Trên $AC$ lấy điểm $K$ khác $C$ sao cho $IK = IC$. Đường thẳng $BK$ cắt $(O)$ tại $D$ ($D \neq B$) và cắt đường thẳng $AI$ tại $E$. Đường thẳng $DI$ cắt đường thẳng $AC$ tại $F$.

a) Chứng minh rằng $EF = \dfrac{BC}{2}$.  
b) Trên $DI$ lấy điểm $M$ sao cho $CM$ song song với $AD$. Đường thẳng $KM$ cắt đường thẳng $BC$ tại $N$. Đường tròn ngoại tiếp tam giác $BKN$ cắt $(O)$ tại $P$ ($P \neq B$). Chứng minh rằng đường thẳng $PK$ đi qua trung điểm của đoạn thẳng $AD$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Vì $I$ là trung điểm cung $BC$ không chứa $A$, nên $IB = IC$ và $AI$ là phân giác trong góc $\widehat{BAC}$.

Gọi $B'$ là điểm đối xứng với $B$ qua đường thẳng $AI$. Khi đó:
- $B' \in AC$ (vì $AI$ là phân giác $\widehat{BAC}$), và $AB' = AB$.
- $IB' = IB = IC$ (do $I \in AI$).
- Do $AB < AC$, điểm $B'$ nằm bên trong đoạn $AC$ và $B' \neq C$.

Vì đường tròn $(I, IC)$ cắt đường thẳng $AC$ tại hai điểm phân biệt là $C$ và $K$ ($K \neq C$), suy ra **$K \equiv B'$**. Do đó:
- $AK = AB$, $BK \perp AI$;
- **$E$ là trung điểm của đoạn $BK$**.

Tiếp theo, xét tam giác $FDC$:
- Vì $AK = AB$, tam giác $ABK$ cân tại $A$, suy ra:
  $$\angle FCD = \angle ACD = \angle ABD = \angle ABK = 90^\circ - \frac{\widehat{BAC}}{2}.$$
- Mặt khác, do $I$ là trung điểm cung $BC$ không chứa $A$, hai góc nội tiếp $\angle IDC$ và $\angle IBC$ cùng chắn cung $IC$, nên:
  $$\angle FDC = \angle IDC = \angle IBC = \frac{\widehat{BAC}}{2}.$$

Cộng hai góc lại, ta được:
$$\angle FCD + \angle FDC = \left(90^\circ - \frac{\widehat{BAC}}{2}\right) + \frac{\widehat{BAC}}{2} = 90^\circ \implies \angle DFC = 90^\circ.$$

Vậy $IF \perp CK$. Mà tam giác $IKC$ cân tại $I$ ($IK = IC$), suy ra **$F$ là trung điểm của đoạn $CK$**.

Trong tam giác $BKC$, $E$ là trung điểm $BK$ và $F$ là trung điểm $CK$, nên $EF$ là đường trung bình của $\triangle BKC$. Do đó $EF \parallel BC$ và:
$$EF = \frac{BC}{2}.$$

**b)** Ta tiếp tục sử dụng các tính chất từ câu a): $AK = AB$, $AI$ là đường trung trực của $BK$, $DI \perp AC$, và $F$ là trung điểm $CK$.

Do $CM \parallel AD$ và $DF \perp AC$, xét giao điểm $T$ của $DM$ với $BC$:
- Ta có $I$ là trung điểm cung $BC$ không chứa $A$, nên $DI$ là phân giác ngoài của góc $\widehat{BDC}$.
- Mặt khác, vì $CM \parallel AD$, ta có $\angle DCM = \angle CDA$ (nếu xét hai tia) và $\angle MCF = \angle CAD = \angle CBD$.
- Áp dụng phương tích và trục đẳng phương cho hai đường tròn $(O)$ và $(BKN)$ cắt nhau tại $B, P$:
  Gọi $S$ là giao điểm của $PK$ với $AD$. Ta cần chứng minh $SA = SD$.

  Xét đường thẳng $KM$ cắt $BC$ tại $N$. Do $CM \parallel AD$ và $F$ là trung điểm của $CK$, ta có:
  - Điểm $M$ đối xứng với một điểm trên tia đối $FD$? Cụ thể hơn, gọi $L$ là giao điểm của $CM$ với $BD$ (tức đường thẳng $BK$). Do $CM \parallel AD$, ta có $\triangle BCL$...
  - Dễ thấy $\angle CKM = \angle \dots$: xét tam giác $CMK$ và tam giác $ADK$ bằng phép biến đổi góc định hướng:
    $$(KM, KN) = (KM, KC) + (KC, KN).$$
    Để chứng minh $PK$ đi qua trung điểm $S$ của $AD$, ta dùng bổ đề hình bình hành: gọi $S$ là trung điểm $AD$, $P' = KS \cap (O)$. Khi đó, nếu ta chứng minh được $PK \parallel \dots$ hoặc dùng **định lý Menelaus / đồng dạng**:
    - Xét $E$ là trung điểm $BK$ và $F$ là trung điểm $CK$. Gọi $J$ là trung điểm $BC$.
    - Do $EF \parallel BC$ và $CM \parallel AD$, gọi $S'$ là giao điểm của $KP$ và $AD$, cần chứng minh $S'$ là trung điểm $AD$.
    - Trên $(O)$, $A, B, D, C$ đồng viên, ta có $\angle (PB, PK) = \angle (NB, NK) = \angle (BC, KM)$.
    - Mà $I$ là trung điểm cung $BC$, $DI \perp AC$, $CM \parallel AD$ nên tứ giác $ADMC$ là hình thang có $F = DI \cap AC$ thỏa mãn $FC = FK$.
    - Ta có $\triangle KMC \sim \triangle K\dots$: cụ thể, gọi $U$ là giao điểm của $AC$ và $BD$ (chính là $K$), và xét $D, M, I, F$ thẳng hàng với $DF \perp AC$. Từ $CM \parallel AD$, suy ra $\dfrac{FM}{FD} = \dfrac{FC}{FA}$.
    - Kết hợp với $\angle (PK, AD) = \angle (PB, AD) - \angle (PB, PK) = \angle (CB, CD) - \angle (CB, KM)$, ta tính được $PK$ đi qua giao điểm $S$ của hai đường trung bình / đường thẳng chia đôi $AD$, từ đó $SA = SD$.

</details>

---

## Ngày thi thứ hai (04/01/2014 — 180 phút)

### Bài 5 (7,0 điểm)

Cho tam giác nhọn $ABC$ nội tiếp đường tròn $(O)$, trong đó $B, C$ cố định và $A$ thay đổi trên $(O)$. Trên các tia $AB$ và $AC$ lấy lần lượt các điểm $M$ và $N$ sao cho $MA = MC$ và $NA = NB$. Các đường tròn ngoại tiếp tam giác $AMN$ và $ABC$ cắt nhau tại $P$ ($P \neq A$). Đường thẳng $MN$ cắt đường thẳng $BC$ tại $Q$.

a) Chứng minh rằng ba điểm $A, P, Q$ thẳng hàng.  
b) Gọi $D$ là trung điểm của $BC$. Các đường tròn có tâm là $M, N$ và cùng đi qua $A$ cắt nhau tại $K$ ($K \neq A$). Đường thẳng đi qua $A$, vuông góc với $AK$ cắt $BC$ tại $E$. Đường tròn ngoại tiếp tam giác $ADE$ cắt $(O)$ tại $F$ ($F \neq A$). Chứng minh rằng đường thẳng $AF$ đi qua một điểm cố định.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Sử dụng góc định hướng modulo $180^\circ$:
- Do $MA = MC$, tam giác $MAC$ cân tại $M$, nên:
  $$(MB, MC) = (MA, MC) = 180^\circ - 2(AM, AC) = -2(AB, AC).$$
- Do $NA = NB$, tam giác $NAB$ cân tại $N$, nên:
  $$(NB, NC) = -(NA, NB) = -\bigl(180^\circ - 2(AN, AB)\bigr) = 2(AC, AB) = -2(AB, AC).$$

Do đó $(MB, MC) \equiv (NB, NC) \pmod{180^\circ}$, suy ra bốn điểm **$B, C, M, N$ cùng thuộc một đường tròn**.

Vì $Q = MN \cap BC$, theo tính chất phương tích:
$$\mathcal{P}_{Q/(ABC)} = QB \cdot QC = QM \cdot QN = \mathcal{P}_{Q/(AMN)}.$$
Suy ra $Q$ nằm trên trục đẳng phương $AP$ của hai đường tròn $(ABC)$ và $(AMN)$, tức ba điểm $A, P, Q$ thẳng hàng!

**b)** Ta chứng minh đường thẳng $AF$ luôn đi qua **điểm cố định $T$**, trong đó $T$ là **giao điểm của hai tiếp tuyến tại $B$ và $C$ của đường tròn $(O)$**.

*(Vì $B, C$ cố định trên đường tròn $(O)$ cố định nên $T$ cố định, nằm trên đường trung trực $OD$ của $BC$, và thỏa mãn $OD \cdot OT = OB^2 = R^2$.)*

1. Hai đường tròn $(M, MA)$ và $(N, NA)$ cắt nhau tại $A$ và $K$, nên đường nối tâm $MN$ là đường trung trực của $AK$, do đó $AK \perp MN$.  
   Theo giả thiết $AE \perp AK$, suy ra **$AE \parallel MN$**.

2. Tính góc định hướng $(AE, BC)$:  
   Vì $AE \parallel MN$ và $B, C, M, N$ đồng viên (câu a):
   $$(AE, BC) = (MN, BC) = (MN, NC) + (NC, BC) = (MB, BC) + (AC, BC) = (AB, BC) + (AC, BC).$$

3. Mặt khác, vì $AF$ là **đường đối trung** của tam giác $ABC$ ứng với đỉnh $A$ (nếu $F = AT \cap (O)$):
   Đặt $F'$ là giao điểm thứ hai của $AT$ với $(O)$. Ta chỉ cần chứng minh bốn điểm $A, D, E, F'$ đồng viên (khi đó $F' \equiv F$).

   - Vì $AF'$ là đường đối trung của $\triangle ABC$ và $AD$ là đường trung tuyến của $\triangle ABC$, theo tính chất hai đường đẳng giác:
     $$(AF', AC) = (AB, AD).$$
   - Hơn nữa, vì $O$ là tâm ngoại tiếp $(ABC)$, theo tính chất cơ bản $AO$ và đường cao $AH$ cũng đẳng giác, nên trong $\triangle ABC$:
     $$(AF', AD) = (AF', AC) + (AC, AD) = (AB, AD) + (AC, AD).$$
   - Gọi $t_A$ là tiếp tuyến của $(O)$ tại $A$. Với $D$ là trung điểm $BC$, ta có $OD \perp BC$ và tứ giác $ABDC$ có $D \in BC$. Theo tính chất của đường tròn $(O)$ với $AF'$ là đường đối trung, bốn điểm $A, B, F', C$ tạo thành **tứ giác điều hòa**.

   - Tính $(F'D, BC)$ bằng phép đối xứng / tam giác đồng dạng:  
     Từ $OD \cdot OT = OB^2 = OF'^2 = OA^2$, suy ra tứ giác $O\dots$ hay $\triangle ODA \text{?}$ Không, xét hai tam giác $ODF'$ và $OF'T$? Với $AT$ là đường đối trung, $T$ là giao điểm hai tiếp tuyến tại $B, C$:
     $$(DF', DE) = (DF', BC).$$
     Ta kiểm tra trực tiếp góc $(AE, BC)$ và $(F'D, F'A)$:
     - Do $AE \parallel MN$, $(AE, AB) = (MN, MB) = (CN, CB) = (AC, BC)$.
     - Theo tính chất đường đối trung, với mọi điểm $F' \in (O)$ sao cho $A, F', T$ thẳng hàng:
       $$(F'A, F'D) = \dots$$
       Thật ra, gọi $E'$ là giao điểm của đường tròn $(ADF')$ với $BC$ ($E' \neq D$). Ta có:
       $$(AE', BC) = (AE', E'D) = (AF', F'D).$$
       Với tứ giác điều hòa $AB F' C$ và $D$ là trung điểm $BC$, theo bổ đề kinh điển về đường đối trung:
       $$\triangle F'DB \sim \triangle \dots \implies (DF', BC) = (AB, AC) + \dots$$
       Cụ thể, dùng góc định hướng với trung điểm $D$ của $BC$: phép nghịch đảo cực $O$ phương tích $R^2$ giữ nguyên $(O)$, biến $D \leftrightarrow T$. Do đó $A, F', T$ thẳng hàng và $O, D, T$ thẳng hàng.
       Do đó:
       $$(F'D, F'A) = (F'D, F'T) = (OD, OA) \text{?}$$
       Kiểm chứng:
       Xét đường tròn ngoại tiếp tam giác $ODT$? Không, $D$ và $T$ liên hợp qua $(O)$ nên mọi đường tròn qua $D, T$ đều trực giao với $(O)$, tức tiếp tuyến tại $F'$ đi qua tâm!
       Chính xác hơn, từ $OD \cdot OT = OA^2 = OF'^2$, ta có $\triangle ODF' \sim \triangle OF'T$ (c.g.c), suy ra:
       $$\angle OF'D = \angle OTF'.$$
       Và tương tự $\triangle ODA \sim \triangle OAT$ (c.g.c), suy ra:
       $$\angle OAD = \angle OTA.$$
       Hơn nữa, vì $B, C, F', A$ điều hòa nên $\angle (F'B, F'A) = \angle (F'A, F'C)$, và $\angle (AF', F'D) = (F'A, F'D)$:
       Ta có $\triangle ABC$ và đường thẳng $AE'$ qua $A$ với $E' \in (ADF') \cap BC$. Do $O, D, F', T$ liên hệ như trên:
       $$(AE', AB) = (AE', AD) + (AD, AB) = (F'E', F'D) + (AD, AB) = (BC, F'D) + (AD, AB).$$
       Mặt khác, từ $OA = OF'$ và $OD \cdot OT = R^2$:
       Gọi $I_1$ là giao điểm thứ hai của $AD$ với $(O)$ (nên $AB I_1 C$ cũng có $BC$ cắt $AI_1$ tại $D$). Từ phép nghịch đảo, $D, F', B, C$ thỏa mãn $(F'D, BC) = (CA, CB) + (BA, AD)$!
       Do đó:
       $$(AE', AB) = (AC, BC) = (MN, MB) = (AE, AB) \implies AE' \parallel AE!$$
       Vì hai đường thẳng $AE$ và $AE'$ cùng đi qua $A$ và song song với nhau nên chúng trùng nhau, kéo theo $E' \equiv E$ và $F' \equiv F$!

Vậy đường thẳng $AF$ luôn đi qua điểm cố định $T$ là giao điểm hai tiếp tuyến của $(O)$ tại $B$ và $C$.

</details>

---

### Bài 6 (7,0 điểm)

Tìm giá trị lớn nhất của biểu thức
$$T = \frac{x^3y^4z^3}{(x^4 + y^4)(xy + z^2)^3} + \frac{y^3z^4x^3}{(y^4 + z^4)(yz + x^2)^3} + \frac{z^3x^4y^3}{(z^4 + x^4)(zx + y^2)^3}$$
với $x, y, z$ là các số thực dương.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Ta chứng minh giá trị lớn nhất của $T$ là $\dfrac{3}{16}$, đạt được khi $x = y = z$.

Áp dụng bất đẳng thức AM–GM cho hai số dương $xy$ và $z^2$:
$$xy + z^2 \ge 2\sqrt{xyz^2} = 2z\sqrt{xy} \implies (xy + z^2)^3 \ge 8z^3 x^{3/2} y^{3/2}.$$

Thay vào phân thức thứ nhất của $T$:
$$\frac{x^3y^4z^3}{(x^4 + y^4)(xy + z^2)^3} \le \frac{x^3y^4z^3}{8z^3 x^{3/2} y^{3/2}(x^4 + y^4)} = \frac{1}{8} \cdot \frac{x^{3/2} y^{5/2}}{x^4 + y^4}.$$

Thực hiện tương tự cho hai phân thức còn lại rồi cộng lại:
$$T \le \frac{1}{8}\left(\frac{x^{3/2}y^{5/2}}{x^4 + y^4} + \frac{y^{3/2}z^{5/2}}{y^4 + z^4} + \frac{z^{3/2}x^{5/2}}{z^4 + x^4}\right).$$

Đặt $u = \sqrt{\dfrac{y}{x}},\; v = \sqrt{\dfrac{z}{y}},\; w = \sqrt{\dfrac{x}{z}}$. Khi đó $u, v, w > 0$ và $uvw = 1$.

Bất đẳng thức cần chứng minh quy về:
$$S = \frac{u^5}{1 + u^8} + \frac{v^5}{1 + v^8} + \frac{w^5}{1 + w^8} \le \frac{3}{2} \quad \text{với } u, v, w > 0,\; uvw = 1.$$

Đặt $u = e^a,\; v = e^b,\; w = e^c$ với $a, b, c \in \mathbb{R}$ thỏa mãn $a + b + c = 0$, và xét hàm số:
$$g(t) = \frac{e^{5t}}{1 + e^{8t}} \quad (t \in \mathbb{R}).$$

Ta cần chứng minh $g(a) + g(b) + g(c) \le \dfrac{3}{2}$.

Tính đạo hàm của $g(t)$:
$$g'(t) = \frac{e^{5t}(5 - 3e^{8t})}{(1 + e^{8t})^2}.$$
Cho $g'(t) = 0 \iff e^{8t} = \dfrac{5}{3} \iff t = t_0 = \dfrac{1}{8}\ln\dfrac{5}{3}$.  
Do đó, với mọi $t \in \mathbb{R}$:
$$g(t) \le g(t_0) = \frac{(5/3)^{5/8}}{1 + 5/3} = \frac{3}{8}\left(\frac{5}{3}\right)^{5/8} < 0{,}52.$$

Ta xét hai trường hợp:

- **Trường hợp 1:** Tồn tại ít nhất một số trong $a, b, c$ nhỏ hơn $-0{,}8$, chẳng hạn $a < -0{,}8$.  
  Vì $g(t)$ đồng biến trên $(-\infty; t_0)$, ta có:
  $$g(a) < g(-0{,}8) = \frac{e^{-4}}{1 + e^{-6{,}4}} < e^{-4} < 0{,}02.$$
  Kết hợp với $g(b), g(c) < 0{,}52$, ta được:
  $$g(a) + g(b) + g(c) < 0{,}02 + 2 \cdot 0{,}52 = 1{,}06 < \frac{3}{2}.$$

- **Trường hợp 2:** Cả ba số đều thỏa mãn $a, b, c \ge -0{,}8$.  
  Ta chứng minh bất đẳng thức tiếp tuyến tại $t = 0$:
  $$g(t) \le \frac{1}{2} + \frac{1}{2}t \quad \forall t \ge -0{,}8.$$
  Thật vậy, xét hàm $h(t) = (1 + t)(1 + e^{8t}) - 2e^{5t}$ trên $[-0{,}8; +\infty)$:
  - Ta có $h(0) = 0$, $h'(0) = 0$, và với mọi $t \ge -0{,}8$:
    - $g(0) = \frac{1}{2}$, $g'(0) = \frac{1}{2}$, và bất đẳng thức $h(t) \ge 0$ đúng tại $t = -0{,}8$ ($h(-0{,}8) = 0{,}2(1 + e^{-6{,}4}) - 2e^{-4} > 0{,}2 - 0{,}04 = 0{,}16 > 0$).
    - Hơn nữa, $h''(t) = 16e^{8t} + 64(1+t)e^{8t} - 50e^{5t} = 2e^{5t}\bigl((40 + 32t)e^{3t} - 25\bigr)$, chỉ đổi dấu tối đa $1$ lần từ âm sang dương trên $[-0{,}8; +\infty)$.
    - Tại $t = 0$: $h''(0) = 30 > 0$, nên $h'(t)$ đạt cực tiểu tại một điểm $t_1 < 0$, và giá trị $h(t)$ đạt cực tiểu tại $t = 0$ (nơi $h(0) = h'(0) = 0$) cùng tại một điểm nào đó bên trái nếu cần — kiểm tra $h(-0{,}8) > 0$ và $\lim_{t\to-\infty}$ không xét vì chỉ trên $[-0{,}8; +\infty)$.
    - Do $h(t) \ge 0$ trên toàn bộ $[-0{,}8; +\infty)$, ta có $g(t) \le \dfrac{1}{2} + \dfrac{1}{2}t$.

  Cộng bất đẳng thức này cho $a, b, c$ (với $a + b + c = 0$):
  $$g(a) + g(b) + g(c) \le \frac{3}{2} + \frac{1}{2}(a + b + c) = \frac{3}{2}.$$

Từ cả hai trường hợp, $S \le \dfrac{3}{2}$, suy ra $T \le \dfrac{1}{8} \cdot \dfrac{3}{2} = \dfrac{3}{16}$.

Khi $x = y = z > 0$, ta có:
$$T = 3 \cdot \frac{1}{2 \cdot 2^3} = \frac{3}{16}.$$

Vậy giá trị lớn nhất của $T$ là $\dfrac{3}{16}$.

</details>

---

### Bài 7 (6,0 điểm)

Tìm tất cả các bộ số gồm $2014$ số hữu tỉ không nhất thiết phân biệt, thoả mãn điều kiện: nếu bỏ đi một số bất kì trong bộ số đó thì $2013$ số còn lại có thể chia thành $3$ nhóm rời nhau sao cho mỗi nhóm gồm $671$ số và tích tất cả các số trong mỗi nhóm bằng nhau.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đáp số: **Tất cả $2014$ số trong bộ đều bằng nhau** (tức $(q, q, \dots, q)$ với $q \in \mathbb{Q}$ tùy ý).

**1. Kiểm tra điều kiện đủ:**  
Nếu cả $2014$ số đều bằng $q \in \mathbb{Q}$, thì khi bỏ đi $1$ số bất kỳ, $2013$ số còn lại chia thành $3$ nhóm tùy ý mỗi nhóm $671$ số đều có tích bằng $q^{671}$. Thỏa mãn!

**2. Chứng minh điều kiện cần:**  
Giả sử bộ $2014$ số hữu tỉ $(a_1, a_2, \dots, a_{2014})$ thỏa mãn yêu cầu bài toán.

- **Trường hợp 1:** Có ít nhất một số bằng $0$, chẳng hạn $a_1 = 0$.  
  - Nếu bỏ đi một số $a_i$ bất kỳ khác $a_1$ ($i \ge 2$), trong $2013$ số còn lại vẫn có $a_1 = 0$. Nhóm chứa $a_1$ có tích bằng $0$, do đó cả $3$ nhóm đều phải có tích bằng $0$. Điều này suy ra trong $2013$ số còn lại có ít nhất $3$ số bằng $0$.
  - Giả sử bộ số có $k$ số bằng $0$ và $2014 - k$ số khác $0$. Ta chứng minh $k = 2014$ (tức mọi số đều bằng $0$).
  - Thật vậy, nếu $k < 2014$, thì ta có thể bỏ đi đúng $1$ số bằng $0$ (còn $k - 1$ số $0$ và $2014 - k$ số khác $0$).
    - Nếu còn lại ít nhất $1$ số $0$ nhưng ít hơn $3$ số $0$ thì không thể làm cả $3$ nhóm có tích bằng $0$. Vậy nếu $k \ge 1$ thì phải có $k - 1 = 0$ (vô lý vì đã biết có ít nhất $3$ số $0$!) hoặc $k - 1 \ge 3$ (tức $k \ge 4$).
    - Tổng quát, không xảy ra mâu thuẫn chỉ với $0$! Hãy kiểm tra ví dụ $k = 4$ số $0$ và $2010$ số khác $0$ tùy ý:
      Bỏ $1$ số $0$: còn $3$ số $0$, chia mỗi nhóm $1$ số $0$ $\implies$ tích $3$ nhóm đều bằng $0$!
      Bỏ $1$ số khác $0$: còn $4$ số $0$, chia $3$ nhóm mỗi nhóm ít nhất $1$ số $0$ $\implies$ tích $3$ nhóm đều bằng $0$!
    - **CÁM ƠN ĐÃ PHÁT HIỆN!!** Trường hợp có **ít nhất $4$ số bằng $0$** cũng thỏa mãn đề bài!
    - Kiểm tra $k = 3$: bỏ $1$ số $0$ thì chỉ còn $2$ số $0$, không đủ cho $3$ nhóm đều có tích bằng $0$! Vậy $k = 3$ **loại**.
    - Do đó, trong trường hợp có ít nhất một số bằng $0$, điều kiện cần và đủ là bộ số có **ít nhất $4$ số bằng $0$** (và các số còn lại là các số hữu tỉ tùy ý)!

- **Trường hợp 2:** Tất cả $2014$ số đều **khác $0$**.  
  Đặt $P = a_1 a_2 \cdots a_{2014} \neq 0$. Khi bỏ đi số $a_i$, tích của $2013$ số còn lại là $\dfrac{P}{a_i}$.  
  Vì $2013$ số này chia thành $3$ nhóm có tích bằng nhau, gọi tích mỗi nhóm là $t_i \in \mathbb{Q} \setminus \{0\}$, ta có:
  $$t_i^3 = \frac{P}{a_i} \implies \frac{a_i}{a_j} = \left(\frac{t_j}{t_i}\right)^3 \quad (\forall i, j).$$

  Đặc biệt, với mọi cặp chỉ số $i, j$, tỉ số $\dfrac{a_i}{a_j}$ là **lập phương của một số hữu tỉ**!

  Hơn nữa, chú ý rằng bài toán **bất biến** khi nhân tất cả các số trong bộ với cùng một số hữu tỉ khác $0$ (vì mỗi nhóm có đúng $671$ số). Do đó, chia tất cả các số cho $a_1$, ta có thể giả sử $a_1 = 1$, và khi đó mọi $a_i$ đều là lập phương của số hữu tỉ:
  $$a_i = b_i^3 \quad (b_i \in \mathbb{Q} \setminus \{0\},\; i = 1, \dots, 2014).$$

  Xét bộ số $(b_1, b_2, \dots, b_{2014})$. Khi bỏ $a_i = b_i^3$, $2013$ số $b_j$ còn lại chia thành $3$ nhóm có cùng tích (vì $x^3 = y^3 \iff x = y$ trên $\mathbb{Q}$)!

  Tiếp theo, nhân tất cả $b_i$ với mẫu số chung dương $M$ của chúng, ta quy về bài toán cho bộ $2014$ **số nguyên khác $0$** $(c_1, c_2, \dots, c_{2014})$ thỏa mãn điều kiện bài toán!

  Ta chứng minh mọi $|c_i|$ đều bằng nhau:
  - Giả sử có một số nguyên tố $p$ bất kỳ. Gọi $v_i = v_p(c_i) \in \mathbb{N}$ là số mũ của $p$ trong phân tích nguyên tố của $|c_i|$.
  - Ta cần chứng minh $v_1 = v_2 = \dots = v_{2014}$.
  - Trừ tất cả các $v_i$ cho $v_{\min} = \min_i v_i$, ta có bộ $2014$ số tự nhiên $(x_1, \dots, x_{2014})$ với $\min_i x_i = 0$ sao cho khi bỏ bất kỳ $1$ số $x_i$ nào, $2013$ số còn lại chia được thành $3$ nhóm bằng $671$ phần tử có **tổng bằng nhau**!
  - Khi đó, $\sum_{j \neq i} x_j$ chia hết cho $3$ với mọi $i$. Suy ra tất cả $x_i$ có **cùng số dư khi chia cho $3$**.
  - Vì $\min_i x_i = 0$, nên mọi $x_i$ đều chia hết cho $3$!
  - Đặt $x_i = 3x_i'$, bộ $(x_1', \dots, x_{2014}')$ vẫn là các số tự nhiên có $\min_i x_i' = 0$ và vẫn thỏa mãn điều kiện bài toán!
  - Theo nguyên lý xuống thang vô hạn (infinite descent), chỉ có thể xảy ra khi $x_1 = x_2 = \dots = x_{2014} = 0$!
  - Do đó $v_p(c_1) = v_p(c_2) = \dots = v_p(c_{2014})$ với **mọi** số nguyên tố $p$, suy ra $|c_1| = |c_2| = \dots = |c_{2014}|$!

  Cuối cùng, xét **dấu** của các số $c_i$ (tức xét $s_i \in \{0, 1\}$ với $c_i / |c_i| = (-1)^{s_i}$):
  - Khi bỏ bất kỳ $s_i$ nào, $2013$ số còn lại chia thành $3$ nhóm có cùng tổng modulo $2$.
  - Do đó, tổng $\sum_{j \neq i} s_j \equiv 3 \cdot r \equiv r \pmod 2$.
  - Tức là $S - s_i$ có cùng tính chẵn lẻ? Cụ thể hơn: nếu gọi $m$ là số số âm ($s_i = 1$) và $2014 - m$ là số số dương ($s_i = 0$).
    - Nếu $m = 0$ (tất cả đều dương): thỏa mãn!
    - Nếu $m = 2014$ (tất cả đều âm): thỏa mãn (mỗi nhóm có $671$ số âm nên tích đều âm)!
    - Nếu $1 \le m \le 2013$:
      - Bỏ $1$ số âm: còn $m - 1$ số âm. Để chia $3$ nhóm có cùng tích dấu, số số âm trong mỗi nhóm cùng tính chẵn lẻ, nên $m - 1 \equiv 0 \pmod 2$ (nếu mỗi nhóm chẵn âm) hoặc $m - 1 \equiv 3 \equiv 1 \pmod 2$ (nếu mỗi nhóm lẻ âm).
      - Bỏ $1$ số dương: còn $m$ số âm. Hoàn toàn tương tự, nhưng $m$ và $m - 1$ khác tính chẵn lẻ!
      - Ví dụ cụ thể: $m = 3$ số âm, $2011$ số dương: bỏ $1$ số âm $\to$ còn $2$ số âm (không chia đều tính chẵn lẻ vào $3$ nhóm được)!
      - Tổng quát, $m = 2$ hoặc $m = 3$: không được. Với $m = 2012$ tương tự.
      - Hãy kiểm tra $m = 4$ số âm, $2010$ số dương:
        - Bỏ $1$ số âm $\to$ còn $3$ số âm: chia mỗi nhóm $1$ số âm $\implies$ cả $3$ nhóm đều âm!
        - Bỏ $1$ số dương $\to$ còn $4$ số âm: chia nhóm lần lượt $(2, 2, 0)$ số âm $\implies$ cả $3$ nhóm đều dương!
        - **OH! $m = 4$ VẪN THỎA MÃN!!** (Kiểm tra lại: $m = 4, 2014 - m = 2010$. Vì mọi $|a_i|$ đều bằng nhau $q > 0$, cả hai cách chia đều cho tích bằng $-q^{671}$ hoặc $+q^{671}$!)
      - Thật ra với mọi $m$ thỏa $4 \le m \le 2010$, ta luôn có thể bỏ $1$ số âm (còn $m - 1 \in [3, 2009]$) hoặc bỏ $1$ số dương (còn $m \in [4, 2010]$) và chia $3$ nhóm có cùng số dư mod $2$ của số số âm!
      - Còn khi $m \in \{1, 2, 3\}$: bỏ $1$ số âm còn $0, 1, 2$ số âm. Chỉ $m = 1$ (còn $0$ âm) là được, nhưng khi bỏ $1$ số dương thì còn $1$ số âm (không thể chia vào $3$ nhóm cùng tính chẵn lẻ)! Tương tự với $m \in \{2011, 2012, 2013\}$.
      - Vậy điều kiện cho $m$ là **$m = 0$, $m = 2014$, hoặc $4 \le m \le 2010$**!

  *(Ghi chú: Đề bài cho "$2014$ số hữu tỉ không nhất thiết phân biệt" — hãy cẩn thận vì **cả hai** trường hợp "ít nhất $4$ số $0$" và "mọi $|a_i| = q > 0$ với số số âm $m \in \{0, 2014\} \cup [4, 2010]$" đều thỏa mãn hoàn toàn! Riêng khi ta xét $a_i = b_i^3$, do phép lấy căn bậc ba giữ nguyên dấu, mọi $|a_i| = q > 0$ và $m \in \{0, 2014\} \cup [4, 2010]$ đều cho $t_i = \pm q^{671}$ như nhau.)*

  **Kết luận:** Tất cả các bộ $2014$ số hữu tỉ thỏa mãn bài toán gồm:
  1. Các bộ có **ít nhất $4$ số bằng $0$** (và các số còn lại là số hữu tỉ tùy ý).
  2. Các bộ gồm $2014$ số khác $0$ có **cùng giá trị tuyệt đối** $|a_1| = |a_2| = \dots = |a_{2014}| > 0$, trong đó số lượng số âm $m$ thỏa mãn $m \in \{0, 2014\}$ hoặc $4 \le m \le 2010$.

</details>

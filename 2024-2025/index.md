---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm học 2024–2025"
year: "2024-2025"
lang: vi
permalink: /2024-2025/
summary: "Môn Toán — Ngày 1 (25/12/2024, 180 phút, 3 câu) và Ngày 2 (26/12/2024, 180 phút, 3 câu). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (25/12/2024 — 180 phút)

### Câu 1 (7,0 điểm)

Xét đa thức $P(x) = x^4 - x^3 + x$.

a) Chứng minh rằng với mọi số dương $a$, đa thức $P(x) - a$ có duy nhất một nghiệm dương.  
b) Xét dãy số $(a_n)$ xác định bởi $a_1 = \frac{1}{3}$ và với mọi $n \ge 1$, $a_{n+1}$ là nghiệm dương duy nhất của đa thức $P(x) - a_n$. Chứng minh dãy $(a_n)$ có giới hạn hữu hạn và tìm giới hạn đó.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Đặt $Q(x) = P(x) - a$. Lấy đạo hàm: $Q'(x) = 4x^3 - 3x^2 + 1$. Với mọi $x > 0$, áp dụng bất đẳng thức AM–GM cho ba số dương $2x^3, 2x^3, \frac{1}{4}$:
$$Q'(x) = 2x^3 + 2x^3 + \frac{1}{4} - 3x^2 + \frac{3}{4} \ge 3\sqrt[3]{4x^6 \cdot \frac{1}{4}} - 3x^2 + \frac{3}{4} = \frac{3}{4} > 0.$$
Vì vậy $Q(x)$ đồng biến nghiêm ngặt trên $(0; +\infty)$. Mặt khác $Q(0) = -a < 0$ và $\lim_{x \to +\infty} Q(x) = +\infty$, nên $Q(x)$ có đúng một nghiệm dương.

**b)** Đặt $f_n(x) = P(x) - a_n$. Ta chứng minh bằng quy nạp rằng $a_n < a_{n+1} < 1$ với mọi $n \ge 1$.
Với $n = 1$, có $a_1 = \frac{1}{3} < 1$. Giả sử $0 < a_n < 1$; khi đó:
$$f_n(a_n) = a_n^4 - a_n^3 = a_n^3(a_n - 1) < 0, \qquad f_n(1) = 1 - a_n > 0.$$
Vì $f_n$ đồng biến nghiêm ngặt trên $(0; +\infty)$ và $f_n(a_{n+1}) = 0$, suy ra $a_n < a_{n+1} < 1$.

Do đó dãy $(a_n)$ tăng ngặt và bị chặn trên bởi $1$, nên tồn tại giới hạn hữu hạn $L = \lim_{n \to \infty} a_n$. Từ hệ thức $a_{n+1}^4 - a_{n+1}^3 + a_{n+1} = a_n$, chuyển qua giới hạn thu được $L^4 - L^3 = 0$. Vì $L > a_1 = \frac{1}{3}$, suy ra **$\lim_{n \to \infty} a_n = 1$**.

</details>

### Câu 2 (7,0 điểm)

Với mỗi số nguyên $n \ge 0$, đặt $u_n = (2 + \sqrt{5})^n + (2 - \sqrt{5})^n$.

a) Chứng minh $u_n$ là số nguyên dương với mọi $n \ge 0$. Khi $n$ thay đổi, số dư lớn nhất của $u_n$ khi chia cho $24$ là bao nhiêu?  
b) Tìm tất cả các cặp số nguyên dương $(a, b)$ với $a, b < 500$ sao cho với mọi $n$ lẻ ta có $u_n \equiv a^n - b^n \pmod{1111}$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Hai số $2 \pm \sqrt{5}$ là nghiệm của phương trình đặc trưng $t^2 - 4t - 1 = 0$. Vì $u_0 = 2, u_1 = 4$, theo quy nạp $u_n$ thỏa mãn hệ thức truy hồi:
$$u_{n+2} = 4u_{n+1} + u_n \qquad (\forall n \ge 0).$$
Do đó $u_n$ là số nguyên dương với mọi $n \ge 0$.

Xét dãy $(u_n \bmod 24)$:
$$2,\; 4,\; 18,\; 4,\; 10,\; 20,\; 18,\; 20,\; 2,\; 4,\; \dots$$
Dãy tuần hoàn với chu kì $8$, nên số dư lớn nhất khi chia $u_n$ cho $24$ bằng **$20$**.

**b)** Thay $n = 1$ và $n = 3$ (với $u_1 = 4, u_3 = 76$):
- $a - b \equiv 4 \pmod{1111}$. Vì $1 \le a, b < 500$, phải có $a - b = 4$.
- $a^3 - b^3 = (a - b)^3 + 3ab(a - b) = 64 + 12ab \equiv 76 \pmod{1111} \implies ab \equiv 1 \pmod{1111}$.

Thay $a = b + 4$ được $(b + 2)^2 \equiv 5 \pmod{1111}$. Phân tích $1111 = 11 \cdot 101$:
- Modulo $11$: $b + 2 \equiv \pm 4 \pmod{11}$;
- Modulo $101$: $b + 2 \equiv \pm 45 \pmod{101}$ (tức $45$ hoặc $56$).

Kết hợp điều kiện $3 \le b + 2 \le 501$ bằng định lí phần dư Trung Hoa, chỉ có đúng hai nghiệm:
$$(a, b) = (350, 346) \qquad \text{và} \qquad (a, b) = (361, 357).$$

*Kiểm chứng lại:* Chú ý $348^2 \equiv 359^2 \equiv 5 \pmod{1111}$. Với mọi $n$ lẻ:
$$u_n = 2 \sum_{2 \mid k} \binom{n}{k} 2^{n-k} 5^{k/2} \equiv 2 \sum_{2 \mid k} \binom{n}{k} 2^{n-k} 348^k = (2 + 348)^n + (2 - 348)^n = 350^n - 346^n \pmod{1111}.$$
Tương tự với $359$ thu được $u_n \equiv 361^n - 357^n \pmod{1111}$.

Vậy có đúng hai cặp thỏa mãn: **$(350, 346)$** và **$(361, 357)$**.

</details>

### Câu 3 (6,0 điểm)

Cho tam giác nhọn không cân $ABC$ nội tiếp đường tròn $(O)$, có trực tâm $H$. Đường thẳng $AH$ cắt lại $(O)$ tại $D \ne A$. Gọi $E, F$ lần lượt là trung điểm $AB, AC$. Đường thẳng qua $H$ vuông góc với $HF$ cắt $BC$ tại $K$.

a) Đường thẳng $DK$ cắt lại $(O)$ tại $Y \ne D$. Chứng minh giao điểm của $BY$ và đường trung trực đoạn $BK$ nằm trên đường tròn $(OFY)$.  
b) Đường thẳng qua $H$ vuông góc với $HE$ cắt $BC$ tại $L$; $DL$ cắt lại $(O)$ tại $Z \ne D$. Gọi $M = BZ \cap OE$, $N = CY \cap OF$, $P = BY \cap CZ$, $T = YZ \cap MN$. Chứng minh đường thẳng $d$ qua $T$ vuông góc với $OA$ đi qua trung điểm đoạn $AP$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Gọi $B_0, S$ lần lượt là điểm đối xứng của $B, H$ qua $O$. Khi đó $B_0, F, H$ thẳng hàng và $BSB_0H$ là hình bình hành nên $BS \parallel HF$. Từ đó $\widehat{SBC} = 90^\circ - \widehat{AHF} = \widehat{DHK} = \widehat{HDK} = \widehat{ABY}$, nên $BS$ và $BY$ đẳng giác đối với góc $\widehat{ABC}$.

Gọi $K' = HK \cap AB$, $B_1 = BH \cap (O)$ ($B_1 \ne B$) và $G = B_0H \cap (O)$. Do $\widehat{BGB_0} = 90^\circ$, ta có $BG \parallel KK'$. Chiếu hàng điểm điều hòa qua $B_0$:
$$B(GHKK') = B(GB_1CA) = B_0(GB_1CA) = B_0(FB_1CA) = -1,$$
nên $H$ là trung điểm $KK'$. Vậy $FH$ là trung trực $KK'$, suy ra tâm ngoại tiếp $J$ của $\triangle BKK'$ nằm trên $FH$. Mặt khác $BS$ là đường cao $\triangle BKK'$, nên $BS, BJ$ đẳng giác đối với góc $\widehat{ABC}$, kéo theo $J \in BY$ — tức $J$ là giao điểm của $BY$ với trung trực $BK$. Cuối cùng, với $Q$ là trung điểm cung $AC$ không chứa $B$, có $\widehat{YJF} = \widehat{YBS} = 2\widehat{YBQ} = \widehat{YOQ} = \widehat{YOF}$, nên $J, O, F, Y$ đồng viên.

**b)** Tương tự câu a), $CZ$ và $CS$ đẳng giác đối với $\widehat{ACB}$. Gọi $A_0, C_0$ đối xứng với $A, C$ qua $O$. Dựng tam giác $A'B'C'$ tạo bởi các tiếp tuyến của $(O)$ tại $A_0, B_0, C_0$ (cạnh $B'C'$ tiếp xúc tại $A_0$, $C'A'$ tại $B_0$, $A'B'$ tại $C_0$). Gọi $Y', Z'$ là giao điểm tiếp tuyến tại $Y, Z$ với $A'C', A'B'$.
- Dùng tính chất đối xứng qua trung trực $AC$ và hàng điểm điều hòa chứng minh được $B', B, Y$ và $C', C, Z$ thẳng hàng.
- Áp dụng định lí Pascal cho bộ $\binom{B\,B_0\,C}{C_0\,Z\,B_0}$ cho thấy $M \in B_0C_0$; tương tự $N \in B_0C_0$.
- Ta chứng minh được $Y', Z'$ lần lượt là trung điểm $A'C', A'B'$. Áp dụng định lí Pascal cho hai bộ $\binom{C_0\,Z\,B_0}{Z\,C_0\,Y}$ và $\binom{C_0\,Y\,B_0}{Z\,B_0\,Y}$, suy ra $T$ nằm trên đường trung bình $Y'Z' \parallel B'C' \perp OA$, tức đường thẳng $d$ trùng với $Y'Z'$.
- Phép vị tự tâm trọng tâm $G_0$ của $\triangle A'B'C'$ tỉ số $-2$ biến $X'Y'Z' \mapsto A'B'C'$ và biến $O$ thành $P$, từ đó suy ra $d$ đi qua trung điểm của $AP$.

</details>

---

## Ngày thi thứ hai (26/12/2024 — 180 phút)

### Câu 4 (7,0 điểm)

Cho tam giác nhọn không cân $ABC$ có các đường cao $AD, BE, CF$, trực tâm $H$, tâm ngoại tiếp $O$, tâm nội tiếp $I$. Gọi $M, N, P$ lần lượt là trung điểm $BC, CA, AB$, và $X = AI \cap NP$, $Y = BI \cap PM$, $Z = CI \cap MN$.

a) Chứng minh ba đường tròn $(AXD)$, $(BYE)$, $(CZF)$ có hai điểm chung nằm trên đường thẳng $OH$.  
b) Các đường thẳng $XP, YM, ZN$ lần lượt cắt lại $(AXD), (BYE), (CZF)$ tại $X', Y', Z'$ (khác $X, Y, Z$). Gọi $J$ là điểm đối xứng của $I$ qua $O$. Chứng minh $X', Y', Z'$ cùng nằm trên một đường thẳng vuông góc với $HJ$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Vì $AH$ và $AO$ đẳng giác trong góc $\widehat{BAC}$, ta có $\widehat{OAX} = \widehat{HAX} = \widehat{ADX}$ (do $NP \parallel BC$ và $A, D$ đối xứng qua $NP$). Do đó $OA$ tiếp xúc với đường tròn $(AXD)$, kéo theo $\mathcal{P}_{O/(AXD)} = OA^2 = R^2$. Tương tự $\mathcal{P}_{O/(BYE)} = \mathcal{P}_{O/(CZF)} = R^2$.

Mặt khác, $\mathcal{P}_{H/(AXD)} = \overline{HA}\cdot\overline{HD} = \overline{HB}\cdot\overline{HE} = \overline{HC}\cdot\overline{HF} < 0$. Do đó $O$ và $H$ cùng nằm trên trục đẳng phương chung của cả ba đường tròn; vì phương tích tại $H$ âm nên ba đường tròn cắt nhau tại hai điểm phân biệt trên đường thẳng $OH$.

**b)** Vì $A$ và $D$ đối xứng qua $XX'$, đoạn $XX'$ là đường kính của $(AXD)$, nên $AX' \perp AX$, tức $AX'$ là phân giác ngoài góc $\widehat{BAC}$. Gọi $A', B', C'$ lần lượt là tâm bàng tiếp các góc $A, B, C$ của $\triangle ABC$; khi đó $I$ là trực tâm, $O$ là tâm đường tròn Euler và $J$ là tâm ngoại tiếp của $\triangle A'B'C'$.

Gọi $D' = AX' \cap BC$, $E' = BY' \cap CA$, $F' = CZ' \cap AB$. Khi đó $X', Y', Z'$ là tâm các đường tròn đường kính $AD', BE', CF'$. Hơn nữa $(AD'B'C') = B(ACB'C') = -1$, nên đường kính $AD'$ chia điều hòa đường tròn $(A'B'C')$, kéo theo $\mathcal{P}_{J/(AD')} = R'^2$. Tương tự với $(BE'), (CF')$. Đồng thời $\mathcal{P}_{H/(AD')} = \overline{HA}\cdot\overline{HD}$ giống nhau cho cả ba đường tròn.

Suy ra $HJ$ là trục đẳng phương chung của $(AD'), (BE'), (CF')$, nên ba tâm $X', Y', Z'$ thẳng hàng trên một đường thẳng vuông góc với $HJ$.

</details>

### Câu 5 (7,0 điểm)

Trên bảng ô vuông $3k \times 3k$ ($k \in \mathbb{Z}^+$), đặt $4k$ viên bi (mỗi ô tối đa $1$ viên) sao cho:
- mỗi hàng và mỗi cột có ít nhất một viên bi;
- mỗi viên bi nằm cùng hàng hoặc cùng cột với ít nhất một viên bi khác.

a) Với $k = 1$, có bao nhiêu cách đặt $4$ viên bi thỏa mãn?  
b) Với $k \ge 1$ tổng quát, tìm số tự nhiên $N$ lớn nhất sao cho với mọi cách đánh dấu $N$ ô phân biệt trên bảng, luôn tồn tại một cách đặt $4k$ viên bi thỏa mãn mà không rơi vào ô nào đã đánh dấu.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Với bảng $3 \times 3$ và $4$ viên bi, để mỗi hàng và mỗi cột đều có ít nhất $1$ bi thì phải có đúng một cột $A$ chứa $2$ bi (hai cột còn lại chứa $1$ bi) và đúng một hàng $B$ chứa $2$ bi (hai hàng còn lại chứa $1$ bi). Xét ô giao $X = A \cap B$: nếu $X$ có bi thì $2$ bi ở hai hàng/cột còn lại không cùng hàng hay cột với bi nào khác (vi phạm điều kiện thứ hai). Do đó $X$ phải trống, và $4$ viên bi được xác định duy nhất bởi ô trống $X$: đặt $2$ bi vào hai ô còn lại của cột $A$ và $2$ bi vào hai ô còn lại của hàng $B$ (gọi là cấu hình $(*)$).

Có $9$ cách chọn ô $X$, nên có tất cả **$9$ cách đặt**.

**b)** Rõ ràng $N \le 3k - 1$, vì nếu đánh dấu toàn bộ $3k$ ô của một hàng thì không thể đặt bi vào hàng đó.

Ta chứng minh bằng quy nạp rằng $N = 3k - 1$ luôn thỏa mãn (chú ý bài toán bất biến khi hoán vị hàng và hoán vị cột):
- **Cơ sở ($k = 1$):** Với $2$ ô bất kỳ được đánh dấu trong bảng $3 \times 3$, do các ô trắng (không chứa bi) trong cấu hình $(*)$ chứa đủ cả ba loại cặp ô (cùng hàng, cùng cột, khác hàng và cột), luôn có thể hoán vị hàng/cột để $2$ ô đánh dấu rơi vào vùng ô trắng của $(*)$.
- **Bước quy nạp ($k \ge 2$):** Có $3k - 1$ ô đánh dấu trên bảng $3k \times 3k$, nên tồn tại ít nhất một hàng trống và một cột trống (giả sử hàng $1$ và cột $1$).
  - *Trường hợp 1:* Có một hàng (hoặc cột) chứa ít nhất $2$ ô đánh dấu. Khi đó chọn hai hàng có tổng số ô đánh dấu $\ge 3$ (giả sử hàng $2, 3$ có ô $(2, 2)$ và $(3, 2)$ bị đánh dấu). Đặt $4$ viên bi theo cấu hình $(*)$ ở các ô $(2, 1), (3, 1), (1, 2), (1, 3)$, rồi áp dụng giả thiết quy nạp cho bảng con $(3k - 3) \times (3k - 3)$ còn lại (chứa tối đa $3k - 4$ ô đánh dấu).
  - *Trường hợp 2:* Mỗi hàng và mỗi cột trong $3k - 1$ hàng/cột còn lại chứa đúng $1$ ô đánh dấu. Hoán vị hàng/cột đưa toàn bộ các ô đánh dấu về đường chéo chính, rồi đặt $k$ khối vuông $3 \times 3$ theo cấu hình $(*)$ dọc đường chéo chính (đường chéo chính của $(*)$ hoàn toàn trống!).

Vậy giá trị lớn nhất là **$N = 3k - 1$**.

</details>

### Câu 6 (6,0 điểm)

Cho $a, b, c$ là các số thực không âm thỏa mãn $a + b + c = 3$. Chứng minh rằng:
$$\sqrt{3a^3 + 4bc + b + c} + \sqrt{3b^3 + 4ca + c + a} + \sqrt{3c^3 + 4ab + a + b} \ge 9.$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Kí hiệu $\sum$ là tổng hoán vị theo ba biến $a, b, c$. Áp dụng bất đẳng thức Cauchy–Schwarz:
$$(3a^3 + 4bc + b + c)(3a + 4bc + b + c) \ge (3a^2 + 4bc + b + c)^2,$$
nên ta chỉ cần chứng minh:
$$S = \sum \frac{3a^2 + 4bc + b + c}{\sqrt{3a + 4bc + b + c}} \ge 9.$$
Áp dụng bất đẳng thức Hölder:
$$S^2 \sum (3a^2 + 4bc + b + c)(3a + 4bc + b + c) \ge \left(\sum (3a^2 + 4bc + b + c)\right)^3.$$
Đặt $p = a + b + c = 3$, $q = ab + bc + ca$, $r = abc$. Ta có $\sum (3a^2 + 4bc + b + c) = 33 - 2q$, và vế trái thu gọn thành:
$$81(261 + 16q^2 - 44q - 30r) \le (33 - 2q)^3.$$
Áp dụng bất đẳng thức Schur bậc ba $p^3 + 9r \ge 4pq \iff 90 - 40q \ge -30r$, ta đưa về bất đẳng thức một biến $q$:
$$81(351 + 16q^2 - 84q) \le (33 - 2q)^3.$$
Đặt $x = 6 - 2q$. Do $0 \le q \le 3$, ta có $x \in [0; 6]$. Bất đẳng thức trở thành:
$$81(243 - 6x + 4x^2) \le (27 + x)^3 \iff x(x^2 - 243x + 2673) \ge 0.$$
Với mọi $x \in [0; 6]$, ta có $243x \le 1458 < 2673$, nên $x^2 - 243x + 2673 > 0$. Bất đẳng thức đúng, dấu bằng xảy ra khi $a = b = c = 1$ (tức $x = 0$).

</details>

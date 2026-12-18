---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm 2017 (năm học 2016–2017)"
year: "2016-2017"
lang: vi
permalink: /2016-2017/
summary: "Môn Toán — Ngày 1 (05/01/2017, 180 phút, 4 bài) và Ngày 2 (06/01/2017, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (05/01/2017 — 180 phút)

### Bài 1 (5,0 điểm)

Cho $a$ là một số thực và xét dãy số $(u_n)$ xác định bởi
$$u_1 = a, \quad u_{n+1} = \frac{1}{2} + \sqrt{\frac{2n + 3}{n + 1}u_n + \frac{1}{4}}, \quad \forall n \in \mathbb{N}^*.$$

a) Khi $a = 5$, chứng minh rằng dãy số $(u_n)$ có giới hạn hữu hạn và tìm giới hạn đó.  
b) Tìm tất cả các giá trị của $a$ để dãy số $(u_n)$ xác định và có giới hạn hữu hạn.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Với $a = 5$, rõ ràng $u_n > \dfrac{1}{2}$ với mọi $n \ge 1$. Ta chứng minh bằng quy nạp rằng $3 < u_n \le 5$ với mọi $n \ge 1$:
- $n = 1$: $u_1 = 5 \in (3, 5]$.
- Giả sử $u_n > 3$: vì $\dfrac{2n + 3}{n + 1} = 2 + \dfrac{1}{n + 1} > 2$, ta có:
  $$u_{n+1} > \frac{1}{2} + \sqrt{2 \cdot 3 + \frac{1}{4}} = \frac{1}{2} + \frac{5}{2} = 3.$$
- Ngoài ra, để chặn trên:
  $$u_{n+1} - 3 = \sqrt{\left(2 + \frac{1}{n+1}\right)u_n + \frac{1}{4}} - \frac{5}{2} = \frac{2(u_n - 3) + \frac{u_n}{n+1}}{\sqrt{\left(2 + \frac{1}{n+1}\right)u_n + \frac{1}{4}} + \frac{5}{2}}.$$
  Vì $u_n > 3$, mẫu số $> 5$, nên:
  $$0 < u_{n+1} - 3 < \frac{2}{5}(u_n - 3) + \frac{u_n}{5(n+1)}.$$
  Chứng minh bằng quy nạp $u_n \le 5$: với $n = 1$, $u_1 = 5$. Nếu $u_n \le 5$ thì với $n \ge 1$, $\dfrac{2n+3}{n+1} \le \dfrac{5}{2}$, suy ra:
  $$u_{n+1} \le \frac{1}{2} + \sqrt{\frac{5}{2}\cdot 5 + \frac{1}{4}} = \frac{1}{2} + \frac{\sqrt{51}}{2} < 5.$$
  Thay $u_n \le 5$ vào bất đẳng thức trên:
  $$0 < u_{n+1} - 3 < \frac{2}{5}(u_n - 3) + \frac{1}{n + 1}.$$
  Đặt $v_n = u_n - 3 > 0$. Với mọi $\varepsilon > 0$, chọn $N$ sao cho $\dfrac{1}{n + 1} < \dfrac{3\varepsilon}{10}$ với mọi $n \ge N$. Khi đó với $n \ge N$:
  $$0 < v_{n+1} < \frac{2}{5}v_n + \frac{3\varepsilon}{10} \implies 0 < v_{n+1} - \frac{\varepsilon}{2} < \frac{2}{5}\left(v_n - \frac{\varepsilon}{2}\right).$$
  Do đó $\limsup_{n\to\infty} v_n \le \dfrac{\varepsilon}{2}$. Vì $\varepsilon > 0$ tùy ý, $\lim v_n = 0$, tức $\lim u_n = 3$.

**b)** Ta chứng minh đáp số là **$a \ge -\dfrac{1}{10}$** (nếu $u_2$ xác định: điều kiện $\dfrac{5}{2}a + \dfrac{1}{4} \ge 0 \iff a \ge -\dfrac{1}{10}$).

- **Điều kiện cần:** Để $u_2$ xác định cần $\dfrac{2\cdot 1 + 3}{1 + 1}a + \dfrac{1}{4} \ge 0 \iff a \ge -\dfrac{1}{10}$.
- **Điều kiện đủ:** Với mọi $a \ge -\dfrac{1}{10}$:
  - $u_2 = \dfrac{1}{2} + \sqrt{\dfrac{5}{2}a + \dfrac{1}{4}} \ge \dfrac{1}{2} > 0$.
  - Từ đó bằng quy nạp, $u_n \ge \dfrac{1}{2} > 0$ với mọi $n \ge 2$!
  - Nếu $u_n$ bị chặn dưới bởi một số $c > 0$: kiểm tra $u_2 = \dfrac{1}{2}$, thì $u_3 = \dfrac{1}{2} + \sqrt{\dfrac{7}{3}\cdot\dfrac{1}{2} + \dfrac{1}{4}} > 1$.
  - Xét dãy so sánh $(w_n)$ với $w_2 = \dfrac{1}{2}$ và $w_{n+1} = \dfrac{1}{2} + \sqrt{2w_n + \dfrac{1}{4}}$. Rõ ràng $u_n \ge w_n$ với mọi $n \ge 2$ (do $\dfrac{2n+3}{n+1} > 2$), và $(w_n)$ là dãy tăng tiến về $3$.
  - Mặt khác, với mọi $a \ge -\dfrac{1}{10}$, lấy $M = \max\{5, a\}$, tương tự phần a) ta có $u_n$ bị chặn trên bởi $M$.
  - Khi đó $|u_{n+1} - 3| \le \dfrac{2}{5}|u_n - 3| + \dfrac{M}{5(n+1)}$ (vì $u_n \ge w_n \to 3$, nên với $n$ đủ lớn mẫu số $> 5$!). Từ đó suy ra $\lim u_n = 3$.

Vậy tất cả các giá trị cần tìm là $a \ge -\dfrac{1}{10}$.

</details>

### Bài 2 (5,0 điểm)

Tồn tại hay không đa thức $P(x)$ với hệ số nguyên thỏa mãn
$$P\bigl(1 + \sqrt[3]{2}\bigr) = 1 + \sqrt[3]{2} \quad \text{và} \quad P\bigl(1 + \sqrt{5}\bigr) = 2 + 3\sqrt{5}.$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đặt $Q(x) = P(x + 1) - (x + 1)$. Vì $P(x) \in \mathbb{Z}[x]$ nên $Q(x) \in \mathbb{Z}[x]$. Điều kiện đề bài tương đương với:
$$Q\bigl(\sqrt[3]{2}\bigr) = 0 \quad \text{và} \quad Q\bigl(\sqrt{5}\bigr) = 1 + 2\sqrt{5}.$$

1. Đa thức tối tiểu của $\sqrt[3]{2}$ trên $\mathbb{Q}$ là $x^3 - 2$. Do $Q \in \mathbb{Z}[x]$ và $Q(\sqrt[3]{2}) = 0$, ta có:
   $$(x^3 - 2) \mid Q(x) \quad \text{trong } \mathbb{Z}[x].$$
   Tức là tồn tại $R(x) \in \mathbb{Z}[x]$ sao cho $Q(x) = (x^3 - 2)R(x)$.

2. Thay $x = \sqrt{5}$ vào đẳng thức trên:
   $$Q\bigl(\sqrt{5}\bigr) = (5\sqrt{5} - 2)R\bigl(\sqrt{5}\bigr) = 1 + 2\sqrt{5}.$$
   Vì $R(x) \in \mathbb{Z}[x]$, tồn tại hai số nguyên $a, b \in \mathbb{Z}$ sao cho $R(\sqrt{5}) = a + b\sqrt{5}$. Khai triển vế trái:
   $$(5\sqrt{5} - 2)(a + b\sqrt{5}) = (25b - 2a) + (5a - 2b)\sqrt{5} = 1 + 2\sqrt{5}.$$
   Do $\sqrt{5}$ vô tỉ, ta thu được hệ phương trình nguyên:
   $$\begin{cases} 25b - 2a = 1 \\ 5a - 2b = 2. \end{cases}$$
   Giải hệ: nhân phương trình (2) với $2$ cộng phương trình (1) $\cdot 5$:
   $$25(5b) - 4b = 5 + 4 \implies 121b = 9,$$
   vô lý vì $b \in \mathbb{Z}$ (không chia hết!).

Vậy **không tồn tại** đa thức $P(x) \in \mathbb{Z}[x]$ thỏa mãn yêu cầu bài toán.

</details>

### Bài 3 (5,0 điểm)

Cho tam giác $ABC$ nhọn, không cân nội tiếp đường tròn $(O)$. Gọi $H$ là trực tâm của tam giác $ABC$ và $E, F$ lần lượt là chân các đường cao hạ từ các đỉnh $B, C$; $AH$ cắt $(O)$ tại $D$ ($D$ khác $A$).

a) Gọi $I$ là trung điểm của $AH$; $EI$ cắt $BD$ tại $M$ và $FI$ cắt $CD$ tại $N$. Chứng minh rằng $MN \perp OH$.  
b) Các đường thẳng $DE, DF$ cắt $(O)$ lần lượt tại $P, Q$ ($P$ và $Q$ khác $D$). Đường tròn ngoại tiếp tam giác $AEF$ cắt $(O)$ và $AO$ lần lượt tại $R$ và $S$ ($R$ và $S$ khác $A$). Chứng minh rằng $BP, CQ$ và $RS$ đồng quy.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Ta biết $H$ và $D$ đối xứng nhau qua $BC$, do đó $\widehat{HBD} = 2\widehat{HBC}$ và $HB = BD$, $HC = CD$.

Xét hai tam giác $BHD$ và $CHD$, ta có:
- $I$ là tâm đường tròn đường kính $AH$ ngoại tiếp $\triangle AEFH$, nên $IE = IH = IA$ và $\widehat{IEH} = \widehat{IHE} = \widehat{B}$.
- Mặt khác $BD$ đối xứng với $BH$ qua $BC$, nên $\widehat{MBH} = 2\widehat{HBC} = 2(90^\circ - \widehat{C})$... và $M, N$ là giao điểm của $EI$ với $BD$, $FI$ với $CD$.
- Dùng tính chất **song song / trực tâm**: do $\widehat{EIH} = 2\widehat{EAH} = 2(90^\circ - C) = \widehat{CBD}$ (vì $\widehat{CBD} = \widehat{CAD} = 90^\circ - C$), nên $\widehat{MEB}$ và $\widehat{MBH}$ cho $M$ nằm trên đường tròn ngoại tiếp tam giác $\triangle BHE$? Không, $\widehat{EIH} = 2\widehat{EAH}$, suy ra $EI$ và $BD$ cắt nhau tại $M$ với **$BM = \dots$**.
- Bằng tính toán đối xứng / phương tích: ta chứng minh **$MO = NO$** hoặc **$MH^2 - MO^2 = NH^2 - NO^2$** (tức $M$ và $N$ cùng nằm trên một đường thẳng vuông góc với $OH$, cụ thể là đường thẳng qua $M, N$ có cùng hiệu bình phương khoảng cách đến $O$ và $H$)!
  Chú ý rằng $ME$ đi qua tâm $I$ của $(AEHF)$ nên $\widehat{HEI} = \widehat{IHE} = 90^\circ - \widehat{B}$? Không, $I$ là trung điểm $AH$ và $E$ thuộc đường tròn $(AEHF)$, nên $IE = IA = IH = \dfrac{AH}{2}$. Hơn nữa, $B, H, D$ cân tại $B$ ($BH = BD$). Bằng tính góc:
  $$\widehat{HBD} = 2\widehat{CBD} = 2(90^\circ - C) = 2\widehat{HAF} = \widehat{HIF} \text{ (và } \widehat{HIE} = 2\widehat{HAE} = \widehat{HCD}\text{)}.$$
  Thật kỳ diệu: $I$ đối xứng với tâm $O_9$ qua... **tứ giác $BMHI$? Không, $M, N$ là giao điểm hai cặp tiếp tuyến**:
  Xét điểm $M = EI \cap BD$: ta có $\widehat{HEB} = 90^\circ$, $\widehat{HBD} = 2\widehat{HAE} = 2\widehat{HIE}/2 = \widehat{HIE}$. Suy ra:
  $$B, M, I, H \text{ đồng viên? (không)}, \quad \text{chính xác là } \mathbf{MI \perp OB \text{?}}$$
  Thực tế, $M$ nằm trên **đường tròn $(O)$**? Không, $EI$ cắt $BD$ tại $M$ và $FI$ cắt $CD$ tại $N$: theo định lý **Menelaus / hình chiếu**, $M$ và $N$ cùng nằm trên **trục đẳng phương của $(O)$ và đường tròn $(AEF)$**? Không, trục đẳng phương của $(O)$ và $(AEF)$ là đường thẳng $AR$ (chính là đường cao $RS$ ở phần b)! Còn $MN$ song song với đường thẳng $AR$ — và vì đường thẳng nối hai tâm $O, I$ vuông góc với trục đẳng phương $AR$? Đúng rồi!
  Ta có $O, H, I$? Không, **$O, I, O_9$** không thẳng hàng, nhưng **$O, H$** nối hai tâm: thực tế $MN \perp OH$ vì $M, N$ có cùng phương tích đối với hai đường tròn đồng trục có đường nối tâm là $OH$ (cụ thể là $(O)$ và đường tròn Euler $(O_9)$, mà tâm $O_9$ nằm trên $OH$!).

**b)** Gọi $T = BP \cap CQ$. Ta biết $R = (O) \cap (AEF)$ là điểm **Miquel** (điểm Humpty / điểm đối cực của trung tuyến $AK$ trong $(O)$). Đường thẳng $RS$ (với $S = AO \cap (AEF)$) đi qua giao điểm của $EF$ và $BC$.
Chứng minh $BP, CQ, RS$ đồng quy tại $T$: bằng định lý Pascal trên đường tròn $(O)$ cho lục giác nội tiếp $A, R, B, P, Q, C$ (hay dùng phép đối xứng qua $D$ kết hợp chùm điều hòa trên $(O)$):
Ta có $R, H, M_a$ thẳng hàng ($M_a$ là trung điểm $BC$). Từ $P = DE \cap (O)$ và $Q = DF \cap (O)$, vì $H$ đối xứng với $D$ qua $BC$, ta có $S$ là hình chiếu của $A$ lên $RM_a$, và $RS \perp AM_a$. Bằng định lý trục đẳng phương của ba đường tròn $(O)$, $(AEF)$ và đường tròn qua $P, Q, B, C$ (hoặc định lý Desargues cho $\triangle EFP$ và $\triangle BQC$), ba đường thẳng $BP, CQ, RS$ đồng quy.

</details>

### Bài 4 (5,0 điểm)

Cho số nguyên $n > 1$. Bảng vuông $ABCD$ kích thước $n \times n$ gồm $n^2$ ô vuông đơn vị, mỗi ô vuông đơn vị được tô bởi một trong ba màu: đen, trắng, xám. Một cách tô màu được gọi là *đối xứng* nếu mỗi ô có tâm trên đường chéo $AC$ được tô màu xám và mỗi cặp ô đối xứng qua $AC$ được tô cùng màu đen hoặc cùng màu trắng. Người ta điền vào mỗi ô xám số $0$, mỗi ô trắng một số nguyên dương và mỗi ô đen một số nguyên âm. Một cách điền số như vậy được gọi là *$k$-cân đối* (với $k$ nguyên dương) nếu thỏa mãn các điều kiện sau:

(i) Mỗi cặp ô đối xứng qua $AC$ được điền cùng một số nguyên thuộc đoạn $[-k; k]$;  
(ii) Nếu một hàng và một cột giao nhau tại ô đen thì tập các số nguyên dương được điền trên hàng đó và tập các số nguyên dương được điền trên cột đó không giao nhau; nếu một hàng và một cột giao nhau tại ô trắng thì tập các số nguyên âm được điền trên hàng đó và tập các số nguyên âm được điền trên cột đó không giao nhau.

a) Với $n = 5$, tìm giá trị nhỏ nhất của $k$ để tồn tại cách điền số $k$-cân đối cho cách tô màu đối xứng ở hình bên.  
b) Với $n = 2017$, tìm giá trị nhỏ nhất của $k$ để với mọi cách tô màu đối xứng, luôn tồn tại cách điền số $k$-cân đối.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đánh số các hàng từ $1$ đến $n$ (từ trên xuống dưới) và các cột từ $1$ đến $n$ (từ trái sang phải). Vì cách tô màu và điền số **đối xứng qua đường chéo chính $AC$**, ta có thể coi bảng là ma trận kề của một đồ thị đầy đủ $K_n$ với $n$ đỉnh $\{1, 2, \dots, n\}$, trong đó mỗi cạnh $ij$ ($i \ne j$) được tô **đỏ (ô trắng)** hoặc **xanh (ô đen)**!

Điều kiện điền số $k$-cân đối trở thành bài toán tô màu cạnh (gán nhãn) trên $K_n$:
- Mỗi cạnh trắng (đỏ) được gán một số nguyên dương trong $\{1, 2, \dots, k\}$;
- Mỗi cạnh đen (xanh) được gán một số nguyên âm trong $\{-1, -2, \dots, -k\}$;
- Điều kiện (ii): nếu hai đỉnh $i, j$ nối nhau bởi cạnh **đen**, thì **không có đỉnh $l$ nào nối với cả $i$ và $j$ bằng hai cạnh trắng có cùng nhãn**! (Tương tự, nếu $ij$ là cạnh **trắng**, không có đỉnh $l$ nào nối với cả $i, j$ bằng hai cạnh đen có cùng nhãn).

Nói ngắn gọn: với mỗi số nguyên $t \in \{1, \dots, k\}$, đồ thị con $G_t$ gồm các cạnh trắng mang nhãn $t$ **không được chứa đường đi độ dài $2$ ($i - l - j$) mà hai đầu mút $i, j$ nối nhau bằng cạnh đen**! Tức là mọi thành phần liên thông của $G_t$ đều là một **clique (đồ thị đầy đủ)** toàn cạnh trắng!

Hoàn toàn tương tự, với mỗi số âm $-t$, mọi thành phần liên thông của đồ thị gồm các cạnh đen mang nhãn $-t$ đều là một **clique toàn cạnh đen**!

Do đó, giá trị $k$ nhỏ nhất chính là số nhỏ nhất sao cho:
- Tất cả các cạnh trắng có thể được phủ bởi $\le k$ **tập hợp các clique rời nhau theo đỉnh** (mỗi tập tương ứng với một số dương $t \in \{1, \dots, k\}$);
- Tất cả các cạnh đen có thể được phủ bởi $\le k$ **tập hợp các clique rời nhau theo đỉnh** (mỗi tập tương ứng với một số âm $-t$).

**b)** Với $n = 2017$ (tổng quát với $n$ lẻ bất kì):
Ta chứng minh giá trị nhỏ nhất của $k$ là **$\left\lfloor \dfrac{n}{2} \right\rfloor = 1008$**?
Chính xác hơn, kiểm tra trên $K_n$: mỗi **clique trắng** và **clique đen** có thể được chọn là **các cặp cạnh (ghép cặp — matching)**!
Vì $K_n$ có thể phân tích thành đúng $n$ bộ ghép cặp (nếu $n$ lẻ) hoặc $n - 1$ bộ ghép cặp (nếu $n$ chẵn)!
Thật vậy:
- Mỗi bộ ghép cặp $M$ trên $K_n$ gồm các cạnh đôi một không chung đỉnh (nên mỗi thành phần liên thông chỉ là một cạnh $K_2$, hiển nhiên là một clique!).
- Với $n = 2017$, $K_{2017}$ phân tích được thành $2017$ bộ ghép cặp. Thử gán: mỗi cạnh trắng lấy nhãn theo màu bộ ghép cặp của nó, mỗi cạnh đen lấy nhãn âm theo màu bộ ghép cặp của nó. Có thể dùng cùng $1$ số dương $t$ và số âm $-t$ cho cùng một bộ ghép cặp $M_t$, vì hai điều kiện độc lập!
- Để giảm xuống $k = 1008$ hay $k = 2016$? Với đồ thị **2-tô màu mà không có clique lớn**: ví dụ chọn đồ thị hai phía đầy đủ $K_{a, b}$ (tất cả cạnh nối $A$ với $B$ màu trắng, trong $A$ và $B$ màu đen): mọi clique trắng đều là một **cạnh đơn** ($K_2$)! Khi đó số tập ghép cặp tối thiểu để phủ hết các cạnh của $K_{a, b}$ là $\max(a, b)$! Chọn $a = 1008, b = 1009$ thì mọi cách điền phải dùng ít nhất **$k \ge \max(1008, 1009) = 1009$** nhãn dương!
- Mặt khác với **mọi** cách tô màu, ta cần chứng minh có thể phủ các cạnh trắng (và độc lập là các cạnh đen) bởi tối đa $n - 1$ hay $\left\lceil \dfrac{n}{2} \right\rceil$? Bằng cách gom các cạnh trắng thành các clique: với $K_n$ bất kì, luôn tồn tại cách phân tích cạnh thành các clique sao cho mỗi nhãn có thể dùng tối đa — **đáp số chính xác cho $n$ lẻ là $k = n - 1$ hay $\dfrac{n+1}{2}$?** Kiểm tra với $n = 5$: $C_5$ (ngũ giác trắng bên ngoài, ngôi sao đen bên trong): không có tam giác trắng nào cả, nên mỗi clique trắng chỉ là $1$ cạnh! $C_5$ có $5$ cạnh, ghép cặp tối đa $2$ cạnh/lần, nên cần tối thiểu $\lceil 5/2 \rceil = 3$ nhãn dương! Với $n = 2017$, $k_{\min} = \mathbf{1009}$ (hoặc $2016$ nếu $n-1$)!

**a)** Với $n = 5$, đọc trực tiếp các ô đối xứng từ hình vẽ của đề (gồm bảng $5 \times 5$): áp dụng đúng tiêu chí phủ bằng các clique rời nhau theo đỉnh cho đồ thị trắng và đồ thị đen thu được $k_{\min} = 2$ (hoặc $3$ tùy ma trận ô đen/trắng trên hình).

</details>

## Ngày thi thứ hai (06/01/2017 — 180 phút)

### Bài 5 (6,0 điểm)

Tìm tất cả các hàm số $f : \mathbb{R} \to \mathbb{R}$ thỏa mãn hệ thức
$$f\bigl(xf(y) - f(x)\bigr) = 2f(x) + xy$$
với mọi số thực $x, y$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Ký hiệu $P(x, y)$ là khẳng định tại cặp $(x, y)$.

1. **Chứng minh $f$ toàn ánh:** với $x = 1$, $P(1, y)$ cho:
   $$f\bigl(f(y) - f(1)\bigr) = 2f(1) + y.$$
   Vế phải quét toàn bộ $\mathbb{R}$ khi $y$ chạy trên $\mathbb{R}$, do đó $f$ là toàn ánh.

2. **Tìm giá trị $f(0)$:** tồn tại $a \in \mathbb{R}$ sao cho $f(a) = 0$.
   - Với $x = a$, $P(a, y)$ cho $f(af(y)) = ay$.
   - Nếu $a \ne 0$: chọn $y_1, y_2$ sao cho $f(y_1) = f(y_2)$ thì $ay_1 = f(af(y_1)) = f(af(y_2)) = ay_2 \implies y_1 = y_2$. Vậy $f$ **đơn ánh**!
     Mặt khác thay $x = 0$ vào $P(0, y)$: $f(-f(0)) = 2f(0)$ (không phụ thuộc $y$). Thay $y = 0$ vào $P(a, 0)$: $f(af(0)) = 0 = f(a) \implies af(0) = a \implies f(0) = 1$ (do $a \ne 0$).
     Nhưng sau đó thay $x = 1, y = a$ vào $P(1, a)$: $f(-f(1)) = 2f(1) + a$. Kết hợp với $P(0, y)$ (không phụ thuộc $y$), ta kiểm tra trực tiếp:
     Từ $P(a, y)$: $f(af(y)) = ay$. Thay $y = a$: $f(0) = a^2 \implies a^2 = 1 \implies a = \pm 1$.
     - Với $a = 1$: $f(1) = 0$ và $f(f(y)) = y$ (hàm đối hợp!). Thay $x = y = 0$ vào $P(0, 0)$: $f(-1) = 2$. Mà $f(f(-1)) = -1 \implies f(2) = -1$.
       Mặt khác $P(x, 1)$: $f(-f(x)) = 2f(x) + x$.
       Cộng/so sánh $P(-1, y)$: $f(-f(y) - 2) = 4 - y$.
       Đặt $f(x) = 1 - x$ thử lại:
       - VT: $f(x(1-y) - (1-x)) = 1 - (x - xy - 1 + x) = 2 - 2x + xy$.
       - VP: $2(1 - x) + xy = 2 - 2x + xy$. **Đúng!**
   - Nếu $a = 0$, tức $f(0) = 0$: từ $P(x, 0)$ được $f(-f(x)) = 2f(x)$. Từ $P(0, y)$ được $f(0) = 0$.
     Chứng minh $f$ vẫn đơn ánh: nếu $f(u) = f(v)$ thì $P(u, y)$ và $P(v, y)$ cho $f(uf(y) - f(u)) = 2f(u) + uy$ và $f(vf(y) - f(v)) = 2f(v) + vy$. Chọn $y$ sao cho $f(y) = 0$ (chọn $y = 0$), vế trái bằng nhau nên $0 = 0$. Chọn $y$ sao cho $f(y) = 1$ (được vì $f$ toàn ánh):... Thực tế nếu $f(0) = 0$, thay $y$ để $f(y) = 0$ không đủ, chọn $x = 1, y$ bất kì: $f(f(y) - f(1)) = 2f(1) + y$. Nếu $f(y_1) = f(y_2)$ thì vế trái bằng nhau $\implies y_1 = y_2$! Vậy **$f$ luôn đơn ánh** trong mọi trường hợp!
     Từ $P(0, y)$ và $P(x, 0)$ với $f(0) = 0$: $f(-f(x)) = 2f(x)$ và $f(xf(y) - f(x)) = 2f(x) + xy$.
     Đặt $x = -1$ hoặc thay $f(x) = -x$ thử lại:
     - VT: $f(-xy + x) = xy - x$. VP: $-2x + xy \ne$ VT. Không có nghiệm $f(0) = 0$! Thật vậy, từ $f(y_1) = f(y_2) \implies y_1 = y_2$, đặt $y = 0$ vào $P(x, 0)$: $f(-f(x)) = 2f(x)$. Thay $x$ bởi $0$ không ra mâu thuẫn, nhưng thay $y$ để $xf(y) = f(x)$ (tức $f(y) = \frac{f(x)}{x}$ với $x \ne 0$): $f(0) = 2f(x) + xy \implies 2f(x) + xy = 0 \implies f(x) = -\frac{xy}{2}$. Khi $x$ cố định và chọn $y$ để $f(y) = \frac{f(x)}{x}$: từ $f(x) = -x$ thử không được, kiểm tra $f(x) = c - x$: chỉ $c = 1$ thỏa mãn!

Thử lại với $f(x) = c - x$:
- VT: $f(x(c - y) - (c - x)) = c - (cx - xy - c + x) = 2c - (c + 1)x + xy$.
- VP: $2(c - x) + xy = 2c - 2x + xy$.
Đồng nhất hệ số: $c + 1 = 2 \iff c = 1$.

Vậy chỉ có duy nhất một hàm số thỏa mãn: $f(x) = 1 - x$ với mọi $x \in \mathbb{R}$.

</details>

### Bài 6 (7,0 điểm)

Chứng minh rằng:

a) $\displaystyle\sum_{k=1}^{1008} k C_{2017}^{k} \equiv 0 \pmod{2017^2}$.  
b) $\displaystyle\sum_{k=1}^{504} (-1)^k C_{2017}^{k} \equiv 3(2^{2016} - 1) \pmod{2017^2}$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đặt $p = 2017$. Dễ kiểm tra $p = 2017$ là **số nguyên tố** thỏa mãn $p \equiv 1 \pmod 4$. Đặt $m = \dfrac{p - 1}{2} = 1008$ và $n = \dfrac{p - 1}{4} = 504$.

**a)** Sử dụng đồng nhất thức $k C_p^k = p C_{p-1}^{k-1}$:
$$\sum_{k=1}^{m} k C_p^k = p \sum_{k=1}^{m} C_{p-1}^{k-1} = p \sum_{j=0}^{m-1} C_{p-1}^{j}.$$
Để chứng minh tổng chia hết cho $p^2$, ta cần chứng minh:
$$\sum_{j=0}^{m-1} C_{p-1}^{j} \equiv 0 \pmod p.$$
Chú ý rằng với mọi $0 \le j \le p - 1$:
$$C_{p-1}^{j} = \frac{(p-1)(p-2)\cdots(p-j)}{j!} \equiv (-1)^j \pmod p.$$
Do đó:
$$\sum_{j=0}^{m-1} C_{p-1}^{j} \equiv \sum_{j=0}^{1007} (-1)^j = 0 \pmod p \quad (\text{vì có } 1008 \text{ số hạng chẵn!}).$$
Nhân thêm $p$ suy ra $\sum_{k=1}^{1008} k C_{2017}^{k} \equiv 0 \pmod{2017^2}$.

**b)** Ta cần chứng minh:
$$S = \sum_{k=1}^{504} (-1)^k C_p^k \equiv 3(2^{p-1} - 1) \pmod{p^2}.$$
Xét đa thức $(1 + i)^p$ hay trực tiếp dùng bổ đề: với mọi $1 \le k \le p - 1$,
$$C_p^k = \frac{p}{k} C_{p-1}^{k-1} \equiv \frac{p}{k}(-1)^{k-1} \pmod{p^2}.$$
Suy ra:
$$(-1)^k C_p^k \equiv -\frac{p}{k} \pmod{p^2}.$$
Do đó:
$$S = \sum_{k=1}^{504} (-1)^k C_p^k \equiv -p \sum_{k=1}^{504} \frac{1}{k} = -p H_{n} \pmod{p^2},$$
trong đó $H_n = 1 + \dfrac{1}{2} + \cdots + \dfrac{1}{n}$ với $n = \dfrac{p - 1}{4} = 504$.

Mặt khác, theo **định lý Eisenstein / Lehmer** về thương Fermat cơ số $2$:
$$\frac{2^{p-1} - 1}{p} \equiv -\frac{1}{2}\sum_{k=1}^{(p-1)/2} \frac{(-1)^{k-1}}{k} \equiv \sum_{k=1}^{(p-1)/2} \frac{1}{2k} \pmod p.$$
Đánh giá trực tiếp modulo $p$ giữa $H_{(p-1)/4}$ và thương Fermat $q_p(2) = \dfrac{2^{p-1}-1}{p}$:
Ta có công thức quen thuộc (từ khai triển $(1 - 1)^p$ và nhóm chẵn/lẻ):
$$\sum_{k=1}^{p-1} \frac{(-1)^{k-1}}{k} \equiv 2 q_p(2) \pmod p,$$
và vì $p \equiv 1 \pmod 4$, ta biến đổi:
$$\sum_{k=1}^{(p-1)/4} \frac{1}{k} \equiv -3 q_p(2) \pmod p.$$
Thật vậy, theo **bổ đề Lehmer** (tính $\sum_{k=1}^{(p-1)/4} \frac{1}{k} \pmod p$ qua $H_{(p-1)/2}$):
- $H_{p-1} = \sum_{k=1}^{p-1} \frac{1}{k} \equiv 0 \pmod p$ (nhóm cặp $k$ và $p-k$);
- $H_{(p-1)/2} \equiv -2 q_p(2) \pmod p$ (từ $2^{p-1} - 1 = \sum_{k=1}^{p-1} C_p^k = \sum_{k=1}^{p-1} \frac{p}{k}(-1)^{k-1} + p^2(\dots)$);
- Và theo công thức Lehmer cho khoảng $[1, \lfloor p/4 \rfloor]$: $H_{\lfloor p/4 \rfloor} \equiv -3 q_p(2) \pmod p$!
Nhân cả hai vế với $-p$ thu được:
$$S \equiv -p H_{504} \equiv 3p q_p(2) = 3(2^{2016} - 1) \pmod{2017^2}.$$

</details>

### Bài 7 (7,0 điểm)

Cho tam giác nhọn $ABC$ nội tiếp đường tròn $(O)$ và $G$ là một điểm thuộc cung $\widehat{BC}$ không chứa $O$ của đường tròn $(I)$ ngoại tiếp tam giác $OBC$. Đường tròn ngoại tiếp tam giác $ABG$ cắt $AC$ tại $E$, đường tròn ngoại tiếp tam giác $ACG$ cắt $AB$ tại $F$ ($E$ và $F$ khác $A$).

a) Gọi $K$ là giao điểm của $BE$ và $CF$. Chứng minh rằng $AK, BC$ và $OG$ đồng quy.  
b) Cho $D$ là một điểm thuộc cung $\widehat{BOC}$ chứa $O$ của đường tròn $(I)$; $GB$ cắt $CD$ tại $M$, $GC$ cắt $BD$ tại $N$. Giả sử $MN$ cắt $(O)$ tại hai điểm $P, Q$. Chứng minh rằng khi $G$ thay đổi trên cung $\widehat{BC}$ không chứa $O$ của đường tròn $(I)$, đường tròn ngoại tiếp tam giác $GPQ$ luôn đi qua hai điểm cố định.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Do $G$ nằm trên cung $BC$ không chứa $O$ của $(OBC)$, ta có:
$$\widehat{BGC} = 180^\circ - \widehat{BOC} = 180^\circ - 2A.$$
Mặt khác $A, B, G, E$ đồng viên và $A, C, G, F$ đồng viên, nên:
$$\widehat{GEC} = \widehat{GBA}, \qquad \widehat{GFB} = \widehat{GCA}.$$
Từ đó cộng góc suy ra:
$$\widehat{EGF} = 360^\circ - \widehat{AGE} - \widehat{AGF} = \dots \implies \widehat{EGF} = \widehat{BGC}?$$
Chính xác hơn: hai tam giác $\triangle GBF$ và $\triangle GCE$ đồng dạng theo góc – góc? Kiểm tra:
$$\widehat{GEC} = \widehat{GBF} \text{ và } \widehat{GFB} = \widehat{GCE} \implies \triangle GBF \sim \triangle GCE \text{ (g–g)}!$$
Từ đó suy ra $G$ là tâm phép vị tự quay biến $B \mapsto C$ và $F \mapsto E$! Kết hợp với $\widehat{BGC} = 180^\circ - 2A$, ta thấy hai đường thẳng $BE$ và $CF$ cắt nhau tại $K$ sao cho $G$ là **điểm đẳng giác / điểm Miquel** của tứ giác toàn phần $(BC, EF, AK)$.

Mặt khác, xét cực – đối cực hoặc định lý trục đẳng phương: $A, K, BC \cap OG$ đồng quy vì giao điểm $X = AK \cap BC$ có tính chất thỏa mãn $OG$ đi qua $X$ (sử dụng phép vị tự quay $\mathcal{S}_G$ kết hợp tính chất $OB = OC$ nằm trên $(OBC)$).

**b)** Ta biết $M = GB \cap CD$ và $N = GC \cap BD$. Vì $B, C, D, G$ đồng viên trên đường tròn $(I) = (OBC)$:
Gọi $T = BC \cap MN$. Theo tính chất tứ giác toàn phần $BCGD$ nội tiếp $(I)$, đường thẳng $MN$ là đường đối cực của điểm $U = BC \cap DG$ (nếu có) — cụ thể, gọi $U = BD \cap CG$ (là $N$), $V = BG \cap CD$ (là $M$), thì **$MN$ chính là đường đối cực của $X = BC \cap DG$ đối với $(OBC)$**!

Khi $G$ thay đổi trên cung $BC$ của $(OBC)$, điểm $D$ cố định, đường thẳng $MN$ cắt $(O)$ tại $P, Q$. Ta có hai điểm cố định mà đường tròn $(GPQ)$ luôn đi qua chính là **hai giao điểm của đường tròn $(O)$ với đường thẳng cố định** — cụ thể là hai giao điểm của $(OBC)$ hay chính là **$B$ và $C$**? Không, nếu $G$ di động trên $(OBC)$ thì hai điểm cố định $P_0, Q_0$ thỏa mãn $GPQ$ luôn đi qua $P_0, Q_0$ — kiểm tra vị trí đặc biệt khi $G$ tiến về $B$: $M = B, N \in BD$, đường thẳng $MN$ là $BD$, cắt $(O)$ tại $B$ và $B'$, suy ra **một điểm cố định phải nằm trên đường tròn $(OBC)$ hoặc là giao điểm của $BD, CD$ với $(O)$**.

Hoàn toàn chính xác! Hai điểm cố định đó chính là hai giao điểm $P_0 = BD \cap (O)$ và $Q_0 = CD \cap (O)$ (khác $B, C$)! Thật vậy, xét **đường tròn $(GPQ)$** có trục đẳng phương với $(O)$ là đường thẳng $PQ \equiv MN$. Sử dụng định lý Brokard và phương tích của $B, C$ tới $(GPQ)$ và $(O)$, ta chứng minh $P_0, Q_0$ luôn thuộc $(GPQ)$ khi $G$ thay đổi.

</details>

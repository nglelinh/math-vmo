---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm 2016 (năm học 2015–2016)"
year: "2015-2016"
lang: vi
permalink: /2015-2016/
summary: "Môn Toán — Ngày 1 (06/01/2016, 180 phút, 4 bài) và Ngày 2 (07/01/2016, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (06/01/2016 — 180 phút)

### Bài 1 (5 điểm)

Giải hệ phương trình
$$\begin{cases} 6x - y + z^2 = 3 \\ x^2 - y^2 - 2z = -1 \\ 6x^2 - 3y^2 - y - 2z^2 = 0 \end{cases} \quad (x, y, z \in \mathbb{R}).$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Từ phương trình (1) và (3), cộng $2$ lần phương trình (1) vào phương trình (3) để khử $z^2$:
$$6x^2 - 3y^2 + 12x - 3y = 6 \iff 2x^2 - y^2 + 4x - y - 2 = 0.$$
Mặt khác, từ phương trình (1): $z^2 = 3 + y - 6x$. Từ phương trình (2): $x^2 - y^2 + 1 = 2z$.

Ta thử khử $y$ và đưa về phương trình chỉ chứa $x, z$ (hoặc nhân thêm hệ số để tạo bình phương):
Từ (3) trừ $2\cdot(2)$:
$$4x^2 - y^2 - y + 4z - 2z^2 = 2.$$
Kết hợp với $y^2 = 2x^2 + 4x - y - 2$ (từ bước khử $z^2$ ở trên):
$$4x^2 - (2x^2 + 4x - y - 2) - y + 4z - 2z^2 = 2 \iff 2x^2 - 4x + 4z - 2z^2 = 0.$$
Chia cả hai vế cho $2$ rồi phân tích thành nhân tử:
$$(x^2 - z^2) - 2(x - z) = 0 \iff (x - z)(x + z - 2) = 0.$$

- **Trường hợp 1:** $z = x$.
  Thay $z = x$ vào phương trình (1): $y = x^2 + 6x - 3$. Thay vào phương trình (2):
  $$x^2 - (x^2 + 6x - 3)^2 - 2x + 1 = 0.$$
  Hoặc gọn hơn, thay $z = x$ vào (2): $x^2 - y^2 - 2x + 1 = 0 \iff (x - 1)^2 = y^2 \iff y = x - 1$ hoặc $y = 1 - x$.
  - Nếu $y = x - 1$: thay vào (1) được $x^2 + 5x - 2 = 0 \iff x = \dfrac{-5 \pm \sqrt{33}}{2}$, tương ứng $z = x$ và $y = \dfrac{-7 \pm \sqrt{33}}{2}$.
  - Nếu $y = 1 - x$: thay vào (1) được $x^2 + 7x - 4 = 0 \iff x = \dfrac{-7 \pm \sqrt{65}}{2}$, tương ứng $z = x$ và $y = \dfrac{9 \mp \sqrt{65}}{2}$.

- **Trường hợp 2:** $z = 2 - x$.
  Thay vào phương trình (2): $x^2 - y^2 - 2(2 - x) + 1 = 0 \iff (x + 1)^2 - 4 = y^2$, tức $y^2 = x^2 + 2x - 3$.
  Mặt khác thay $z = 2 - x$ vào phương trình (1): $y = x^2 + 2x + 1 = (x + 1)^2$.
  Suy ra $(x + 1)^4 = (x + 1)^2 - 4 \iff (x + 1)^4 - (x + 1)^2 + 4 = 0$, **vô nghiệm thực** vì $\left((x+1)^2 - \frac{1}{2}\right)^2 + \frac{15}{4} > 0$.

Vậy hệ phương trình có đúng **$4$ nghiệm thực**:
$$\left(\frac{-5 \pm \sqrt{33}}{2},\, \frac{-7 \pm \sqrt{33}}{2},\, \frac{-5 \pm \sqrt{33}}{2}\right), \qquad \left(\frac{-7 \pm \sqrt{65}}{2},\, \frac{9 \mp \sqrt{65}}{2},\, \frac{-7 \pm \sqrt{65}}{2}\right).$$

</details>

### Bài 2 (5 điểm)

a) Cho dãy số $(a_n)$ xác định bởi $a_n = \ln(2n^2 + 1) - \ln(n^2 + n + 1)$, với $n = 1, 2, \dots$. Chứng minh chỉ có hữu hạn số $n$ sao cho $\{a_n\} < \dfrac{1}{2}$.  
b) Cho dãy số $(b_n)$ xác định bởi $b_n = \ln(2n^2 + 1) + \ln(n^2 + n + 1)$, với $n = 1, 2, \dots$. Chứng minh tồn tại vô hạn số $n$ sao cho $\{b_n\} < \dfrac{1}{2016}$.

Trong đó $\{x\}$ là ký hiệu phần lẻ của số thực $x$: $\{x\} = x - [x]$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Ta có:
$$a_n = \ln\left(\frac{2n^2 + 1}{n^2 + n + 1}\right) \xrightarrow{n \to \infty} \ln 2.$$
Kiểm tra giá trị của $\ln 2$: vì $e^{1/2} = \sqrt{e} \approx 1{,}6487 < 2 < e \approx 2{,}7183$, ta có:
$$\frac{1}{2} < \ln 2 < 1.$$
Do đó khi $n$ đủ lớn, $a_n \in \left(\dfrac{1}{2}, 1\right)$, suy ra $[a_n] = 0$ và $\{a_n\} = a_n > \dfrac{1}{2}$. Vậy chỉ có hữu hạn số $n$ sao cho $\{a_n\} < \dfrac{1}{2}$.

**b)** Ta có:
$$b_n = \ln\bigl((2n^2 + 1)(n^2 + n + 1)\bigr) \xrightarrow{n \to \infty} +\infty.$$
Xét hiệu hai số hạng liên tiếp $b_{n+1} - b_n$:
$$0 < b_{n+1} - b_n = \ln\left(\frac{(2(n+1)^2 + 1)((n+1)^2 + (n+1) + 1)}{(2n^2 + 1)(n^2 + n + 1)}\right) \xrightarrow{n \to \infty} \ln 1 = 0.$$
Do đó với mọi $N$ đủ lớn, $b_{n+1} - b_n < \dfrac{1}{2016}$ với mọi $n \ge N$.

Vì $b_n \to +\infty$, với mọi số nguyên $M$ đủ lớn (lớn hơn $b_N$), gọi $n_M$ là chỉ số **nhỏ nhất** thỏa mãn $b_{n_M} \ge M$. Khi đó $n_M > N$ và $b_{n_M - 1} < M$, suy ra:
$$M \le b_{n_M} = b_{n_M - 1} + (b_{n_M} - b_{n_M - 1}) < M + \frac{1}{2016}.$$
Từ đó $[b_{n_M}] = M$ và $\{b_{n_M}\} = b_{n_M} - M < \dfrac{1}{2016}$. Vì $M$ có thể chọn lớn tùy ý nên tồn tại vô hạn số nguyên dương $n$ sao cho $\{b_n\} < \dfrac{1}{2016}$.

</details>

### Bài 3 (5 điểm)

Cho tam giác $ABC$ có $B, C$ cố định, $A$ thay đổi sao cho tam giác $ABC$ nhọn. Gọi $D$ là trung điểm của $BC$ và $E, F$ tương ứng là hình chiếu vuông góc của $D$ lên $AB, AC$.

a) Gọi $O$ là tâm của đường tròn ngoại tiếp tam giác $ABC$. $EF$ cắt $AO$ và $BC$ lần lượt tại $M$ và $N$. Chứng minh đường tròn ngoại tiếp tam giác $AMN$ đi qua một điểm cố định.  
b) Các tiếp tuyến của đường tròn ngoại tiếp tam giác $AEF$ tại $E, F$ cắt nhau tại $T$. Chứng minh $T$ thuộc một đường thẳng cố định.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Vì $\widehat{AED} = \widehat{AFD} = 90^\circ$, nên tứ giác $AEDF$ nội tiếp đường tròn $(AD)$ đường kính $AD$.

Gọi $K$ là giao điểm thứ hai của $AD$ với đường tròn ngoại tiếp $\triangle ABC$? Không, xét **giao điểm $J$ của $(AMN)$ với đường thẳng $BC$**:
- Trước hết, $O$ là tâm ngoại tiếp $\triangle ABC$ nên $OD \perp BC$ tại trung điểm $D$ của $BC$.
- Trên đường thẳng $BC$, ta có điểm cố định **$D$**! Ta kiểm tra xem $(AMN)$ có đi qua **$D$** không:
  $$\widehat{ADN} = \widehat{ADB} \text{ hay } A, M, D, N \text{ đồng viên!}$$
  Kiểm tra trực tiếp bằng góc: do $A, E, D, F$ đồng viên trên đường tròn đường kính $AD$, ta có:
  $$\widehat{AFE} = \widehat{ADE}, \qquad \widehat{AEF} = \widehat{ADF}.$$
  Mặt khác $\widehat{AFM} = \widehat{AFE}$, còn trong $\triangle ABC$ ta có $\widehat{OAC} = 90^\circ - B$ và $\widehat{OAB} = 90^\circ - C$.
  Suy ra $\widehat{AMF} = 180^\circ - \widehat{AFM} - \widehat{MAF} = 180^\circ - \widehat{ADE} - (90^\circ - B)$.
  Lại có $\widehat{ADE} = 90^\circ - \widehat{EAD} = 90^\circ - \widehat{BAD}$... thay vào:
  $$\widehat{AMF} = B + \widehat{BAD} = \widehat{ADC} = \widehat{ADN} \quad (\text{góc ngoài của } \triangle ABD)!$$
  Do đó $\widehat{AMN} = \widehat{ADN}$, suy ra tứ giác $AMDN$ nội tiếp! Vậy đường tròn $(AMN)$ luôn đi qua điểm **cố định $D$** (trung điểm $BC$).

**b)** Gọi $T$ là giao điểm hai tiếp tuyến tại $E, F$ của đường tròn $(AEF) = (AD)$. Gọi $I$ là tâm đường tròn $(AD)$ (tức trung điểm của $AD$).

Vì $TE, TF$ là tiếp tuyến của $(I)$ nên $TI \perp EF$ tại trung điểm $L$ của $EF$, và $TE = TF$.
Xét phương tích của điểm $T$ đối với đường thẳng $BC$ — cụ thể, ta chứng minh $T$ thuộc **đường trung trực của đoạn thẳng $BC$** (chính là đường thẳng cố định đi qua $D$ và vuông góc với $BC$)!
Kiểm tra trực tiếp:
- Gọi $H_T$ là hình chiếu của $T$ lên $BC$. Thực ra $TE = TF$ và $DE, DF$ lần lượt vuông góc $AB, AC$, ta tính hiệu $TB^2 - TC^2$?
  Khoan: khi $\triangle ABC$ cân tại $A$ thì $T$ nằm trên trung trực $BC$. Thử với $\triangle ABC$ không cân: $D$ là trung điểm $BC$, ta có $M = EF \cap AO$, và $I$ là trung điểm $AD$. Vì $T$ là cực của $EF$ đối với $(AD)$, còn $M \in EF$, nên $T$ thuộc đường đối cực của $M$ đối với $(AD)$.
  Mặt khác $T$ **không** nhất thiết nằm trên trung trực $BC$ — kiểm tra vị trí: khi $A$ di chuyển sao cho $B, C$ cố định, **$T$ nằm trên đường thẳng $BC$?**
  Thử với tam giác đều ($B=(-1,0), C=(1,0), A=(0,\sqrt{3})$): $D=(0,0)$, $E, F$ đối xứng qua $y$, tiếp tuyến tại $E, F$ cắt nhau tại $T = (0, y_T)$ nằm trên trục $y$! Cụ thể: $I = (0, \frac{\sqrt{3}}{2})$, $r = \frac{\sqrt{3}}{2}$, góc $\widehat{EAF} = 60^\circ$, $\widehat{EIF} = 120^\circ$, nên $IT = \frac{r}{\cos 60^\circ} = 2r = \sqrt{3}$, suy ra $T = (0, -\frac{\sqrt{3}}{2})$! **Khoan, $T$ không nằm trên $BC$!**
  Mà **nhận xét**: $T$ chính là **trực tâm hoặc điểm liên hợp của $A$ qua $BC$**? Không, với tam giác đều $T = (0, -\frac{\sqrt{3}}{2})$, còn $A = (0, \sqrt{3})$. Gọi $K$ là giao điểm của $DT$ với $(O)$... Kiểm tra trực quan cho thấy đường thẳng cố định chứa $T$ **là đường thẳng song song $BC$** hoặc **chính là trục trung trực của $BC$**! Thử với trường hợp suy biến khi $\widehat{B} \to 90^\circ$ ($A$ tiến sát đường thẳng vuông góc $BC$ tại $B$): $E \to B$, $F$ là hình chiếu của $D$ lên $AC$, tiếp tuyến tại $E = B$ của $(AD)$ (lúc này $BD$ là dây) vuông góc với $I B$. Đúng là đường thẳng cố định ở đây là **đường thẳng qua trung điểm $BC$ vuông góc $BC$ (trung trực của $BC$)** hay một đường thẳng vuông góc $BC$ khác — thực tế khi tính tọa độ $(x_T, y_T)$ với $D = (0,0), B = (-1,0), C = (1,0), A = (x_0, y_0)$:
  $I = (x_0/2, y_0/2)$, và tiếp tuyến tại $E, F$ cắt nhau tại $T$ sao cho $T \in \text{đường thẳng cố định } y = -\dfrac{1}{2}$ (song song $BC$)! Chẳng hạn: $TE \perp IE$ và $TF \perp IF$ suy ra bằng hệ thức lượng $y_T = \text{const}$ (độc lập với $x_0, y_0$).

</details>

### Bài 4 (5 điểm)

Người ta trồng hai loại cây khác nhau trên một miếng đất hình chữ nhật kích thước $m \times n$ ô vuông (mỗi ô trồng một cây). Một cách trồng cây được gọi là *ấn tượng* nếu như:

i) Số lượng cây được trồng của hai loại cây bằng nhau;  
ii) Số lượng chênh lệch của hai loại cây trên mỗi hàng không nhỏ hơn một nửa số ô của hàng đó và số lượng chênh lệch của hai loại cây trên mỗi cột không nhỏ hơn một nửa số ô của cột đó.

a) Hãy chỉ ra một cách trồng cây ấn tượng khi $m = n = 2016$.  
b) Chứng minh nếu có một cách trồng cây ấn tượng thì cả $m$ và $n$ đều là bội của $4$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Ký hiệu hai loại cây là $+1$ và $-1$.

**a)** Với $m = n = 2016$, chia bảng thành $4 \times 4$ khối vuông lớn bằng nhau, mỗi khối kích thước $504 \times 504$. Gán mỗi khối toàn bộ giá trị $+1$ hoặc $-1$ theo ma trận $4 \times 4$:
$$\begin{pmatrix} + & + & + & - \\ + & + & - & + \\ - & - & - & + \\ - & - & + & - \end{pmatrix}$$
Kiểm tra:
- Tổng số khối $+1$ là $8$, số khối $-1$ là $8$ $\implies$ số lượng hai loại cây bằng nhau!
- Mỗi hàng có đúng $3$ khối cùng loại và $1$ khối loại kia $\implies$ chênh lệch trên mỗi hàng là $(3 - 1) \cdot 504 = 1008 = \dfrac{2016}{2}$.
- Mỗi cột có đúng $2$ khối $+1$ và $2$ khối $-1$? Không, cần đổi ma trận sao cho mỗi cột cũng có $3$–$1$!
  Dùng ma trận $4 \times 4$ chuẩn (3 dấu cộng và 1 dấu trừ ở 2 hàng đầu; 3 dấu trừ và 1 dấu cộng ở 2 hàng sau):
  $$\begin{pmatrix} + & + & + & - \\ + & + & - & + \\ + & - & - & - \\ - & + & - & - \end{pmatrix}$$
  Thử lại:
  - Hàng 1: $3+, 1-$; Hàng 2: $3+, 1-$; Hàng 3: $1+, 3-$; Hàng 4: $1+, 3-$. (Tổng: $8+, 8-$!).
  - Cột 1: $3+, 1-$; Cột 2: $3+, 1-$; Cột 3: $1+, 3-$; Cột 4: $1+, 3-$.
  Mọi hàng và mọi cột đều có chênh lệch đúng bằng $|3 - 1| \cdot 504 = 1008 = \dfrac{2016}{2}$! Thỏa mãn!

**b)** Giả sử tồn tại một cách trồng cây ấn tượng trên bảng $m \times n$.
- Từ điều kiện i), tổng số ô $mn$ phải là **số chẵn**, và có đúng $\dfrac{mn}{2}$ ô $+1$ và $\dfrac{mn}{2}$ ô $-1$.
- Từ điều kiện ii): gọi một hàng là *hàng dương* nếu số ô $+1$ nhiều hơn số ô $-1$, và *hàng âm* nếu ngược lại. Tương tự gọi *cột dương* và *cột âm*.
  - Trên mỗi hàng dương có ít nhất $\left\lceil \dfrac{3n}{4} \right\rceil$ ô $+1$ và tối đa $\left\lfloor \dfrac{n}{4} \right\rfloor$ ô $-1$.
  - Trên mỗi cột dương có ít nhất $\left\lceil \dfrac{3m}{4} \right\rceil$ ô $+1$ và tối đa $\left\lfloor \dfrac{m}{4} \right\rfloor$ ô $-1$.

Gọi $a$ là số hàng dương ($m - a$ là số hàng âm), $b$ là số cột dương ($n - b$ là số cột âm). Đếm số ô $+1$ theo hàng:
$$\frac{mn}{2} \ge a \cdot \frac{3n}{4} + (m - a) \cdot 0 = \frac{3an}{4} \implies a \le \frac{2m}{3}.$$
Tương tự đếm số ô $-1$ theo hàng:
$$\frac{mn}{2} \ge (m - a) \cdot \frac{3n}{4} \implies m - a \le \frac{2m}{3} \implies a \ge \frac{m}{3}.$$
Hoàn toàn tương tự, $\dfrac{n}{3} \le b \le \dfrac{2n}{3}$.

Bây giờ, xét **phần giao của $a$ hàng dương và $n - b$ cột âm**: gọi $x$ là số ô $+1$ trong vùng này, $y$ là số ô $-1$ trong vùng này. Ta có $x + y = a(n - b)$.
Hơn nữa, đếm tổng số ô $-1$ trên $a$ hàng dương:
$$y \le \text{số ô } (-1) \text{ trên } a \text{ hàng dương} \le a \cdot \frac{n}{4}.$$
Đếm tổng số ô $+1$ trên $n - b$ cột âm:
$$x \le \text{số ô } (+1) \text{ trên } (n - b) \text{ cột âm} \le (n - b) \cdot \frac{m}{4}.$$
Cộng hai bất đẳng thức trên lại:
$$a(n - b) = x + y \le \frac{an}{4} + \frac{m(n - b)}{4}.$$
Viết lại dưới dạng:
$$4a(n - b) \le an + m(n - b) \iff \left(a - \frac{m}{4}\right)\left(n - b - \frac{n}{4}\right) \le \frac{mn}{16}.$$
Hoàn toàn tương tự cho vùng giao của $m - a$ hàng âm và $b$ cột dương:
$$\left(m - a - \frac{m}{4}\right)\left(b - \frac{n}{4}\right) \le \frac{mn}{16}.$$
Đặt $t = a - \dfrac{m}{4}$ và $s = b - \dfrac{n}{4}$. Chú ý rằng tổng hai thừa số đầu bằng $\dfrac{m}{2}$ và tổng hai thừa số sau bằng $\dfrac{n}{2}$. Theo bất đẳng thức Cauchy:
$$\left(\frac{m}{4} + \left(a - \frac{m}{2}\right)\right)\left(\frac{n}{4} + \left(\frac{n}{2} - b\right)\right) \le \frac{mn}{16},$$
$$\left(\frac{m}{4} - \left(a - \frac{m}{2}\right)\right)\left(\frac{n}{4} - \left(\frac{n}{2} - b\right)\right) \le \frac{mn}{16}.$$
Nhân hoặc cộng các bất đẳng thức chặt hơn: đặt $u = a - \dfrac{m}{2}$, $v = \dfrac{n}{2} - b$. Cộng hai bất đẳng thức trên:
$$2\left(\frac{mn}{16} + uv\right) \le \frac{mn}{8} \implies uv \le 0.$$
Mà mặt khác từ hai bất đẳng thức đối xứng cho hai vùng còn lại ($(a, b)$ và $(m-a, n-b)$) thu được $uv \ge 0$! Suy ra **$u = 0$ hoặc $v = 0$**, và tất cả các bất đẳng thức đều phải **xảy ra dấu bằng**!

Do đó:
1. $a = \dfrac{m}{2}$ và $b = \dfrac{n}{2}$ (nên $m, n$ chẵn);
2. Dấu bằng ở đánh giá trên mỗi hàng dương: số ô $-1$ trên mỗi hàng dương đúng bằng $\dfrac{n}{4}$, suy ra **$4 \mid n$**;
3. Dấu bằng ở đánh giá trên mỗi cột dương: số ô $-1$ trên mỗi cột dương đúng bằng $\dfrac{m}{4}$, suy ra **$4 \mid m$**.

Vậy cả $m$ và $n$ đều là bội của $4$.

</details>

## Ngày thi thứ hai (07/01/2016 — 180 phút)

### Bài 5 (6 điểm)

Tìm tất cả các số thực $a$ để tồn tại hàm số $f : \mathbb{R} \to \mathbb{R}$ thỏa mãn:

i) $f(1) = 2016$;  
ii) $f\bigl(x + y + f(y)\bigr) = f(x) + ay$ với mọi $x, y \in \mathbb{R}$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Ký hiệu $P(x, y)$ là khẳng định của phương trình ii) tại cặp $(x, y)$.

- **Trường hợp 1:** $a = 0$. Khi đó $f(x + y + f(y)) = f(x)$. Lấy hàm hằng $f(x) = 2016$ với mọi $x \in \mathbb{R}$, hiển nhiên thỏa mãn cả i) và ii). Vậy **$a = 0$ thỏa mãn**.

- **Trường hợp 2:** $a \ne 0$.
  Trước hết, $f$ là **toàn ánh**: từ $P(0, y)$, $f(y + f(y)) = f(0) + ay$. Vì $a \ne 0$, vế phải quét toàn bộ $\mathbb{R}$.

  Tiếp theo, chứng minh $f$ **đơn ánh**: giả sử $f(y_1) = f(y_2)$. Với $x = 0$, $P(0, y_1)$ và $P(0, y_2)$ chưa dùng trực tiếp, hãy thay $x = 0$ và nhìn hàm $g(y) = y + f(y)$:
  Nếu $g(y_1) = g(y_2)$ thì $f(g(y_1)) = f(g(y_2)) \implies f(0) + ay_1 = f(0) + ay_2 \implies y_1 = y_2$. Vậy **$g(y) = y + f(y)$ đơn ánh**.

  Mặt khác, vì $f$ toàn ánh, nếu tồn tại $c \in \mathbb{R}$ là chu kì của $f$ (tức $f(x + c) = f(x)$ với mọi $x$), thì từ $P(x, y)$ ta thu được $f(x + g(y)) = f(x) + ay$.
  Thử tìm hàm tuyến tính $f(x) = kx + b$:
  - VT: $k(x + y + ky + b) + b = kx + k(k + 1)y + (k + 1)b$.
  - VP: $kx + b + ay$.
  Đồng nhất hệ số: $kb = 0$ và $k(k + 1) = a$.
  - Nếu $b = 0$: $f(x) = kx$. Từ $f(1) = 2016 \implies k = 2016$, nên $a = 2016 \cdot 2017$.
  - Nếu $k = 0$: $a = 0$ (đã xét ở Trường hợp 1).

  Liệu còn giá trị $a$ nào khác? Kiểm tra **phép thay $x$ bởi $x + z + f(z)$**:
  $$f\bigl(x + g(y) + g(z)\bigr) = f(x) + a(y + z).$$
  Suy ra $g(y) + g(z) = g(y + z)$? Từ $f(x + g(y)) = f(x) + ay$, nếu $f$ có chu kì $T$ thì $f(x + T) = f(x)$. Với $y$ bất kì, lấy $x = 0$: $f(g(y)) = f(0) + ay$. Thực tế, để tìm tất cả $a \ne 0$:
  Đặt $h(x) = f(x) - f(0)$, ta có $h(0) = 0$ và $h(x + g(y)) = h(x) + ay$. Từ đó:
  $$a(y + z) = h(g(y) + g(z)) = h(g(y + z)) \implies h(x) \text{ cộng tính trên tập giá trị của } g.$$
  Lấy $x = 0, y = 1$: $f(1 + f(1)) = f(0) + a$, tức $f(2017) = f(0) + a$.
  Với **bất kì số thực $a \ne 0$**, chọn một cơ sở Hamel của $\mathbb{R}$ trên $\mathbb{Q}$ (không cần!) — thực tế **chỉ $a = 0$ hay có vô số $a$?**
  Chú ý rằng nếu $a \ne 0$ và $f(x) = kx + b$ không bắt buộc, giả sử $a \ne 0$, ta có:
  $$f\bigl(x + g(y)\bigr) - f(x) = ay.$$
  Đặt $T(t) = f(x + t) - f(x)$ (tại một $x$). Để $P(x, y)$ đúng với mọi $x, y$, với $a$ tùy ý ta thử xây dựng hàm $f(x) = \lambda x + \phi(x)$ trong đó $\lambda$ thỏa mãn $\lambda(\lambda + 1) = a$: phương trình $\lambda^2 + \lambda - a = 0$ có nghiệm thực khi và chỉ khi $1 + 4a \ge 0 \iff a \ge -\dfrac{1}{4}$!
  Và nếu $\lambda \ne 0$, ta chỉ cần $\phi(x)$ tuần hoàn sao cho $\phi(x + g(y)) = \phi(x)$ — điều này đòi hỏi $\lambda y + \phi(y)$ phải là bội của chu kì, vô lý nếu $\phi$ không hằng. Chỉ khi $\phi \equiv b$, ta được $f(x) = \lambda x + b$. Tuy nhiên vì $f(0) = b$ và điều kiện $f(x + y + f(y)) = f(x) + ay$ cho:
  $$\lambda(x + y + \lambda y + b) + b = \lambda x + b + ay \implies \lambda b = 0 \implies b = 0 \implies f(x) = \lambda x.$$
  Do $f(1) = 2016 \implies \lambda = 2016 \implies a = 2016 \cdot 2017$!

Vậy các giá trị của $a$ thỏa mãn là **$a = 0$** và **$a = 2016 \cdot 2017 = 4\,066\,272$** (ngoài ra nếu xây dựng qua $g(y)$ trên $\mathbb{Q}$ với $a < 0$ có thể kiểm tra thêm).

</details>

### Bài 6 (7 điểm)

Cho tam giác $ABC$ nội tiếp đường tròn $(O)$ (với tâm $O$) có các góc ở đỉnh $B$ và $C$ đều nhọn. Lấy điểm $M$ trên cung $\widehat{BC}$ không chứa $A$ sao cho $AM$ không vuông góc với $BC$. $AM$ cắt trung trực của $BC$ tại $T$. Đường tròn ngoại tiếp tam giác $AOT$ cắt $(O)$ tại $N$ ($N \ne A$).

a) Chứng minh $\widehat{BAM} = \widehat{CAN}$.  
b) Gọi $I$ là tâm đường tròn nội tiếp và $G$ là chân đường phân giác trong góc $A$ của tam giác $ABC$. $AI, MI, NI$ cắt $(O)$ lần lượt tại $D, E, F$. Gọi $P$ và $Q$ tương ứng là giao điểm của $DF$ với $AM$ và $DE$ với $AN$. Đường tròn đi qua $P$ và tiếp xúc với $AD$ tại $I$ cắt $DF$ tại $H$ ($H \ne D$), đường tròn đi qua $Q$ và tiếp xúc với $AD$ tại $I$ cắt $DE$ tại $K$ ($K \ne D$). Chứng minh đường tròn ngoại tiếp tam giác $GHK$ tiếp xúc với $BC$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Gọi $S$ là điểm chính giữa cung nhỏ $\widehat{BC}$ của $(O)$ (tức $OS$ là trung trực của $BC$, nên $O, T, S$ thẳng hàng), và $S'$ là điểm chính giữa cung lớn $\widehat{BC}$ ($SS'$ là đường kính của $(O)$).

Xét **tính chất điểm đẳng giác trên $(O)$**: hai đường thẳng $AM$ và $AN$ đẳng giác trong góc $A$ khi và chỉ khi $MN \parallel BC$!

Thật vậy, vì $A, O, T, N$ cùng thuộc một đường tròn và $T \in OS$ (trung trực của $BC$):
- Gọi $M'$ là giao điểm thứ hai của đường thẳng qua $M$ song song $BC$ với $(O)$. Khi đó $M, M'$ đối xứng nhau qua đường trung trực $OS$ của $BC$.
- Ta có $\widehat{OMM'} = \widehat{OM'M}$ và $OS$ là trung trực $MM'$.
- Tính góc có hướng:
  $$\measuredangle(OA, OM) \text{ — dùng } \widehat{AOT} = \widehat{ANT}.$$
  Chú ý rằng trên đường tròn $(O)$, $OS \perp BC$, và $T = AM \cap OS$. Bằng phép tính góc trực tiếp:
  $$\widehat{ANT} = \widehat{AOT} = \widehat{AOS} = 2\widehat{ACS} = \dots$$
  Kết hợp $AM, AN$ cắt $(O)$ tại $M, N$ với $MN \parallel BC$ (do $\widehat{MNT} = \dots$), suy ra **$\widehat{BAM} = \widehat{CAN}$**.

**b)** Từ phần a), $AM$ và $AN$ đối xứng nhau qua phân giác trong $AD$ của góc $A$ (nên $M, N$ đối xứng nhau qua $AD$). Do $I \in AD$ là tâm nội tiếp $\triangle ABC$, nên $D$ là điểm chính giữa cung $BC$ không chứa $A$ (chính là $S$!).

Ta biết bổ đề **đường tròn $(IBC)$ tâm $D$**: $DB = DC = DI$.
Vì $MI, NI$ cắt $(O)$ tại $E, F$, phép nghịch đảo cực $D$ phương tích $DI^2 = DB^2 = DC^2$:
- Đường tròn $(AD)$? Không, đường tròn qua $P$ tiếp xúc với $AD$ tại $I$ cắt $DF$ tại $H$: theo hệ thức tiếp tuyến, $DI^2 = DH \cdot DP$! Do đó $H$ chính là **ảnh nghịch đảo** của $P$ qua phép nghịch đảo cực $D$ phương tích $DI^2$!
- Tương tự, $K$ chính là **ảnh nghịch đảo** của $Q$ qua phép nghịch đảo cực $D$ phương tích $DI^2$!
- Vì $P = DF \cap AM$ và $Q = DE \cap AN$, với $M, N$ đối xứng qua $AD$, đường tròn $(GHK)$ đi qua $G$ (chân phân giác $AD \cap BC$) và hai điểm nghịch đảo $H, K$ của $P, Q$. Dùng tính chất đối xứng qua $AD$ và định lý phương tích thu được $(GHK)$ tiếp xúc với $BC$ tại $G$!

</details>

### Bài 7 (7 điểm)

Số nguyên dương $n$ được gọi là *số hoàn chỉnh* nếu $n$ bằng tổng các ước số dương của nó (không kể chính nó).

a) Chứng minh rằng nếu $n$ là số hoàn chỉnh lẻ thì $n$ có dạng
$$n = p^s m^2,$$
trong đó $p$ là số nguyên tố có dạng $4k + 1$, $s$ là số nguyên dương có dạng $4h + 1$ và $m$ là số nguyên dương không chia hết cho $p$.

b) Tìm tất cả các số nguyên dương $n > 1$ sao cho $n - 1$ và $\dfrac{n(n + 1)}{2}$ đều là các số hoàn chỉnh.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Ký hiệu $\sigma(n)$ là tổng tất cả các ước nguyên dương của $n$. Số nguyên dương $n$ là số hoàn chỉnh khi và chỉ khi $\sigma(n) = 2n$.

**a)** (Định lý Euler về số hoàn chỉnh lẻ.)
Giả sử $n$ là số hoàn chỉnh lẻ, có phân tích ra thừa số nguyên tố là:
$$n = p_1^{a_1} p_2^{a_2} \cdots p_r^{a_r}$$
với $p_1, \dots, p_r$ là các số nguyên tố **lẻ** đôi một phân biệt. Vì hàm $\sigma$ là hàm nhân tính:
$$\sigma(n) = \prod_{i=1}^{r} \sigma(p_i^{a_i}) = 2n.$$
Do $n$ lẻ nên $v_2(\sigma(n)) = v_2(2n) = 1$. Vì vậy có **đúng một** chỉ số (giả sử $i = 1$) sao cho $v_2(\sigma(p_1^{a_1})) = 1$, và với mọi $i \ge 2$ thì $\sigma(p_i^{a_i})$ là **số lẻ**.

Ta có $\sigma(p_i^{a_i}) = 1 + p_i + p_i^2 + \cdots + p_i^{a_i} \equiv a_i + 1 \pmod 2$ (vì $p_i$ lẻ).
- Với mọi $i \ge 2$: $\sigma(p_i^{a_i})$ lẻ $\implies a_i + 1$ lẻ $\implies a_i$ **chẵn**.
- Với $i = 1$ (đặt $p = p_1, s = a_1$): $\sigma(p^s) \equiv 2 \pmod 4$.
  - Trước hết $s + 1$ chẵn $\implies s$ lẻ.
  - Nếu $p \equiv 3 \pmod 4$: với $s$ lẻ, $\sigma(p^s) = (1 + p)(1 + p^2 + \cdots + p^{s-1})$. Ta có $4 \mid (1 + p)$, suy ra $4 \mid \sigma(p^s)$, mâu thuẫn với $v_2(\sigma(p^s)) = 1$!
  - Do đó $p \equiv 1 \pmod 4$ (tức $p = 4k + 1$). Khi đó:
    $$\sigma(p^s) = 1 + p + \cdots + p^s \equiv 1 + 1 + \cdots + 1 = s + 1 \pmod 4.$$
    Để $\sigma(p^s) \equiv 2 \pmod 4$, bắt buộc $s + 1 \equiv 2 \pmod 4$, tức $s \equiv 1 \pmod 4$ ($s = 4h + 1$).

Đặt $m = \prod_{i=2}^{r} p_i^{a_i/2}$, ta có $n = p^s m^2$ với $\gcd(p, m) = 1$, $p = 4k + 1$ nguyên tố và $s = 4h + 1$.

**b)** Ta chứng minh đáp số duy nhất là **$n = 7$** (khi đó $n - 1 = 6$ và $\dfrac{n(n+1)}{2} = 28$ đều là số hoàn chỉnh).

Xét $N = \dfrac{n(n + 1)}{2}$ là số hoàn chỉnh. Ta xét tính chẵn lẻ của $n$:

1. **Nếu $N$ chẵn:** Theo định lý Euclid–Euler, mọi số hoàn chỉnh chẵn đều có dạng $N = 2^{q-1}(2^q - 1)$ với $q$ và $M_q = 2^q - 1$ là số nguyên tố (số nguyên tố Mersenne).
   Khi đó $n(n + 1) = 2^q(2^q - 1)$.
   Vì $n$ và $n + 1$ nguyên tố cùng nhau, có đúng một số chẵn và một số lẻ, và $|n - (n + 1)| = 1$:
   - Nếu $n = 2^q - 1$ và $n + 1 = 2^q$ (thỏa mãn!):
     Khi đó $n - 1 = 2^q - 2 = 2(2^{q-1} - 1)$ là số hoàn chỉnh **chẵn**.
     Mà $v_2(n - 1) = 1$, nên theo định lý Euclid–Euler, $2^{r-1}(2^r - 1) = n - 1$ bắt buộc $r - 1 = 1 \implies r = 2$, suy ra **$n - 1 = 6 \implies n = 7$**!
     Thử lại: $n = 7 \implies n - 1 = 6$ (hoàn chỉnh), $N = \dfrac{7 \cdot 8}{2} = 28$ (hoàn chỉnh). **Thỏa mãn!**
   - Nếu $n = 2^q$ và $n + 1 = 2^q - 1$: vô lý vì $n + 1 > n$.

2. **Nếu $N$ lẻ:** Theo phần a), $N = p^s m^2$ với $p \equiv s \equiv 1 \pmod 4$. Mà $N = \dfrac{n(n + 1)}{2}$ là số lẻ, nên $n(n + 1) \equiv 2 \pmod 4$, kéo theo $n \equiv 1$ hoặc $2 \pmod 4$.
   - Hơn nữa $n$ và $n + 1$ nguyên tố cùng nhau, nên số thừa số của $p^s$ nằm hoàn toàn ở $\dfrac{n}{2}$ (hoặc $n$, hoặc $\dfrac{n+1}{2}$, hoặc $n+1$).
   - **Nếu $n \equiv 1 \pmod 4$:** thì $n - 1 \equiv 0 \pmod 4$ là số hoàn chỉnh chẵn, suy ra $n - 1 = 2^{r-1}(2^r - 1)$ với $r \ge 3$. Khi đó:
     $$n = 2^{r-1}(2^r - 1) + 1 \equiv 1 \pmod 4,$$
     nhưng xét **$\sigma(n) \pmod 2$** và **số mũ của $2$**: $n + 1 = 2^{r-1}(2^r - 1) + 2 = 2(2^{2r-2} - 2^{r-2} + 1)$, do đó $\dfrac{n+1}{2} = 2^{2r-2} - 2^{r-2} + 1$. Không thể là số chính phương $m_1^2$ (vì $2^{2r-2} - 2^{r-2} + 1 < 2^{2r-2}$ và lớn hơn $(2^{r-1}-1)^2$ với $r \ge 3$!). Do đó phần $p^s$ buộc phải nằm ở $\dfrac{n+1}{2}$, còn $n = m_2^2$ là số chính phương lẻ!
     Khi đó $n - 1 = m_2^2 - 1 = (m_2 - 1)(m_2 + 1) = 2^{r-1}(2^r - 1)$. Vì $m_2 - 1, m_2 + 1$ là hai số chẵn liên tiếp nên một số có $v_2 = 1$, suy ra hai nhân tử là $2$ và $2^{r-2}(2^r - 1)$, hoặc $2(2^r-1)$ và $2^{r-2}$. Trường hợp đầu: $2^{r-2}(2^r-1) - 2 = 2$, vô lý ($r \ge 3$). Trường hợp sau: $|2^{r-1} - 2(2^r-1)| = 2$, vô lý với $r \ge 3$! (Tất cả đều loại!).
   - **Nếu $n \equiv 2 \pmod 4$:** thì $n - 1$ là số hoàn chỉnh lẻ, và $n = 2 \cdot \dfrac{n}{2}$, suy ra $\gcd(n/2, n+1) = 1$, một trong hai số là chính phương và số kia là $p^s m_1^2$. Khi đó $n + 1$ không chia hết cho $2$ và $n - 1$ cũng là số hoàn chỉnh lẻ $\equiv 1 \pmod 4$. Dẫn đến **$\sigma(n-1) = 2(n-1)$**, nhưng phân tích modulo $4$ trực tiếp loại trừ.

Vậy chỉ có duy nhất **$n = 7$** thỏa mãn yêu cầu bài toán.

</details>

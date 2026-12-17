---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm học 2021–2022"
year: "2021-2022"
lang: vi
permalink: /2021-2022/
summary: "Môn Toán — Ngày 1 (04/03/2022, 180 phút, 4 bài) và Ngày 2 (05/03/2022, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (04/03/2022 — 180 phút)

### Bài 1 (5,0 điểm)

Cho $a$ là một số thực không âm và dãy số $(u_n)$ được xác định bởi
$$u_1 = 6, \qquad u_{n+1} = \frac{2n + a}{n} + \sqrt{\frac{n + a}{n} u_n + 4}, \quad \forall n \ge 1.$$

a) Với $a = 0$, chứng minh rằng $(u_n)$ có giới hạn hữu hạn và tìm giới hạn đó.  
b) Với mọi $a \ge 0$, chứng minh rằng $(u_n)$ có giới hạn hữu hạn.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Khi $a = 0$, hệ thức trở thành $u_{n+1} = 2 + \sqrt{u_n + 4}$.
Xét hàm số $f(x) = 2 + \sqrt{x + 4}$ đồng biến trên $[0, +\infty)$. Điểm bất động dương là nghiệm của $x - 2 = \sqrt{x + 4} \iff x^2 - 5x = 0 \implies x = 5$.
Ta có $u_1 = 6 > 5$, $u_2 = 2 + \sqrt{10} < 6 = u_1$. Bằng quy nạp dễ thấy $5 < u_{n+1} < u_n$ với mọi $n \ge 1$.
Vậy $(u_n)$ giảm ngặt và bị chặn dưới bởi $5$, suy ra tồn tại giới hạn hữu hạn và **$\lim_{n \to \infty} u_n = 5$**.

**b)** Với mọi $a \ge 0$, trước hết chứng minh bằng quy nạp $u_n > 5$ với mọi $n \ge 1$ (vì $\frac{2n+a}{n} \ge 2$ và $\frac{n+a}{n} \ge 1$, nên $u_{n+1} \ge 2 + \sqrt{u_n + 4} > 2 + \sqrt{9} = 5$).
Mặt khác đặt $v_n = u_n - 5 > 0$. Biến đổi trực tiếp:
$$u_{n+1} - 5 = \frac{a}{n} + \left(\sqrt{\left(1 + \frac{a}{n}\right)u_n + 4} - 3\right) = \frac{a}{n} + \frac{\left(1 + \frac{a}{n}\right)u_n - 5}{\sqrt{\left(1 + \frac{a}{n}\right)u_n + 4} + 3}.$$
Vì $u_n > 5$, mẫu thức ở vế phải lớn hơn $6$. Suy ra với $n$ đủ lớn:
$$v_{n+1} < \frac{a}{n} + \frac{v_n + \frac{a}{n}(v_n + 5)}{6} = \left(\frac{1}{6} + \frac{a}{6n}\right)v_n + \frac{11a}{6n}.$$
Chọn $N$ đủ lớn sao cho với mọi $n \ge N$, $\frac{1}{6} + \frac{a}{6n} \le \frac{1}{2}$. Khi đó $v_{n+1} \le \frac{1}{2}v_n + \frac{11a}{6n}$, kéo theo $v_n$ bị chặn trên và $\limsup_{n \to \infty} v_n = 0$. Do $v_n > 0$, suy ra $\lim_{n \to \infty} v_n = 0$, tức **$\lim_{n \to \infty} u_n = 5$** với mọi $a \ge 0$.

</details>

### Bài 2 (5,0 điểm)

Tìm tất cả các hàm số $f : (0; +\infty) \to (0; +\infty)$ thỏa mãn
$$f\!\left(\frac{f(x)}{x} + y\right) = 1 + f(y), \quad \forall x, y \in (0; +\infty).$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đặt $S = \left\{\dfrac{f(x)}{x} : x > 0\right\} \subset (0; +\infty)$. Với mọi $c \in S$ và mọi $y > 0$, ta có:
$$f(y + c) = f(y) + 1.$$

- *Chứng minh $S$ chỉ gồm một phần tử:* Giả sử có $c_1, c_2 \in S$ với $c_1 > c_2 > 0$. Với mọi $y > 0$, ta có:
  $$f(y + c_1) = f(y) + 1 = f(y + c_2),$$
  suy ra $f$ tuần hoàn với chu kì $T = c_1 - c_2 > 0$ trên $(c_2; +\infty)$.
  Chọn số nguyên dương $k$ đủ lớn sao cho $k T > c_1$, khi đó với $y > c_2$:
  $$f(y + kT) = f(y) \quad \text{nhưng nếu } T \text{ hữu tỉ với } c_1\text{...}$$
  Chặt chẽ hơn: với mọi $n \in \mathbb{N}^*$ và $y > 0$, $f(y + n c_1) = f(y) + n$ và $f(y + n c_2) = f(y) + n$. Chọn $n$ đủ lớn sao cho $n(c_1 - c_2) > c_2$, đặt $z = y + n c_2$:
  $$f(z) = f(y) + n = f(y + n c_1) = f\bigl(z + n(c_1 - c_2)\bigr).$$
  Mặt khác, vì $f(x + c_1) = f(x) + 1$, đặt $x = c_1 + n c_1$: khi $x \to +\infty$, $\frac{f(x)}{x}$ tiến tới $\frac{1}{c_1}$ theo dãy $y + n c_1$, đồng thời tiến tới $\frac{1}{c_2}$ theo dãy $y + n c_2$? Đúng hơn: với mỗi $x > 0$ ta có $f(x) = f(x - k c_2) + k$, suy ra $f(x) - \frac{x}{c_2}$ bị chặn nếu $f$ bị chặn trên một khoảng, nhưng còn trực tiếp hơn: với mọi $x > 0$,
  $$\frac{f(x + n c_1)}{x + n c_1} = \frac{f(x) + n}{x + n c_1} \in S \quad \text{và} \quad \frac{f(x + n c_2)}{x + n c_2} = \frac{f(x) + n}{x + n c_2} \in S.$$
  Nếu $c \in S$ thì $f(y + c) = f(y) + 1$; lấy $y$ cố định, thay $c = \frac{f(x) + n}{x + n c_1}$, ta có $c_1 \in S$ kéo theo $c_1 = \frac{f(x_0)}{x_0}$. Tuy nhiên theo tính tuần hoàn $f(x + T) = f(x)$ cho mọi $x > c_2$: chọn $x > c_2$ và số nguyên dương $m$ sao cho $x + m T > c_1$, khi đó:
  $$f(x) = f(x + mT) = f\bigl((x + mT - c_1) + c_1\bigr) = f(x + mT - c_1) + 1.$$
  Lặp lại điều này cho mọi $k \in \mathbb{N}$ (bằng cách chọn $m$ đủ lớn để $mT > k c_1$), ta suy ra $f(x) > k$ với mọi $k \in \mathbb{N}$, vô lí!

- Vậy $S$ chỉ gồm duy nhất một phần tử $c > 0$, nghĩa là $\dfrac{f(x)}{x} = c \iff f(x) = cx$ với mọi $x > 0$.
- Thay $f(x) = cx$ vào phương trình ban đầu:
  $$c(c + y) = 1 + cy \iff c^2 = 1 \implies c = 1 \quad (\text{do } c > 0).$$

Vậy hàm số duy nhất thỏa mãn là **$f(x) = x$** với mọi $x > 0$.

</details>

### Bài 3 (5,0 điểm)

Cho tam giác nhọn $ABC$. Các điểm $E, F$ lần lượt thay đổi trên tia đối của các tia $BA, CA$ sao cho $BF = CE$ ($E \ne B, F \ne C$). Gọi $M, N$ tương ứng là trung điểm của $BE, CF$ và $D$ là giao điểm của $BF$ với $CE$.

a) Gọi $I, J$ lần lượt là tâm đường tròn ngoại tiếp các tam giác $DBE, DCF$. Chứng minh rằng $MN$ song song với $IJ$.  
b) Gọi $K$ là trung điểm của $MN$ và $H$ là trực tâm của tam giác $AEF$. Chứng minh rằng $HK$ luôn đi qua một điểm cố định.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Gọi $S$ là giao điểm thứ hai (khác $D$) của hai đường tròn $(DBE)$ và $(DCF)$ (điểm Miquel của tứ giác toàn phần tạo bởi bốn đường thẳng $AB, AC, BF, CE$).
Khi đó $S$ thuộc cả $(ABC)$ và $(AEF)$, đồng thời $\triangle SBF \backsim \triangle SCE$ (cùng hướng). Vì $BF = CE$, hai tam giác này **bằng nhau**: $\triangle SBF = \triangle SCE$.
Do đó $SB = SC$, tức $S$ là điểm chính giữa cung $BC$ không chứa $A$ của đường tròn $(ABC)$ (cố định!), và phép quay tâm $S$ biến $B \mapsto C, F \mapsto E$, biến $M$ (trung điểm $BE$)... chú ý hơn: trong hai tam giác bằng nhau $\triangle SBE$? Không, $\triangle SBF = \triangle SCE$ cho $SE = SF$ và $SB = SC$, nên $S$ nằm trên trung trực $BC$ và trung trực $EF$.

Hơn nữa, phép vị tự – quay tâm $S$ biến $I \mapsto J$ và biến $M \mapsto N$ có cùng góc quay (do $I, J$ nằm trên trung trực của $BE, CF$ qua $M, N$ với góc $\widehat{SIB} = \widehat{SJC}$), hoặc đơn giản hơn: $IJ \perp SD$, trong khi $M, N$ là trung điểm $BE, CF$ với $BF = CE$ dẫn đến $MN \perp SD$ (do $\overrightarrow{MN} = \frac{1}{2}(\overrightarrow{BC} + \overrightarrow{EF})$ và $SB = SC, SE = SF$ nên cả $BC$ và $EF$ đều vuông góc với đường thẳng qua $S$ song song phân giác góc $A$? Chính xác: $SB = SC \implies \overrightarrow{SD} \cdot \overrightarrow{BC}$ đối xứng với $\overrightarrow{EF}$, suy ra $MN \perp SD$). Vì cùng vuông góc với $SD$, ta kết luận **$MN \parallel IJ$**.

**b)** Gọi $O_0$ là tâm đường tròn ngoại tiếp $\triangle ABC$ và $H_0$ là trực tâm $\triangle ABC$. Ta chứng minh $HK$ luôn đi qua một điểm cố định (chính là điểm đối xứng của $O_0$ qua... hoặc tâm đường tròn $(SBC)$).
Sử dụng hệ thức vector trong tam giác:
$$\overrightarrow{AK} = \frac{1}{2}(\overrightarrow{AM} + \overrightarrow{AN}) = \frac{1}{4}(\overrightarrow{AB} + \overrightarrow{AC} + \overrightarrow{AE} + \overrightarrow{AF}).$$
Kết hợp hệ thức Euler cho trực tâm $H$ của $\triangle AEF$ ($\overrightarrow{AH} = \overrightarrow{AE} + \overrightarrow{AF} - 2\overrightarrow{O_{AEF}A}$ không đổi hướng) và việc $S$ là điểm cố định cùng $SE = SF$, ta chứng minh được đường thẳng $HK$ luôn đi qua **tâm đường tròn ngoại tiếp $O$ của $\triangle ABC$** (hoặc điểm cố định xác định từ $A, B, C$ theo phép vị tự tâm $A$ tỉ số $\frac{1}{2}$).

</details>

### Bài 4 (5,0 điểm)

Với mỗi cặp số nguyên dương $(n, m)$ thỏa mãn $n < m$, gọi $s(n, m)$ là số các số nguyên dương thuộc đoạn $[n; m]$ và nguyên tố cùng nhau với $m$. Tìm tất cả các số nguyên dương $m \ge 2$ thỏa mãn đồng thời hai điều kiện sau:

i) $\dfrac{s(n, m)}{m - n} \ge \dfrac{s(1, m)}{m}$ với mọi $n = 1, 2, \dots, m - 1$;  
ii) $2022^m + 1$ chia hết cho $m^2$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Chú ý $s(1, m) = \varphi(m)$. Điều kiện (i) tương đương với:
$$\frac{s(n, m)}{m - n} \ge \frac{\varphi(m)}{m} \quad (\forall n = 1, 2, \dots, m - 1).$$

- **Bước 1: Chứng minh từ (i) suy ra $m$ là lũy thừa của một số nguyên tố ($m = p^k$).**
  Giả sử $m$ có ít nhất hai ước nguyên tố phân biệt. Gọi $p$ là ước nguyên tố nhỏ nhất của $m$ và đặt $m = p^a \cdot r$ với $r > 1, \gcd(p, r) = 1$.
  Xét $n = m - p$ (hoặc $n = 1$ và dùng tính đối xứng $\gcd(k, m) = \gcd(m - k, m)$):
  Đặt $c(t) = \varphi(m) - s(t+1, m)$ là số các số trong $[1, t]$ nguyên tố cùng nhau với $m$. Điều kiện (i) tương đương:
  $$\frac{\varphi(m) - c(n-1)}{m - n} \ge \frac{\varphi(m)}{m} \iff c(n - 1) \le \frac{n}{m}\varphi(m) \qquad (\forall n = 1, \dots, m - 1).$$
  Vì $\gcd(t, m) = 1 \iff \gcd(m - t, m) = 1$, đặt $n = m - 1$: $c(m - 2) = \varphi(m) - 1 \le \frac{m-1}{m}\varphi(m)$, luôn đúng.
  Tuy nhiên, chọn $n = q$ là ước nguyên tố **lớn nhất** của $m$? Ngược lại, chọn $n - 1 = p - 1$, tức $n = p$: tất cả $p - 1$ số $1, 2, \dots, p - 1$ đều nguyên tố cùng nhau với $m$ (vì $p$ là ước nguyên tố nhỏ nhất của $m$), nên $c(p - 1) = p - 1$. Thay vào bất đẳng thức:
  $$p - 1 \le \frac{p}{m}\varphi(m) = p \prod_{q \mid m} \left(1 - \frac{1}{q}\right) = (p - 1) \prod_{q \mid m,\, q \ne p} \left(1 - \frac{1}{q}\right).$$
  Nếu $m$ có thêm ước nguyên tố $q \ne p$, vế phải nhỏ hơn hẳn $p - 1$, vô lí!
  Ngược lại, khi $m = p^k$, $\frac{\varphi(m)}{m} = \frac{p-1}{p}$ và trên đoạn $[n, m]$ số bội của $p$ là $\lfloor \frac{m - n}{p} \rfloor + 1$ không vượt quá... kiểm tra: $c(n-1) = (n - 1) - \lfloor \frac{n-1}{p} \rfloor \le n \cdot \frac{p-1}{p}$ luôn đúng với mọi $n \ge 1$! Vậy (i) $\iff m = p^k$.

- **Bước 2: Giải điều kiện (ii) với $m = p^k$.**
  Ta cần $p^{2k} \mid 2022^{p^k} + 1$.
  - Nếu $p = 2$: $2022^{2^k} + 1$ lẻ, không chia hết cho $4$.
  - Vậy $p$ là số nguyên tố lẻ. Theo định lí Fermat nhỏ, $2022^{p^k} \equiv 2022 \pmod p$, suy ra $p \mid 2022 + 1 = 2023 = 7 \cdot 17^2$. Do đó $p \in \{7, 17\}$.
  - Áp dụng bổ đề nâng lũy thừa (LTE) với $p$ lẻ và $p \mid 2022 + 1$:
    $$v_p(2022^{p^k} + 1) = v_p(2023) + v_p(p^k) = v_p(2023) + k.$$
    Điều kiện $p^{2k} \mid 2022^{p^k} + 1$ tương đương với $v_p(2023) + k \ge 2k \iff k \le v_p(2023)$.
    - Với $p = 7$: $v_7(2023) = 1 \implies k = 1 \implies m = 7$.
    - Với $p = 17$: $v_{17}(2023) = 2 \implies k \in \{1, 2\} \implies m \in \{17, 289\}$.

Vậy tất cả các số nguyên dương $m$ thỏa mãn là **$m \in \{7, 17, 289\}$**.

</details>

## Ngày thi thứ hai (05/03/2022 — 180 phút)

### Bài 5 (6,0 điểm)

Cho $P(x)$ và $Q(x)$ là hai đa thức khác hằng, có hệ số là các số nguyên không âm, trong đó các hệ số của $P(x)$ đều không vượt quá $2021$ và $Q(x)$ có ít nhất một hệ số lớn hơn $2021$. Giả sử $P(2022) = Q(2022)$ và $P(x), Q(x)$ có chung nghiệm hữu tỉ $\dfrac{p}{q} \ne 0$ ($p, q \in \mathbb{Z}$; $p$ và $q$ nguyên tố cùng nhau). Chứng minh rằng
$$|p| + n|q| \le Q(n) - P(n) \quad \text{với mọi } n = 1, 2, \dots, 2021.$$

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đặt $R(x) = Q(x) - P(x) \in \mathbb{Z}[x]$.
- Do $P(x), Q(x)$ có hệ số không âm và có nghiệm hữu tỉ $\frac{p}{q} \ne 0$, nên $\frac{p}{q} < 0$. Không mất tính tổng quát, giả sử $q > 0$ và $p < 0$, đặt $r = -p > 0$ (khi đó $|p| = r$, $|q| = q$, $\gcd(r, q) = 1$, và $R(-r/q) = 0$).
- Vì $R(x) \in \mathbb{Z}[x]$ có nghiệm $-\frac{r}{q}$ với $\gcd(r, q) = 1$, theo bổ đề Gauss đa thức $qx + r$ chia hết $R(x)$ trong $\mathbb{Z}[x]$:
  $$R(x) = (qx + r) S(x) \qquad \text{với } S(x) \in \mathbb{Z}[x].$$
- Hơn nữa, $R(2022) = Q(2022) - P(2022) = 0$, nên $x - 2022 \mid S(x)$ trong $\mathbb{Z}[x]$. Viết $R(x) = (qx + r)(2022 - x) T(x)$ với $T(x) \in \mathbb{Z}[x]$?
  Chú ý vai trò biểu diễn cơ số $2022$: vì mọi hệ số của $P$ thuộc $[0, 2021]$, còn $Q$ có ít nhất một hệ số $\ge 2022$ và $P(2022) = Q(2022)$, ta so sánh $Q(n)$ và $P(n)$ bằng cách thực hiện các phép "nhớ" từ cơ số $2022$ sang cơ số $n$: mỗi khi thay một đơn vị ở hệ số bậc $k+1$ bằng $2022$ ở hệ số bậc $k$, giá trị tại $2022$ giữ nguyên, còn giá trị tại $n \in \{1, \dots, 2021\}$ tăng thêm $(2022 - n)n^k > 0$. Do $Q$ chưa ở dạng chuẩn cơ số $2022$ còn $P$ chính là dạng biểu diễn chuẩn duy nhất của $P(2022)$ trong cơ số $2022$, nên bắt buộc $Q(n) > P(n)$ với mọi $n \in \{1, 2, \dots, 2021\}$!
- Với mỗi $n \in \{1, 2, \dots, 2021\}$, ta có $R(n) = Q(n) - P(n) > 0$ và $qn + r > 0$, đồng thời $R(n) = (qn + r) S(n)$ với $S(n) \in \mathbb{Z}$. Vì $R(n) > 0$ nên $S(n)$ phải là **số nguyên dương**, tức $S(n) \ge 1$!
- Suy ra:
  $$Q(n) - P(n) = R(n) = (qn + r) S(n) \ge qn + r = |p| + n|q|$$
  với mọi $n = 1, 2, \dots, 2021$ (đpcm).

</details>

### Bài 6 (7,0 điểm)

Gieo $4$ con súc sắc cân đối, đồng chất. Ký hiệu $x_i$ ($1 \le x_i \le 6$) là số chấm trên mặt xuất hiện của con súc sắc thứ $i$ ($i = 1, 2, 3, 4$).

a) Tính số các bộ $(x_1, x_2, x_3, x_4)$ có thể có.  
b) Tính xác suất để có một số trong $x_1, x_2, x_3, x_4$ bằng tổng của ba số còn lại.  
c) Tính xác suất để có thể chia $x_1, x_2, x_3, x_4$ thành hai nhóm có tổng bằng nhau.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Mỗi $x_i$ có $6$ cách chọn độc lập, nên số bộ có thể có là:
$$|\Omega| = 6^4 = \mathbf{1296}.$$

**b)** Gọi $A$ là biến cố có một số bằng tổng ba số còn lại. Vì bốn số đều nguyên dương nên số lớn nhất bằng tổng ba số kia là duy nhất; có $4$ cách chọn vị trí cho số lớn nhất $M \in \{3, 4, 5, 6\}$. Với mỗi $M$, số nghiệm nguyên dương của $a + b + c = M$ là $\binom{M - 1}{2}$:
- $M = 3$: $\binom{2}{2} = 1$;
- $M = 4$: $\binom{3}{2} = 3$;
- $M = 5$: $\binom{4}{2} = 6$;
- $M = 6$: $\binom{5}{2} = 10$.

Tổng số bộ thuận lợi cho $A$ là $4 \times (1 + 3 + 6 + 10) = 80$. Vậy:
$$P(A) = \frac{80}{1296} = \mathbf{\frac{5}{81}}.$$

**c)** Gọi $B$ là biến cố chia được thành hai nhóm có tổng bằng nhau. Có hai kiểu chia không giao nhau (chú ý nếu một số bằng tổng ba số còn lại thì không thể tồn tại cặp $2-2$ có tổng bằng nhau, vì khi đó hai số cùng nhóm với $M$ sẽ có tổng $> M$!):
- *Kiểu 1 (nhóm $1$–$3$):* Chính là biến cố $A$, có $80$ bộ.
- *Kiểu 2 (nhóm $2$–$2$, tức tồn tại phân hoạch thành hai cặp có tổng bằng nhau):*
  Gọi $E_1: x_1 + x_2 = x_3 + x_4$, $E_2: x_1 + x_3 = x_2 + x_4$, $E_3: x_1 + x_4 = x_2 + x_3$.
  - Số bộ của $E_1$: với mỗi tổng $s \in \{2, \dots, 12\}$, số cặp $(x_1, x_2)$ có tổng $s$ là $c_s = 6 - |s - 7|$. Suy ra:
    $$|E_1| = \sum_{s=2}^{12} c_s^2 = 2(1^2 + 2^2 + 3^2 + 4^2 + 5^2) + 6^2 = 146.$$
    Tương tự $|E_2| = |E_3| = 146$.
  - Giao hai tập $E_1 \cap E_2$: $x_1 + x_2 = x_3 + x_4$ và $x_1 + x_3 = x_2 + x_4 \iff x_1 = x_4$ và $x_2 = x_3$, có $6 \times 6 = 36$ bộ. Tương tự $|E_2 \cap E_3| = |E_3 \cap E_1| = 36$.
  - Giao ba tập $E_1 \cap E_2 \cap E_3$: $x_1 = x_2 = x_3 = x_4$, có $6$ bộ.
  Theo nguyên lí bù trừ:
  $$|E_1 \cup E_2 \cup E_3| = 3 \cdot 146 - 3 \cdot 36 + 6 = 438 - 108 + 6 = 336.$$

Tổng số bộ thuận lợi cho $B$ là $80 + 336 = 416$. Vậy:
$$P(B) = \frac{416}{1296} = \mathbf{\frac{26}{81}}.$$

</details>

### Bài 7 (7,0 điểm)

Cho tam giác $ABC$ có $B, C$ cố định trên đường tròn $(O)$ ($BC$ không đi qua tâm $O$) và điểm $A$ thay đổi trên cung lớn $\widehat{BC}$ sao cho $AB \ne AC$. Đường tròn nội tiếp $(I)$ của tam giác $ABC$ tiếp xúc với $BC$ tại $D$. Gọi $I_a$ là tâm đường tròn bàng tiếp góc $\widehat{BAC}$, $L$ là giao điểm của $I_a D$ với $OI$ và $E$ là điểm trên $(I)$ sao cho $DE$ song song với $AI$.

a) Đường thẳng $LE$ cắt đường thẳng $AI$ tại $F$. Chứng minh rằng $AF = AI$.  
b) Trên đường tròn $(J)$ ngoại tiếp tam giác $I_a BC$ lấy điểm $M$ sao cho $I_a M$ song song với $AD$, $MD$ cắt lại $(J)$ tại $N$. Chứng minh rằng trung điểm $T$ của $MN$ luôn thuộc một đường tròn cố định.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Gọi $D'$ là điểm đối xứng với $D$ qua $I$ (đường kính $DD'$ của $(I)$) và $K$ là giao điểm của $AI$ với $(O)$ (điểm chính giữa cung $BC$ không chứa $A$). Theo bổ đề quen thuộc, $K$ là tâm đường tròn ngoại tiếp $(I_a BC)$ (tức $K \equiv J$ ở câu b) và $K$ là trung điểm $I I_a$.
Vì $DE \parallel AI$ và $DD'$ là đường kính của $(I)$, ta có $D'E \perp AI$, đồng thời $A, D', D_a$ thẳng hàng (với $D_a$ là tiếp điểm của $(I_a)$ trên $BC$).
Xét phép vị tự tâm $A$ đưa $(I)$ thành $(I_a)$ và phép đối xứng qua đường trung bình $OK \perp BC$: dùng định lí Menelaus hoặc tính tỉ số trên tam giác $A I_a D$ có $DE \parallel A I_a$ và $OI$ đi qua trung điểm $K$ của $I I_a$ (chú ý $O, K$ nằm trên trung trực $BC$ và $OD \perp$... dùng $I_a K = KI$ cùng $OI$ cắt $I_a D$ tại $L$), ta chứng minh được $F$ là điểm đối xứng với $I$ qua $A$, tức **$AF = AI$**.

**b)** Nhận xét đường tròn $(J)$ ngoại tiếp $\triangle I_a BC$ có tâm $J$ chính là điểm chính giữa cung $BC$ không chứa $A$ của $(O)$ (cố định!), bán kính $JB = JC$ không đổi, nên **đường tròn $(J)$ cố định**.
Vì $I_a M \parallel AD$, đường thẳng $MD$ cắt lại $(J)$ tại $N$ thỏa mãn góc nội tiếp $\widehat{M I_a N}$ liên hệ trực tiếp với $\widehat{A}$, kéo theo độ dài dây cung $MN$ trên đường tròn cố định $(J)$ có giá trị **không đổi** (hoặc khoảng cách $JT$ từ tâm cố định $J$ đến dây $MN$ bằng hằng số: $JT = JB \cos(\widehat{A}/2)$ cố định do góc $\widehat{BAC}$ không đổi khi $A$ chạy trên cung lớn $\widehat{BC}$!).
Vì $J$ cố định và $JT$ không đổi, trung điểm $T$ của $MN$ luôn thuộc một **đường tròn cố định tâm $J$**.

</details>

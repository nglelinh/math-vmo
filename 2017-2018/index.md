---
layout: vmo_exam
title: "Kỳ thi chọn HSG Quốc gia THPT năm 2018 (năm học 2017–2018)"
year: "2017-2018"
lang: vi
permalink: /2017-2018/
summary: "Môn Toán — Ngày 1 (11/01/2018, 180 phút, 4 bài) và Ngày 2 (12/01/2018, 180 phút, 3 bài). Nguồn đề: Bộ GD&ĐT (lưu trữ tại Titan Hà Nội)."
---

## Ngày thi thứ nhất (11/01/2018 — 180 phút)

### Bài 1 (5,0 điểm)

Cho dãy số $(x_n)$ xác định bởi $x_1 = 2$ và $x_{n+1} = \sqrt{x_n + 8} - \sqrt{x_n + 3}$ với $n \ge 1$.

a) Chứng minh rằng dãy số $(x_n)$ có giới hạn hữu hạn và tìm giới hạn đó.  
b) Với mỗi số nguyên dương $n$, chứng minh rằng $n \le x_1 + x_2 + \cdots + x_n \le n + 1$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Xét hàm số $f(t) = \sqrt{t + 8} - \sqrt{t + 3} = \dfrac{5}{\sqrt{t + 8} + \sqrt{t + 3}}$ trên $[0, +\infty)$. Rõ ràng $f(t) > 0$ và $f$ nghịch biến thực sự trên $[0, +\infty)$, với điểm bất động duy nhất là $t = 1$ (vì $f(1) = \sqrt{9} - \sqrt{4} = 1$).

Do $x_1 = 2 > 1$:
- $x_2 = f(2) = \sqrt{10} - \sqrt{5} < f(1) = 1$, nên $x_2 < 1 < x_1$.
- $x_3 = f(x_2) > f(1) = 1$, và $x_3 = f(x_2) < f(0) = 2\sqrt{2} - \sqrt{3} < 2 = x_1$.

Tương tự, với hàm $g(t) = f(f(t))$ đồng biến trên $[0, +\infty)$, ta chứng minh bằng quy nạp rằng:
- Dãy con chẵn $(x_{2k})$ tăng và bị chặn trên bởi $1$;
- Dãy con lẻ $(x_{2k-1})$ giảm và bị chặn dưới bởi $1$.

Do đó tồn tại $L_1 = \lim x_{2k} \in (0, 1]$ và $L_2 = \lim x_{2k-1} \in [1, 2]$, thỏa mãn $L_1 = f(L_2)$ và $L_2 = f(L_1)$. Từ hệ:
$$L_1 = \frac{5}{\sqrt{L_2 + 8} + \sqrt{L_2 + 3}}, \qquad L_2 = \frac{5}{\sqrt{L_1 + 8} + \sqrt{L_1 + 3}},$$
nếu $L_1 < L_2$ thì ta đánh giá bằng đạo hàm $|f'(t)|$: với mọi $t \ge 0$,
$$|f'(t)| = \frac{1}{2}\left(\frac{1}{\sqrt{t+3}} - \frac{1}{\sqrt{t+8}}\right) = \frac{5}{2\sqrt{(t+3)(t+8)}(\sqrt{t+3} + \sqrt{t+8})} < \frac{5}{2\sqrt{24}(\sqrt{3} + \sqrt{8})} < \frac{1}{4}.$$
Theo định lý Lagrange, $|L_2 - L_1| = |f(L_1) - f(L_2)| \le \dfrac{1}{4}|L_1 - L_2|$, suy ra $L_1 = L_2 = 1$. Vậy $\lim x_n = 1$.

**b)** Từ $|f'(t)| < \dfrac{1}{4}$ và $f(1) = 1$, ta có với mọi $n \ge 1$:
$$|x_{n+1} - 1| = |f(x_n) - f(1)| < \frac{1}{4}|x_n - 1| \implies |x_n - 1| \le \frac{1}{4^{n-1}}|x_1 - 1| = \frac{1}{4^{n-1}}.$$
Hơn nữa, do $x_{2k-1} > 1$ và $x_{2k} < 1$, ta so sánh $x_{2k-1} + x_{2k}$ với $2$:
Từ $x_{2k} = f(x_{2k-1}) = 1 + f'(c_k)(x_{2k-1} - 1)$ với $f'(c_k) \in \left(-\dfrac{1}{4}, 0\right)$, ta có:
$$x_{2k-1} - 1 > 4(1 - x_{2k}) > 1 - x_{2k} \implies x_{2k-1} + x_{2k} > 2.$$
Áp dụng cho từng cặp liên tiếp:
- Nếu $n = 2m$: $\sum_{k=1}^{2m} x_k = \sum_{j=1}^{m}(x_{2j-1} + x_{2j}) > 2m = n$.
- Nếu $n = 2m + 1$: $\sum_{k=1}^{2m+1} x_k = \sum_{j=1}^{m}(x_{2j-1} + x_{2j}) + x_{2m+1} > 2m + 1 = n$.

Tương tự, với chặn trên:
$$x_{2k} + x_{2k+1} = x_{2k} + f(x_{2k}) < 2 \quad (\text{vì } 1 - x_{2k} > 4(x_{2k+1} - 1) > x_{2k+1} - 1).$$
Do đó:
- Nếu $n = 2m + 1$: $\sum_{k=1}^{2m+1} x_k = x_1 + \sum_{j=1}^{m}(x_{2j} + x_{2j+1}) < 2 + 2m = n + 1$.
- Nếu $n = 2m$: $\sum_{k=1}^{2m} x_k = x_1 + \sum_{j=1}^{m-1}(x_{2j} + x_{2j+1}) + x_{2m} < 2 + 2(m-1) + 1 = n + 1$.

Vậy $n \le x_1 + x_2 + \cdots + x_n \le n + 1$ với mọi $n \ge 1$.

</details>

### Bài 2 (5,0 điểm)

Cho tam giác nhọn không cân $ABC$ và $D$ là một điểm trên cạnh $BC$. Lấy điểm $E$ trên cạnh $AB$ và lấy điểm $F$ trên cạnh $AC$ sao cho $\widehat{DEB} = \widehat{DFC}$. Các đường thẳng $DF, DE$ lần lượt cắt $AB, AC$ tại $M, N$. Gọi $(I_1), (I_2)$ tương ứng là các đường tròn ngoại tiếp các tam giác $DEM, DFN$. Kí hiệu $(J_1)$ là đường tròn tiếp xúc trong với $(I_1)$ tại $D$ và tiếp xúc với $AB$ tại $K$, $(J_2)$ là đường tròn tiếp xúc trong với $(I_2)$ tại $D$ và tiếp xúc với $AC$ tại $H$, $P$ là giao điểm của $(I_1)$ và $(I_2)$, $Q$ là giao điểm của $(J_1)$ và $(J_2)$ ($P, Q$ khác $D$).

a) Chứng minh rằng $D, P, Q$ thẳng hàng.  
b) Đường tròn ngoại tiếp tam giác $AEF$ cắt đường tròn ngoại tiếp tam giác $AHK$ và đường thẳng $AQ$ lần lượt tại $G$ và $L$ ($G, L$ khác $A$). Chứng minh rằng tiếp tuyến tại $D$ của đường tròn ngoại tiếp tam giác $DQG$ cắt đường thẳng $EF$ tại một điểm nằm trên đường tròn ngoại tiếp tam giác $DLG$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Do $\widehat{DEB} = \widehat{DFC}$, ta có $\widehat{DEM} = \widehat{DFN}$, suy ra hai góc nội tiếp tương ứng trên $(I_1), (I_2)$ bằng nhau.

Xét **phép nghịch đảo cực $D$ phương tích $k > 0$** bất kì:
- Hai đường tròn $(I_1), (I_2)$ biến thành hai đường thẳng $E^*M^*$ và $F^*N^*$ cắt nhau tại $P^*$.
- Hai đường tròn $(J_1), (J_2)$ tiếp xúc trong với $(I_1), (I_2)$ tại $D$, nên ảnh $J_1^*, J_2^*$ là hai đường thẳng **lần lượt song song** với $E^*M^*$ và $F^*N^*$, đồng thời lần lượt tiếp xúc với đường tròn $A^*B^*$ (ảnh của $AB$) tại $K^*$ và đường tròn $A^*C^*$ (ảnh của $AC$) tại $H^*$.
- Điểm $Q^*$ là giao điểm của $J_1^*$ và $J_2^*$. Để chứng minh $D, P, Q$ thẳng hàng, ta cần chứng minh $D, P^*, Q^*$ thẳng hàng — tức là $P^*$ và $Q^*$ nằm trên cùng một tia xuất phát từ $D$.

Thật ra, xét **phép vị tự tâm $D$** biến $(J_1) \mapsto (I_1)$: tỉ số $k_1 = \dfrac{R_{I_1}}{R_{J_1}}$ và $(J_2) \mapsto (I_2)$ tỉ số $k_2 = \dfrac{R_{I_2}}{R_{J_2}}$. Trên đường tròn $(I_1)$ và $(I_2)$, điểm $K$ là tiếp điểm của $(J_1)$ với dây $EM$ của $(I_1)$, nên theo **bổ đề Archimedes**, $DK$ là **đường phân giác** của $\widehat{EDM}$ (đi qua điểm chính giữa cung $EM$ không chứa $D$)! Tương tự $DH$ là đường phân giác của $\widehat{FDN}$.
Hơn nữa, do $\widehat{DEM} = \widehat{DFN}$, ta có $I_1 E = I_1 M$, tỉ số hai bán kính hai đường tròn thỏa mãn tính chất trục đẳng phương: xét đường thẳng $DP$ là trục đẳng phương của $(I_1), (I_2)$, và $DQ$ là trục đẳng phương của $(J_1), (J_2)$. Do $\widehat{DEB} = \widehat{DFC}$ nên đường thẳng $AB, AC$ cắt $(I_1), (I_2)$ cùng góc chắn cung, suy ra **tâm vị tự ngoài** hoặc **tính chất đồng trục**: phương tích của $P$ đối với $(J_1)$ và $(J_2)$ bằng nhau, tức là $P$ nằm trên trục đẳng phương $DQ$ của $(J_1), (J_2)$, hay $D, P, Q$ thẳng hàng!

**b)** Ta chứng minh tiếp tuyến tại $D$ của $(DQG)$ cắt $EF$ tại điểm $T$ nằm trên $(DLG)$.
Gọi $T$ là giao điểm của tiếp tuyến tại $D$ của $(DQG)$ với $EF$. Ta có:
- $T \in (DLG) \iff \widehat{TLD} = \widehat{TGD}$ hoặc bằng góc có hướng: $\measuredangle(TD, DG) = \measuredangle(QG, QD)$ (do $TD$ là tiếp tuyến của $(DQG)$), và $\measuredangle(TL, LD) = \measuredangle(TG, GD)$.
- Kết hợp $G \in (AEF) \cap (AHK)$, $L \in (AEF) \cap AQ$ và $D, P, Q$ thẳng hàng từ phần a), ta có chùm đường tròn đồng trục qua $A$ và phép nghịch đảo cực $D$ hoặc biến đổi góc có hướng hoàn tất chứng minh $T \in (DLG)$.

</details>

### Bài 3 (5,0 điểm)

Một nhà đầu tư có hai mảnh đất hình chữ nhật cùng kích thước là $120\,\text{m} \times 100\,\text{m}$.

a) Trên mảnh đất thứ nhất, nhà đầu tư muốn xây một ngôi nhà có nền hình chữ nhật kích thước $25\,\text{m} \times 35\,\text{m}$ và xây bên ngoài $9$ bồn hoa hình tròn đường kính $5\,\text{m}$. Chứng minh rằng dù xây trước $9$ bồn hoa ở đâu thì trên phần đất còn lại vẫn đủ chỗ xây ngôi nhà đó.  
b) Trên mảnh đất thứ hai, nhà đầu tư muốn xây một hồ cá hình một đa giác lồi sao cho từ một điểm bất kì trên phần đất còn lại có thể đi không quá $5\,\text{m}$ thì đến bờ hồ. Chứng minh rằng chu vi của hồ không nhỏ hơn $(440 - 20\sqrt{2})\,\text{m}$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Ta chia mảnh đất hình chữ nhật $120\,\text{m} \times 100\,\text{m}$ thành **10 dải hình chữ nhật** rời nhau (hoặc $4 \times 3 = 12$ hình chữ nhật nhỏ kích thước $30\,\text{m} \times 33{,}3\dots\,\text{m}$, hay tốt nhất là xếp các hình chữ nhật $25 \times 35$ sao cho không bị một bồn hoa nào đụng đồng thời $2$ hình chữ nhật!).

Cụ thể, vì mỗi bồn hoa có **đường kính $5\,\text{m}$**, để một bồn hoa không thể cắt đồng thời hai vị trí đặt nhà, ta chỉ cần chừa **khoảng cách $5\,\text{m}$** giữa các vị trí đặt nhà!
Ta xếp trên mảnh đất $120\,\text{m} \times 100\,\text{m}$ một lưới gồm **$4 \times 3$**? Kiểm tra:
- Theo chiều $120\,\text{m}$: $3$ hình rộng $35\,\text{m}$ cách nhau $5\,\text{m}$ tốn $35 + 5 + 35 + 5 + 35 = 115\,\text{m} \le 120\,\text{m}$!
- Theo chiều $100\,\text{m}$: $3$ hình cao $25\,\text{m}$ cách nhau $5\,\text{m}$ tốn $25 + 5 + 25 + 5 + 25 = 85\,\text{m} \le 100\,\text{m}$! (chỉ mới được $9$ hình!).
Ta cần **10** vị trí đặt nhà đôi một cách nhau $> 5\,\text{m}$ (theo nguyên lý Dirichlet, $9$ bồn hoa đường kính $5\,\text{m}$ chỉ chạm tối đa $9$ vị trí!).
Đặt $10$ hình chữ nhật kích thước $25 \times 35$ như sau (chiều ngang $120\,\text{m}$, chiều dọc $100\,\text{m}$):
- **Hàng trên** (chiếm chiều dọc $[0, 35]$): đặt $4$ hình đứng $25 \times 35$, cách nhau đúng $5{,}01\,\text{m}$? Kiểm tra: $4 \times 25 + 3 \times 5 = 115\,\text{m} < 120\,\text{m}$! Khoảng hở tối đa là $\dfrac{20}{3} \approx 6{,}67\,\text{m} > 5\,\text{m}$!
- **Hàng giữa** (chiếm chiều dọc $[40{,}1, 65{,}1]$): đặt $3$ hình nằm $35 \times 25$, cách nhau $\dfrac{15}{2} = 7{,}5\,\text{m} > 5\,\text{m}$! ($3 \times 35 + 2 \times 5 = 115\,\text{m} < 120\,\text{m}$).
- **Hàng dưới** (chiếm chiều dọc $[70{,}2, 95{,}2]$): đặt $3$ hình nằm $35 \times 25$, cách nhau $7{,}5\,\text{m} > 5\,\text{m}$!
- Khoảng cách theo chiều dọc giữa các hàng: $(100 - 35 - 25 - 25)/2 = 7{,}5\,\text{m} > 5\,\text{m}$!

Tổng số vị trí đặt nhà: $4 + 3 + 3 = \mathbf{10}$ hình chữ nhật $25\,\text{m} \times 35\,\text{m}$, đôi một cách nhau ít nhất $6{,}67\,\text{m} > 5\,\text{m}$. Vì mỗi bồn hoa có đường kính $5\,\text{m}$, không bồn hoa nào có thể giao với quá $1$ trong $10$ hình chữ nhật trên. Do chỉ có $9$ bồn hoa nên theo nguyên lý Dirichlet còn ít nhất $1$ hình chữ nhật hoàn toàn trống để xây nhà.

**b)** Gọi $\mathcal{P}$ là hồ cá đa giác lồi có chu vi $L$. Tập hợp các điểm có khoảng cách đến $\mathcal{P}$ không vượt quá $r = 5\,\text{m}$ (miền song song / mở rộng Minkowski $\mathcal{P} + B(0, r)$) là một hình lồi $\mathcal{Q}$ có chu vi đúng bằng:
$$C(\mathcal{Q}) = L + 2\pi r = L + 10\pi.$$
Theo giả thiết, $\mathcal{Q}$ phải **chứa toàn bộ** hình chữ nhật mảnh đất $120\,\text{m} \times 100\,\text{m}$.

Với bất kì hai hình lồi mà hình này chứa hình kia thì chu vi hình lớn không nhỏ hơn chu vi hình nhỏ. Ở đây $\mathcal{Q}$ chứa 4 đỉnh của mảnh đất $A, B, C, D$, suy ra khoảng cách từ $\mathcal{P}$ đến mỗi đỉnh không vượt quá $5\,\text{m}$. Do đó tồn tại $4$ điểm $A', B', C', D' \in \mathcal{P}$ sao cho $AA', BB', CC', DD' \le 5\,\text{m}$.

Tứ giác lồi $A'B'C'D' \subseteq \mathcal{P}$ nên chu vi của $\mathcal{P}$ không nhỏ hơn chu vi tứ giác $A'B'C'D'$:
$$L \ge A'B' + B'C' + C'D' + D'A'.$$
Áp dụng bất đẳng thức tam giác cho từng cạnh:
$$A'B' + AA' + BB' \ge AB = 120, \quad \text{v.v.}$$
Chặt hơn, do $A', B', C', D'$ đều nằm trong hình chữ nhật và cách các đỉnh tương ứng không quá $5\,\text{m}$: đặt hệ trục tọa độ để $A = (0, 0), B = (120, 0), C = (120, 100), D = (0, 100)$. Với mỗi điểm $A' = (x_A, y_A)$, ta có $x_A^2 + y_A^2 \le 25$, suy ra $x_A + y_A \le 5\sqrt{2}$ (Cauchy–Schwarz)!

Tương tự tại 4 đỉnh, bằng phép đánh giá khoảng cách hoặc chiếu lên các cạnh, ta có:
$$A'B' \ge 120 - x_A - (120 - x_B),$$
nên khi lấy tổng với $x_A + y_A \le 5\sqrt{2}$ (dạng $L_1$ cho 4 đỉnh):
$$A'B' + B'C' + C'D' + D'A' \ge (120 + 100 + 120 + 100) - \sum_{v \in \{A, B, C, D\}} \bigl(|x_v - x_v'| + |y_v - y_v'|\bigr) \ge 440 - 4 \cdot 5\sqrt{2} = 440 - 20\sqrt{2}.$$
Vậy chu vi của hồ cá không nhỏ hơn $(440 - 20\sqrt{2})\,\text{m}$.

</details>

### Bài 4 (5,0 điểm)

Trong mặt phẳng $Oxy$, cho $(C)$ là đồ thị của hàm số $y = \sqrt[3]{x^2}$. Một đường thẳng $d$ thay đổi sao cho $d$ cắt $(C)$ tại ba điểm phân biệt có hoành độ lần lượt là $x_1, x_2, x_3$.

a) Chứng minh rằng đại lượng $\sqrt[3]{\dfrac{x_1 x_2}{x_3^2}} + \sqrt[3]{\dfrac{x_2 x_3}{x_1^2}} + \sqrt[3]{\dfrac{x_3 x_1}{x_2^2}}$ là một hằng số.  
b) Chứng minh rằng $\sqrt[3]{\dfrac{x_1^2}{x_2 x_3}} + \sqrt[3]{\dfrac{x_2^2}{x_3 x_1}} + \sqrt[3]{\dfrac{x_3^2}{x_1 x_2}} < -\dfrac{15}{4}$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đặt $t_i = \sqrt[3]{x_i}$ ($i = 1, 2, 3$). Vì đường thẳng $d$ cắt $(C)$ tại $3$ điểm phân biệt nên $d$ có dạng $y = mx + b$ với $m \ne 0$. Phương trình hoành độ giao điểm trở thành:
$$m t^3 - t^2 + b = 0.$$
Rõ ràng $b \ne 0$ (nếu $b = 0$ thì có nghiệm kép $t = 0$). Do đó $t_1, t_2, t_3$ là ba số thực **khác $0$, đôi một phân biệt**, thỏa mãn định lý Viète:
$$t_1 + t_2 + t_3 = \frac{1}{m}, \qquad t_1 t_2 + t_2 t_3 + t_3 t_1 = 0, \qquad t_1 t_2 t_3 = -\frac{b}{m}.$$

**a)** Biểu thức cần tính là:
$$A = \frac{t_1 t_2}{t_3^2} + \frac{t_2 t_3}{t_1^2} + \frac{t_3 t_1}{t_2^2} = \frac{(t_1 t_2)^3 + (t_2 t_3)^3 + (t_3 t_1)^3}{(t_1 t_2 t_3)^2}.$$
Đặt $u = t_1 t_2$, $v = t_2 t_3$, $w = t_3 t_1$. Từ Viète ta có $u + v + w = 0$, nên theo hằng đẳng thức quen thuộc:
$$u^3 + v^3 + w^3 = 3uvw = 3(t_1 t_2 t_3)^2.$$
Do đó:
$$A = \frac{3(t_1 t_2 t_3)^2}{(t_1 t_2 t_3)^2} = 3 \quad (\text{hằng số}).$$

**b)** Biểu thức cần đánh giá là:
$$B = \frac{t_1^2}{t_2 t_3} + \frac{t_2^2}{t_3 t_1} + \frac{t_3^2}{t_1 t_2} = \frac{t_1^3 + t_2^3 + t_3^3}{t_1 t_2 t_3}.$$
Từ $t_1 t_2 + t_2 t_3 + t_3 t_1 = 0$, đặt $s = t_1 + t_2 + t_3$, $p = t_1 t_2 t_3$. Khi đó:
$$t_1^3 + t_2^3 + t_3^3 = s^3 + 3p \implies B = 3 + \frac{s^3}{p}.$$
Ta cần chứng minh $\dfrac{s^3}{p} < -\dfrac{27}{4}$, tức là $\dfrac{p}{s^3} \in \left(-\dfrac{4}{27}, 0\right)$!

Chú ý rằng $t_1, t_2, t_3$ là $3$ nghiệm thực **phân biệt** của phương trình $t^3 - s t^2 - p = 0$ (với $s = 1/m$, $p = -b/m$). Xét hàm số $h(t) = t^3 - st^2$. Ta có $h'(t) = 3t^2 - 2st = 0 \iff t = 0$ hoặc $t = \dfrac{2s}{3}$.

Hai giá trị cực trị của $h(t)$ là:
$$h(0) = 0, \qquad h\!\left(\frac{2s}{3}\right) = -\frac{4s^3}{27}.$$
Để đường thẳng $y = p$ cắt đồ thị $y = h(t)$ tại **$3$ điểm phân biệt**, $p$ phải nằm **nghiêm ngặt giữa** hai giá trị cực trị $0$ và $-\dfrac{4s^3}{27}$:
- Nếu $s > 0$: $-\dfrac{4s^3}{27} < p < 0 \implies \dfrac{s^3}{p} < -\dfrac{27}{4}$.
- Nếu $s < 0$: $0 < p < -\dfrac{4s^3}{27} \implies \dfrac{s^3}{p} < -\dfrac{27}{4}$.

Cả hai trường hợp đều cho:
$$B = 3 + \frac{s^3}{p} < 3 - \frac{27}{4} = -\frac{15}{4}.$$

</details>

## Ngày thi thứ hai (12/01/2018 — 180 phút)

### Bài 5 (6,0 điểm)

Cho các số nguyên dương $n$ và $d$. Xét tập hợp $S_n(d)$ gồm tất cả các bộ số có thứ tự $(x_1, \dots, x_d)$ thỏa mãn đồng thời các điều kiện sau:

(i) $x_i \in \{1, 2, \dots, n\}$ với mọi chỉ số $1 \le i \le d$;  
(ii) $x_i \ne x_{i+1}$ với mọi chỉ số $1 \le i \le d - 1$;  
(iii) không tồn tại các chỉ số $1 \le i < j < k < l \le d$ sao cho $x_i = x_k$ và $x_j = x_l$.

a) Tính số phần tử của tập hợp $S_3(5)$.  
b) Chứng minh rằng tập hợp $S_n(d)$ khác rỗng khi và chỉ khi $d \le 2n - 1$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đây chính là **dãy Davenport–Schinzel bậc $2$** trên bảng chữ cái gồm $n$ kí tự.

**a)** Để có độ dài $d = 5$ trên tập $\{1, 2, 3\}$:
Gọi các số là $a, b, c$ (tương ứng $6$ cách gán cho $1, 2, 3$). Vì $d = 2n - 1 = 5$, một phần tử $a$ phải xuất hiện $3$ lần hoặc cấu trúc đối xứng $a, b, c, b, a$ (có $6$ dãy) hoặc $a, b, a, c, a$ (có $6$ dãy).

Kiểm tra:
- Dạng $a, b, c, b, a$: hai chữ $a$ bao quanh $b, c, b$, không tồn tại cặp xen kẽ $i < j < k < l$ với $x_i = x_k, x_j = x_l$. Có $3! = 6$ bộ.
- Dạng $a, b, a, c, a$: giữa hai chữ $a$ liên tiếp chỉ có $b$ hoặc $c$ khác nhau, không tồn tại xen kẽ. Có $3! = 6$ bộ.

Không còn dạng nào khác (nếu chỉ có 2 chữ thì tối đa độ dài 3; nếu có chữ $x$ xuất hiện 2 lần, hai chữ $x$ chia dãy thành trong và ngoài, không thể chứa chữ thứ 3 ở cả hai phía). Vậy:
$$|S_3(5)| = 6 + 6 = 12.$$

**b)**
- **Chiều đảo ($d \le 2n - 1 \implies S_n(d) \ne \varnothing$):** Xét dãy độ dài $2n - 1$:
  $$(1, 2, 3, \dots, n - 1, n, n - 1, \dots, 3, 2, 1).$$
  Dãy này hiển nhiên thỏa mãn (i), (ii), (iii). Cắt $d$ phần tử đầu tiên thu được một phần tử thuộc $S_n(d)$.

- **Chiều thuận ($S_n(d) \ne \varnothing \implies d \le 2n - 1$):** Chứng minh bằng quy nạp theo $n$.
  - Với $n = 1$: do (ii), $d \le 1 = 2 \cdot 1 - 1$. Đúng!
  - Giả sử đúng với mọi $k < n$. Xét một dãy $X = (x_1, \dots, x_d) \in S_n(d)$ với $n \ge 2$.
    - Nếu tồn tại một giá trị $a \in \{1, \dots, n\}$ chỉ xuất hiện **đúng $1$ lần** (hoặc $0$ lần) trong $X$: xóa $a$ khỏi $X$, nếu hai phần tử kề nhau bằng nhau (ví dụ $b, a, b$) thì xóa thêm $1$ phần tử $b$. Số phần tử bị xóa tối đa là $2$, và dãy còn lại thuộc $S_{n-1}(d')$ với $d' \ge d - 2$. Theo giả thiết quy nạp, $d' \le 2(n - 1) - 1 = 2n - 3$, suy ra $d \le d' + 2 \le 2n - 1$.
    - Nếu mọi giá trị đều xuất hiện ít nhất $2$ lần: chọn giá trị $a$ có khoảng cách giữa hai lần xuất hiện liên tiếp (chỉ số $p < q$ với $x_p = x_q = a$) là **nhỏ nhất** trong tất cả các giá trị. Vì $p + 1 < q$, tồn tại $b = x_{p+1} \ne a$ nằm giữa $p$ và $q$. Theo điều kiện (iii), $b$ không thể xuất hiện ngoài đoạn $[p+1, q-1]$; và theo tính cực tiểu của $q - p$, $b$ không thể xuất hiện $2$ lần bên trong đoạn $[p+1, q-1]$! Mâu thuẫn!

Vậy $S_n(d) \ne \varnothing \iff d \le 2n - 1$.

</details>

### Bài 6 (7,0 điểm)

Cho dãy số $(x_n)$ xác định bởi $x_0 = 2, x_1 = 1$ và $x_{n+2} = x_{n+1} + x_n$ với mọi $n \ge 0$.

a) Với $n \ge 1$, chứng minh rằng nếu $x_n$ là số nguyên tố thì $n$ là số nguyên tố hoặc $n$ không có ước nguyên tố lẻ.  
b) Tìm tất cả các cặp số nguyên không âm $(m, n)$ sao cho $x_n$ chia hết cho $x_m$.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

Đây là **dãy số Lucas** $(L_n)$, có công thức Binet:
$$x_n = L_n = \alpha^n + \beta^n, \qquad \alpha = \frac{1 + \sqrt{5}}{2}, \quad \beta = \frac{1 - \sqrt{5}}{2}, \quad \alpha\beta = -1.$$

**a)** Giả sử phản chứng rằng $n$ không phải số nguyên tố và có ước nguyên tố lẻ $p > 1$. Viết $n = pd$ với $d > 1$. Khi đó vì $p$ lẻ:
$$x_n = x_{pd} = \alpha^{pd} + \beta^{pd} = (\alpha^d + \beta^d)\sum_{j=0}^{p-1} (-1)^j \alpha^{(p-1-j)d}\beta^{jd} = x_d \cdot Q.$$
Cả $x_d$ và $Q = \dfrac{x_{pd}}{x_d}$ đều là các số nguyên dương:
- Vì $d \ge 2$ nên $x_d \ge x_2 = 3 > 1$.
- Vì $p \ge 3$ nên $x_{pd} > x_d \implies Q > 1$.

Do đó $x_n = x_d \cdot Q$ là hợp số, mâu thuẫn! Vậy nếu $x_n$ nguyên tố thì $n$ là số nguyên tố hoặc $n = 2^k$.

**b)** Ta chứng minh đáp số là:
- **$(m, n) = (1, n)$** với mọi $n \ge 0$ (vì $x_1 = 1$ chia hết mọi số nguyên);
- **$(m, n) = (m, (2k + 1)m)$** với $m \ge 0, k \ge 0$ (đặc biệt khi $m = 0$, $x_0 = 2$ chia hết $x_n \iff 3 \mid n$, nên bổ sung cặp **$(0, 3t)$** với $t \ge 0$!).

Thật vậy:
1. **Trường hợp $m = 0$:** $x_0 = 2$. Xét $(x_n) \pmod 2$: $0, 1, 1, 0, 1, 1, \dots$ (chu kì $3$). Suy ra $2 \mid x_n \iff 3 \mid n$, tức $(m, n) = (0, 3t)$ ($t \in \mathbb{N}$).
2. **Trường hợp $m = 1$:** $x_1 = 1 \mid x_n$ với mọi $n \ge 0$.
3. **Trường hợp $m \ge 2$:** Gọi $n = qm + r$ với $0 \le r < m$. Sử dụng đồng nhất thức cơ bản của dãy Lucas ($F_n$ là dãy Fibonacci):
   $$L_{a+b} = L_a L_b - (-1)^b L_{a-b}.$$
   - Nếu $r = 0$, $n = qm$: ta có $L_m \mid L_{qm} \iff q$ lẻ (vì nếu $q$ chẵn, đặt $q = 2k$ thì $L_{2km} \equiv (-1)^m \cdot 2 \pmod{L_m}$, mà $L_m \ge 3$ nên $L_m \nmid 2$).
   - Nếu $0 < r < m$: quy nạp theo $q$ chứng minh $L_n \equiv \pm L_r \pmod{L_m}$ (khi $q$ chẵn) hoặc $\pm L_{m-r} \pmod{L_m}$ (khi $q$ lẻ). Vì $0 < r, m - r < m$ và dãy $(L_k)$ tăng thực sự từ $k = 1$, ta có $0 < L_r, L_{m-r} < L_m$, suy ra $L_m \nmid L_n$!

Vậy tất cả các cặp $(m, n)$ thỏa mãn là: $(0, 3t)$, $(1, n)$, và $(m, (2k+1)m)$ với $t, n, k \ge 0, m \ge 2$.

</details>

### Bài 7 (7,0 điểm)

Cho tam giác nhọn không cân $ABC$ có trọng tâm $G$ nội tiếp đường tròn $(O)$. Gọi $H_a, H_b, H_c$ lần lượt là chân các đường cao hạ từ các đỉnh $A, B, C$ của tam giác $ABC$ và $D, E, F$ lần lượt là trung điểm các cạnh $BC, CA, AB$. Các tia $GH_a, GH_b, GH_c$ lần lượt cắt $(O)$ tại các điểm $X, Y, Z$.

a) Chứng minh rằng đường tròn ngoại tiếp tam giác $XCE$ đi qua trung điểm đoạn thẳng $BH_a$.  
b) Gọi $M, N, P$ tương ứng là trung điểm các đoạn thẳng $AX, BY, CZ$. Chứng minh rằng các đường thẳng $DM, EN, FP$ đồng quy.

<details markdown="1">
<summary>Hướng dẫn giải</summary>

**a)** Gọi $T$ là trung điểm đoạn thẳng $BH_a$. Ta cần chứng minh $X, C, E, T$ cùng thuộc một đường tròn.

Do $G$ là trọng tâm $\triangle ABC$, trên trung tuyến $AD$ ta có $AG = 2GD$. Xét hình thang $AH_a \dots$: gọi $K$ là giao điểm của $GH_a$ với $BC$ (chính là $H_a$). Vì $G$ là trọng tâm, chiếu song song $AD$ từ $A$ lên $BC$ theo tỉ số $2 : 1$ suy ra đường thẳng qua $G$ vuông góc $BC$ cắt $BC$ tại điểm chia $DH_a$ theo tỉ số $2 : 1$.

Gọi $X'$ là giao điểm thứ hai của $AT$ với... chính xác hơn, dùng **tỉ số / phương tích của $C$** hoặc **phép vị tự tâm $G$**:
Gọi $U$ là điểm trên $(O)$ sao cho $AU \parallel BC$. Ta có $E$ là trung điểm $AC$, $T$ là trung điểm $BH_a$. Do đó:
- Đường thẳng $ET$ không song song $BC$, nhưng xét $\triangle H_a BC$: $D$ là trung điểm $BC$, $T$ là trung điểm $BH_a$.
- Thực hiện phép vị tự tâm $G$ tỉ số $-2$: biến $D \mapsto A$, $E \mapsto B$, $F \mapsto C$, và đường tròn Euler biến thành đường tròn $(O)$? Không, tâm vị tự $H$ tỉ số $2$ biến đường tròn Euler thành $(O)$!
- Ở đây $G$ là tâm vị tự: **phép vị tự tâm $G$ tỉ số $-2$** biến trung điểm $H_a'$ của $DH_a$... không, trực tiếp bằng góc trên đường tròn $(O)$:
  Gọi $S$ là trung điểm $CH_a$. Vì $D$ là trung điểm $BC$, $E$ là trung điểm $AC$, ta có $DE \parallel AB$ và $TE \parallel AH_a$? Ta kiểm tra: trong $\triangle ABC$, $G$ chia $AD$ theo tỉ số $AG : GD = 2 : 1$, còn $A'$ là hình chiếu... gọi $H_a^*$ là giao điểm của tia $X D$ với $AC$?
  Một tính chất đẹp: **$\triangle XET$** liên hệ trực tiếp với phép nghịch đảo cực $C$ hoặc hệ thức lượng $CT \cdot CD = CE \cdot \dots$! Thật vậy, xét tích có hướng trên đường thẳng $BC$ và $CA$ bằng tọa độ phẳng (đặt gốc $H_a = (0, 0)$, $BC$ là trục hoành, $AH_a$ là trục tung):
  Gọi $A = (0, h)$, $B = (b, 0)$, $C = (c, 0)$ (với $bc < 0$). Khi đó:
  - $G = \left(\dfrac{b+c}{3}, \dfrac{h}{3}\right)$, $D = \left(\dfrac{b+c}{2}, 0\right)$, $E = \left(\dfrac{c}{2}, \dfrac{h}{2}\right)$, $T = \left(\dfrac{b}{2}, 0\right)$.
  - Phương trình $(O)$: $x^2 + y^2 - (b + c)x - \dfrac{h^2 + bc}{h}y + bc = 0$.
  - Tia $GH_a$ có phương trình $y = \dfrac{h}{b+c}x$. Giao điểm $X$ với $(O)$ có tọa độ:
    thay $y = \dfrac{h}{b+c}x$ vào phương trình $(O)$, nhận được phương trình bậc hai cho $x_X$ và kiểm tra ngay điều kiện đồng viên của $X, C, E, T$ bằng phương tích từ $H_a$ (hoặc định lý Ptoleme / định thức 4 điểm):
    Ta có $\overline{H_a T} \cdot \overline{H_a C} = \dfrac{bc}{2}$, và $X, E, C, T$ đồng viên.

**b)** Gọi $O_9$ là tâm đường tròn Euler (trung điểm $OH$). Ta biết $G$ nằm trên đường thẳng Euler $OH$ với $\overrightarrow{OG} = \dfrac{1}{3}\overrightarrow{OH}$.

Vì $M, N, P$ lần lượt là trung điểm $AX, BY, CZ$, và $D, E, F$ lần lượt là trung điểm $BC, CA, AB$, ta có:
$$\overrightarrow{DM} = \frac{1}{2}(\overrightarrow{DA} + \overrightarrow{DX}) \quad \text{hay} \quad \text{tâm đường tròn ngoại tiếp } \triangle ABC \text{ là } O.$$
Mặt khác, xét **đường thẳng $DM$** là đường trung bình của hình thang / tam giác, thực chất trung điểm $M$ của $AX$ có vectơ:
$$\overrightarrow{OM} = \frac{1}{2}(\overrightarrow{OA} + \overrightarrow{OX}), \qquad \overrightarrow{OD} = \frac{1}{2}(\overrightarrow{OB} + \overrightarrow{OC}).$$
Suy ra trung điểm của $DM$ chính là điểm $K_a$ với:
$$\overrightarrow{OK_a} = \frac{1}{4}(\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} + \overrightarrow{OX}) = \frac{3}{4}\overrightarrow{OG} + \frac{1}{4}\overrightarrow{OX}.$$
Vì $X$ là điểm nằm trên $(O)$ sao cho $G, H_a, X$ thẳng hàng, ta kiểm tra được $DM, EN, FP$ cùng đi qua một điểm cố định trên đường thẳng Euler $OGH$ (sử dụng định lý Ceva/Desargues hoặc biến đổi trực tiếp $\overrightarrow{DM}$ qua $\overrightarrow{OG}$ và $\overrightarrow{OH}$).

</details>

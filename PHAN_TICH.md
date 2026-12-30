# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với `nightly = [800, 800, 950, 1200, 1200, 800, 750]`:
- `build_prefix` của mã hiện tại: `[800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `7`).
- Mảng cộng dồn đúng: `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `8`).
- **Điểm khác nhau**: mã hiện tại khởi tạo `prefix = []` nên thiếu phần tử `0` ở đầu (`prefix[0] = 0`). Mọi chỉ số bị lệch sang trái 1 vị trí (`prefix[k]` lại chứa tổng `k + 1` đêm đầu thay vì `k` đêm đầu).

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

Với mảng bị lệch trái:
- `prefix[5]` là tổng 6 đêm đầu (đêm `0..5`) = `5750`.
- `prefix[2]` là tổng 3 đêm đầu (đêm `0..2`) = `2550`.
- `5750 - 2550 = 3200` thực chất đang cộng **đêm 3, đêm 4, đêm 5** (`1200 + 1200 + 800 = 3200`), bỏ sót đêm 2 (`950`) và cộng dư đêm 5 (`800`)!

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

- Khi đặt cả tuần (`checkin = 0, checkout = 7`): mảng hiện tại chỉ có độ dài `7` (chỉ số `0..6`), nên truy cập `prefix[7]` gây `IndexError: list index out of range`.
- Khi nhận `0` trả `1`: `prefix[1] - prefix[0] = 1600 - 800 = 800` (tính nhầm giá của **đêm 1** thay vì **đêm 0**!). Do đêm 0 và đêm 1 tình cờ cùng giá `800` nên kết quả tiền đúng do may mắn.
- Nếu đêm 1 có giá `950`, dòng đó sẽ in sai thành `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng`.

## 4. Lỗi số đêm

- **Dòng gây lỗi**: `nights = checkout - checkin + 1` (dòng 19). Vì đêm ngày trả phòng không tính, số đêm đúng là `checkout - checkin`.
- Khách nhận `2`, trả `5` ở **3 đêm**: đêm `2` (`950`), đêm `3` (`1200`), đêm `4` (`1200`), tổng `3350` nghìn đồng.

## 5. Chạy tay sau khi sửa

Với `prefix = [0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`:
- `stay_total(prefix, 5, 6) = prefix[6] - prefix[5] = 5750 - 4950 = 800`.
- `stay_total(prefix, 0, 7) = prefix[7] - prefix[0] = 6500 - 0 = 6500`.

## 6. 10.000 lượt báo giá trên 365 đêm

- **Cộng lại từ đầu mỗi lượt**: trường hợp xấu nhất mỗi lượt cộng 365 đêm (`364` phép cộng) → $10.000 \times 364 = 3.640.000$ phép cộng.
- **Dùng mảng cộng dồn**: dựng `build_prefix` 1 lần tốn `365` phép cộng, sau đó `10.000` lượt báo giá chỉ tốn `10.000` phép trừ ($O(1)$ mỗi lượt).

## 7. Độ phức tạp

- `build_prefix`: Thời gian $O(n)$, bộ nhớ phụ $O(n)$ (cho mảng `prefix` dài `n + 1`).
- `stay_total`: Thời gian $O(1)$, bộ nhớ phụ $O(1)$.

## 8. Bộ dữ liệu thử

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| `(0, 1)` (1 đêm đầu tuần) | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| `(3, 4)` (1 đêm cuối tuần) | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| `(0, 7)` (cả tuần) | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| `(6, 7)` (đêm cuối cùng) | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| `(1, 3)` (hai đêm khác giá) | `Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng` | `Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng` |

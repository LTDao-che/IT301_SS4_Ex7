# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên            |
|--------------|----------------|-------------------------------|
| 1            | 10600000       | 10000000 + 10000000 * 6 // 100|
| 2            | 11200000       | 10600000 + 600000             |
| 3            | 11800000       | 11200000 + 600000             |

Vì sao năm 1 vẫn đúng: Số dư đầu năm chính là số tiền gốc ban đầu (principal), nên tính trên principal trùng với tính trên số dư đầu năm 1

## 2. Phần ghép đúng
- Tính số dư năm trước prev = balance_after(principal, rate, years - 1), sau đó tính lãi trên prev:
- Năm 1: 10000000 + 10000000 * 6 // 100 = 10600000
- Năm 2: 10600000 + 10600000 * 6 // 100 = 11236000
- Năm 3: 11236000 + 11236000 * 6 // 100 = 11910160

## 3. years = 0 và cơ sở đúng
-Khi years = 0, mã cũ không khớp if years == 1: nên gọi tiếp balance_after(principal, rate, -1) và bị RecursionError do số năm ngày càng giảm
- Cơ sở đúng:
  if years <= 0: return principal

## 4. Chạy tay history(10000000, 6, 2)
- Years = 0: trả về [10000000].
- Years = 1: gọi history(..., 0).append(10600000). Vì list.append() sửa list tại chỗ và trả về None, nên tầng years = 1 trả về None
- Years = 2: nhận None từ history(..., 1) và gọi None.append(...), gây lỗi AttributeError: 'NoneType' object has no attribute 'append'

## 5. history sau khi sửa; số lời gọi
Cách sửa:
prev_history = history(principal, rate, years - 1)
last = prev_history[-1]
prev_history + [last + last * rate // 100].

## 6. Làm tròn từng năm và làm tròn ở cuối

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---|---|---|---|---|
| 1000 | 5% | 2 | 1102 (`1000 -> 1050 -> 1102`) | 1102 (`1000 * 1.05^2 = 1102.5`) — ví dụ khác rõ hơn bên dưới |
| 10000 | 5% | 2 | 11025 | 11025 |
| 1000 | 7% | 2 | 1144 (`1000 -> 1070 -> 1144`) | 1144 (`1144.9`) |
| 100 | 15% | 2 | 132 (`100 -> 115 -> 132`) | 132 (`132.25`) |
| 200 | 15% | 2 | 264 (`200 -> 230 -> 264`) | 264 (`264.5`) |
| 400 | 15% | 2 | 529 (`400 -> 460 -> 529`) | 529 |
| 1000 | 15% | 2 | 1322 (`1000 -> 1150 -> 1322`) | 1322 (`1322.5`) |
| 2000 | 15% | 2 | 2645 (`2000 -> 2300 -> 2645`) | 2645 |
| 100 | 15% | 3 | 151 (`100 -> 115 -> 132 -> 151`) | 152 (`100 * 1.15^3 = 152.0875 -> 152`) |
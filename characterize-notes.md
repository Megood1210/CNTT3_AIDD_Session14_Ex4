# Bài 4: Ghi chú test bao quanh src/pricing.js

- Họ tên: Lê Hoàng Xuân Vinh
- Lớp: CNTT3

Mức AI: AI-0 (tự hỏi mã bằng `node -e`, tự viết test, không hỏi agent).

## Điều README nói và điều mã làm

| Điều trong README | Lệnh | Mã trả về | Khớp hay Chỗ lạ |
|---|---|---|---|
| Giặt sấy 15.000đ/kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 53000, Giặt sấy 3,5 kg x 15.000đ = 53.000đ | Khớp |
| Thành viên giảm 10% từ 5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 75000, Giặt sấy 5 kg x 15.000đ = 75.000đ | Chỗ lạ |
| Ủi gấp cộng 30% | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:2,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 31000, Ủi 2 kg x 12.000đ, gấp +30% = 31.000đ | Khớp |
| Cân làm tròn lên 0,5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.1}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 53000, Giặt sấy 3,5 kg x 15.000đ = 53.000đ | Khớp |
| Giá giặt ủi 25.000đ/kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_iron',kg:3}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 75000, Giặt ủi 3 kg x 25.000đ = 75.000đ | Khớp |
| Giá giặt khô 60.000đ/món | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 120000, Giặt khô 2 món x 60.000đ = 120.000đ | Khớp |
| Mức tối thiểu giặt sấy 3 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:1}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 45000, Giặt sấy 3 kg x 15.000đ = 45.000đ | Khớp |
| Thành viên giảm 10% trên 5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5.5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 74000, Giặt sấy 5,5 kg x 15.000đ, thành viên -10% = 74.000đ | Khớp |

### Giải thích

Với đơn 5,5 kg, giá gốc là 82.500đ. Sau giảm 10%, số tiền còn 74.250đ, mã làm tròn đến nghìn đồng gần nhất thành 74.000đ.

## Kết quả

- Tệp test bao quanh: `test/pricing-characterization.test.js`, gồm 8 test, kiểm tra cả `calculatePrice()` và `invoiceLine()`.
- Chỗ lạ đã ghi lại: Mã cũ dùng điều kiện `> 5` thay vì `>= 5`, nên đơn đúng 5 kg hoặc 5 món không được giảm giá dù README nói giảm từ 5 kg hoặc 5 món. Không sửa `src/pricing.js`.
- Kết quả lệnh broken: Mã gốc 8/8 test xanh; `broken_1_member_from_5.js` đỏ 1 test; `broken_2_round_up.js` đỏ 2 test; `broken_3_iron_rush_50.js` đỏ 1 test. Bắt được 3/3 phiên bản sai.
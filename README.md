# BÀI THỰC HÀNH TUẦN 2 - LẬP TRÌNH CƠ BẢN

## 1. Thông tin sinh viên

- Họ và tên: Trần Lưu Thiện Nhân
- MSSV: 2071020146
- Lớp: CNTT-20-03

## 2. Đề bài

Một cửa hàng bán hàng theo số lượng q nguyên từ 1 đến 100 và đơn giá p là số thực không âm. Viết chương trình C++ tính tạm tính S, thuế VAT 8% và tổng số tiền T. Kết quả được hiển thị với hai chữ số sau dấu thập phân.

## 3. Công thức tính

- Tạm tính: S = q × p
- Thuế VAT: VAT = S × 0.08
- Tổng tiền: T = S + VAT

## 4. Công nghệ sử dụng

- Ngôn ngữ lập trình: C++
- Môi trường lập trình: Visual Studio Code
- Trình biên dịch: G++
- Thư viện: iostream, iomanip

## 5. Hướng dẫn chạy chương trình

Biên dịch: `g++ mc.cpp -o mc.exe`

Chạy chương trình trên PowerShell: `.\mc.exe`

Nhập số lượng q và đơn giá p theo yêu cầu.

## 6. Kết quả chạy thử

| Số lượng | Đơn giá | Tạm tính | VAT | Tổng tiền |
|---|---|---|---|---|
| 10 | 20000 | 200000.00 | 16000 | 216000 |

## 7. Kết luận

Qua bài thực hành, em hiểu được cách khai báo biến, nhập xuất dữ liệu, sử dụng các phép toán cơ bản và định dạng số thực với hai chữ số sau dấu thập phân trong C++.

Chương trình hiện chưa kiểm tra dữ liệu nhập ngoài điều kiện của đề bài.

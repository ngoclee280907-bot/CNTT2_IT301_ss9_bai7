# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| Khởi tạo | [] | |
| add(YC01) | [YC01] | |
| add(YC02) | [YC01, YC02] | |
| add(YC03) | [YC01, YC02, YC03] | |
| add_urgent(GAP1) | [YC01, YC02, YC03, GAP1] | |
| serve() | [YC01, YC02, YC03] | GAP1 |
| serve() | [YC01, YC02] | YC03 |
| serve() | [YC01] | YC02 |
| add(YC04) | [YC01, YC04] | |
| serve() | [YC01] | YC04 |
| serve() | [] | YC01 |
| serve() | [] | IndexError |

ADT đang hoạt động: Stack (LIFO) vì thêm vào cuối và cũng lấy ra từ cuối

## 2. Vì sao GAP1 vẫn ra đầu tiên

Do GAP1 được thêm vào cuối cùng nên khi dùng pop() thì GAP1 được lấy ra trước. Nếu thêm một yêu cầu, thường sau GAP1 thì yêu cầu đó sẽ được phục vụ trước

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

- Đổi pop() thành popleft() để lấy yêu cầu đầu hàng
- Đổi append() thành appendleft() trong add_urgent() để đưa yêu cầu gấp lên đầu
- Nếu thêm G1 rồi G2 thì G2 được phục vụ trước. Kết quả này đúng với đề bài

## 4. Hàng rỗng

Thêm điều kiện kiểm tra hàng rỗng trước khi lấy phần tử. Nếu rỗng thì trả về None

Không nên thêm None vào recent vì lúc này không có yêu cầu nào được phục vụ

## 5. recent với maxlen

Khi đủ 3 phần tử, appendleft() sẽ làm mã cũ nhất ở bên phải bị loại bỏ

Nếu dùng append() thì cần đảo ngược thứ tự khi trả về bằng 
list(reversed(self recent))

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng, gọi serve() | None, recent = [] | |
| Thêm gấp G1, G2 rồi phục vụ | G2, G1 | |
| Thêm A, B, C, D, E và phục vụ 5 lượt | recent = [E, D, C] | |
| Thêm A, B, phục vụ, thêm C rồi phục vụ tiếp | A, B, C | |

Kết quả chạy pytest: 4 passed in 0.00s

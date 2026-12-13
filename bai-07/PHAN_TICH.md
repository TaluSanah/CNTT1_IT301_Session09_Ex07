# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản với mã lỗi ban đầu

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
| serve() | [] | Phát sinh IndexError vì hàng rỗng |

ADT đang hoạt động là ngăn xếp (stack): add dùng append ở cuối và serve dùng pop ở cùng cuối, nên phần tử thêm sau được lấy ra trước.

## 2. Vì sao GAP1 vẫn ra đầu tiên

add_urgent trong mã lỗi cũng dùng append, nên GAP1 được thêm vào cuối deque. serve dùng pop để lấy ở cuối, vì vậy GAP1 được lấy ra trước. Đây chỉ là kết quả tình cờ do GAP1 được thêm cuối cùng, không phải vì mã đã ưu tiên yêu cầu gấp.

Nếu thêm một yêu cầu thường sau GAP1, yêu cầu thường đó sẽ được đưa vào cuối và được pop ra trước GAP1.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

Hàng đợi FIFO được thực hiện bằng cách thêm yêu cầu thường với append và phục vụ ở đầu bằng popleft. add_urgent dùng appendleft để đưa yêu cầu gấp lên đầu.

Nếu thêm lần lượt G1 rồi G2 bằng add_urgent, thứ tự trong hàng sẽ đặt G2 trước G1. G2 được phục vụ trước, đúng đặc tả: yêu cầu gấp đến sau đứng trước yêu cầu gấp đến trước.

## 4. Hàng rỗng

serve kiểm tra hàng trước khi lấy phần tử. Nếu hàng rỗng thì trả về None. Không thêm None vào recent, vì đây không phải mã của một yêu cầu đã được phục vụ; danh sách gần nhất chỉ lưu các yêu cầu thực sự được phục vụ.

## 5. recent với maxlen

recent dùng deque(maxlen=3) và appendleft. Mỗi mã mới được thêm bên trái; khi đã có đủ ba mã, mã cũ nhất ở bên phải sẽ tự bị loại bỏ.

Nếu dùng append thay cho appendleft, mã mới nhất sẽ nằm bên phải và mã cũ nhất nằm bên trái. Khi đó recent_list cần trả về list(reversed(self.recent)) để vẫn hiển thị mã mới nhất trước.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: serve() | Trả về None; recent là [] | Trả về None; recent là [] |
| add_urgent(G1), add_urgent(G2), serve(), serve() | Phục vụ G2 rồi G1; recent là [G1, G2] | Phục vụ G2 rồi G1; recent là [G1, G2] |
| add(A), add(B), add(C), add(D), add(E), phục vụ 5 lượt | Phục vụ A, B, C, D, E; recent là [E, D, C] | Phục vụ A, B, C, D, E; recent là [E, D, C] |
| add(A), add(B), add_urgent(G1), serve(), add(C), serve(), add_urgent(G2), serve(), serve() | Phục vụ G1, A, G2, B; còn C trong hàng; recent là [B, G2, A] | Phục vụ G1, A, G2, B; còn C trong hàng; recent là [B, G2, A] |

## 7. Độ phức tạp

| Thao tác | Big-O |
|---|---|
| add | O(1) |
| add_urgent | O(1) |
| serve | O(1) |
| recent_list | O(1), vì recent có tối đa 3 phần tử |

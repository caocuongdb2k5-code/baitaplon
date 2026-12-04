# Bài Nói & Cách Trình Bày Khi Bảo Vệ Đồ Án (Không Dùng Slide)

Tài liệu này viết theo dạng **bảo vệ trực tiếp với giảng viên** (mở VS Code + chạy `.\hotel.exe` trên terminal để vừa nói vừa chỉ code và demo). Tổng thời gian khoảng **6 – 8 phút**, nói chậm rãi, rõ ý, đúng trọng tâm OOP.

---

## A. Cách nói & Phong thái để ghi điểm ngay từ đầu

1. **Chuẩn bị sẵn màn hình trước khi tới lượt:**
   - Mở sẵn **VS Code** với 4 tab quan trọng nhất: `src/Room.h`, `src/RoomManager.h`, `src/BookingManager.h`, `src/ReportManager.h`.
   - Mở sẵn **Terminal** tại thư mục dự án, gõ sẵn `.\hotel.exe` (chưa bấm Enter hoặc đã chạy sẵn menu chính) để lúc chuyển sang demo không bị lúng túng.
2. **Cách nói hiệu quả (quy tắc 3 điểm):**
   - **Không đọc thuộc lòng từng chữ**, hãy nhớ **khung 5 phần**: *(1) Bài toán & Cấu trúc -> (2) Điểm ăn tiền OOP -> (3) Nghiệp vụ thực tế -> (4) Demo trực tiếp -> (5) Kết thúc mời thầy/cô hỏi*.
   - **Vừa nói vừa chỉ tay / click chuột vào code:** Khi nhắc tới kế thừa/đa hình thì bấm sang tab `Room.h`, nhắc tới Smart Pointer thì bấm sang `RoomManager.h` — thầy cô sẽ thấy ngay bạn nắm chắc code mình viết.
   - **Nhấn giọng ở các từ khóa kỹ thuật:** *“lớp cơ sở trừu tượng”*, *“hàm thuần ảo”*, *“virtual destructor”*, *“unique_ptr tránh object slicing”*, *“máy trạng thái phòng”*, *“tách tính toán khỏi hiển thị”*.
   - **Nếu thầy cô ngắt lời để hỏi ngang:** Dừng lại mỉm cười, trả lời thẳng vào ý hỏi rồi mới hỏi lại: *“Em xin phép trình bày tiếp phần demo ạ”*.

---

## B. Bài nói chi tiết theo từng nhịp (Đọc & Luyện nói)

### Nhịp 1: Mở đầu & Giới thiệu bài toán (~45 giây)

> **Cách nói:** Nhìn thẳng về phía thầy/cô, nói tự tin, tốc độ vừa phải.

**Lời nói:**
> “Em chào thầy/cô ạ. Hôm nay em xin phép trình bày bài tập lớn môn Lập trình Hướng đối tượng của em: **Phần mềm Quản lý Khách sạn** viết bằng **C++17**, chạy trên terminal và lưu trữ dữ liệu bằng file **JSON** thông qua thư viện `nlohmann/json`.
>
> Về bài toán, phần mềm giải quyết trọn vẹn quy trình vận hành thực tế của lễ tân và quản lý khách sạn: từ quản lý danh sách phòng, thông tin khách hàng, đặt phòng – check-in – ghi nhận dịch vụ phát sinh – check-out xuất hóa đơn, quản lý khuyến mãi theo quý, cho tới thống kê báo cáo 12 tháng và một chatbox trợ lý nội bộ giúp nhân viên tra cứu nhanh dữ liệu.”

---

### Nhịp 2: Giải thích kiến trúc & Điểm nổi bật về OOP (~2 phút)

> **Cách nói:** Lúc này bấm chuột lần lượt qua `src/Room.h`, `src/RoomManager.h`, `src/IChatEngine.h` và `src/main.cpp` để vừa nói vừa minh họa.

**Lời nói:**
> “Trước khi demo chương trình, em xin phép nói nhanh về cách em tổ chức kiến trúc và áp dụng OOP trong mã nguồn ạ.
>
> Toàn bộ dự án gồm `24` file `.h` và `23` file `.cpp` trong thư mục `src/`, được em tách rõ thành **3 tầng**:
> - **Tầng giao diện** là `Menu` và `InputUtils`: chỉ làm nhiệm vụ hiển thị menu, kiểm tra dữ liệu nhập để không bị trôi lệnh hay lặp vô hạn, và bọc toàn bộ lời gọi xử lý trong `try/catch` để chương trình không bao giờ bị sập.
> - **Tầng nghiệp vụ** gồm `7` lớp Manager như `RoomManager`, `BookingManager`, `ServiceManager`, `InvoiceManager`, `ReportManager`... Các lớp này được kết nối với nhau từ `main.cpp` bằng **Dependency Injection** qua tham chiếu, và tuyệt đối không chứa `cin`/`cout` lẫn vào logic tính toán.
> - **Tầng dữ liệu và tiện ích** gồm các lớp Entity có sẵn hàm `toJson()`/`fromJson()`, cùng `JsonUtils` và `TimeUtils`.
>
> *(Mở tab `src/Room.h`)*
> Về các nguyên lý OOP, điểm thể hiện rõ nhất là hệ thống phân cấp phòng. Em thiết kế `Room` là **lớp cơ sở trừu tượng** với 3 hàm thuần ảo là `getType()`, `getPricePerDay()` và `getAmenities()`, kèm theo **`virtual ~Room()`** để đảm bảo hủy đúng lớp con. Từ `Room` kế thừa ra 3 lớp là `SingleRoom`, `DoubleRoom` (nhân hệ số giá `1.2`) và `VipRoom` (nhân hệ số `1.5`).
>
> *(Mở tab `src/RoomManager.h`)*
> Trong `RoomManager`, thay vì dùng `vector<Room>` gây cắt đối tượng (*object slicing*) hay con trỏ thô dễ rò rỉ bộ nhớ, em dùng **`std::vector<std::unique_ptr<Room>>`** kết hợp hàm Factory `createRoom()` để tự động giải phóng bộ nhớ theo cơ chế RAII, mà vẫn giữ được tính đa hình khi tính tiền hay lưu JSON.
>
> *(Mở nhanh tab `src/IChatEngine.h`)*
> Tương tự cho phần chatbox, em tách interface `IChatEngine` chỉ có hàm thuần ảo `reply()`, còn `KeywordChatEngine` cài đặt interface đó và chỉ nhận tham chiếu `const` tới các Manager để đảm bảo trợ lý chỉ được đọc, không thể sửa xóa dữ liệu.”

---

### Nhịp 3: Nhấn mạnh chiều sâu nghiệp vụ (~1 phút)

> **Cách nói:** Chuyển sang `src/BookingManager.h` và `src/ReportManager.h`, nói chậm ở 3 chi tiết “ăn điểm” này vì giảng viên rất thích sinh viên xử lý được tình huống thực tế.

**Lời nói:**
> “Ngoài chuẩn OOP, em có xử lý kỹ một số ràng buộc nghiệp vụ thực tế để hệ thống sát với bài toán thật:
> 1. **Máy trạng thái phòng** trong `BookingManager`: phòng chuyển tuần tự qua 4 trạng thái `AVAILABLE -> BOOKED -> OCCUPIED -> CLEANING -> AVAILABLE`. Khách trả phòng xong không trống ngay mà sang trạng thái `Đang dọn`, phải xác nhận dọn xong mới được đặt lại.
> 2. **Chốt giá dịch vụ và khuyến mãi theo thời điểm** trong `ServiceUsage` và `InvoiceManager`: mỗi lần khách dùng dịch vụ sẽ lưu lại đơn giá tại thời điểm dùng (`unitPriceAtUse`), nên sau này quản lý có tăng giá dịch vụ thì hóa đơn cũ cũng không bị sai lệch. Khuyến mãi thì tự động lấy theo **quý của ngày check-out thực tế**, ưu tiên đúng loại phòng rồi mới tới mức chung `ALL`.
> 3. **Thống kê chính xác** trong `ReportManager`: các hàm tính doanh thu, số khách theo lượt/CCCD duy nhất, hay tỷ lệ lấp đầy đều trả về `struct`/`map` riêng biệt với các hàm `print*`. Đặc biệt nếu có booking ở vắt qua 2 tháng, thuật toán sẽ đếm từng ngày (có xét năm nhuận) để chia đúng số đêm về cho từng tháng.
>
> Ngoài ra khi lưu file JSON qua `JsonUtils`, em cho ghi ra file tạm `.tmp` rồi mới đổi tên để tránh mất dữ liệu nếu bị ngắt giữa chừng.”

---

### Nhịp 4: Chuyển sang Demo trực tiếp (~3 phút)

> **Cách nói:** *“Sau đây em xin phép chạy chương trình để demo các luồng chính trên bộ dữ liệu mẫu gồm 12 phòng, 16 khách hàng và 20 booking năm 2026 ạ.”*
> Chạy lệnh `.\hotel.exe` và đi qua đúng **4 thao tác gọn nhẹ** (tránh bấm lan man mất thời gian):

1. **Thao tác 1 — Xem phòng & Xác nhận dọn phòng (Menu `1`):**
   - Bấm `1` -> `4` (Xem tất cả phòng):
     > *“Như thầy/cô thấy trên bảng, hệ thống đang có đủ 4 trạng thái phòng: Trống, Đang đặt, Đang thuê và Đang dọn. Ví dụ phòng `P104` vừa check-out nên đang ở trạng thái `Dang don`.”*
   - Bấm `7` -> nhập `P104`:
     > *“Khi nhân viên báo dọn xong, em xác nhận chuyển `P104` về `AVAILABLE` để nhận khách mới.”*
   - Bấm `0` quay về menu chính.

2. **Thao tác 2 — Ghi dịch vụ & Check-out tự động xuất hóa đơn (Menu `4` rồi `3`):**
   - Bấm `4` -> `2` (Thêm dịch vụ cho booking đang ở): nhập booking `B017` (khách Phan Bảo Uyên đang ở phòng `P201`), mã dịch vụ `S05` (Cà phê sữa), số lượng `2`.
     > *“Ở đây hệ thống chỉ cho ghi dịch vụ với booking đang ở trạng thái `CHECKED_IN`, và tự khóa đơn giá `35000 VND` vào lịch sử dùng.”*
   - Bấm `0` -> vào `3` -> `3` (Check-out & Xuất hóa đơn): nhập `B017`.
     > *“Ngay khi check-out `B017`, `BookingManager` chuyển phòng `P201` sang `Đang dọn`, đồng thời `InvoiceManager` tự động lấy giá đa hình của `DoubleRoom` (`x1.2`), cộng tiền dịch vụ, trừ khuyến mãi Quý 4 cho phòng `DOUBLE` (`5%`), in hóa đơn căn cột ra màn hình và lưu luôn thành file `invoices/hoadon_B017.txt`.”*
   - Bấm `0` quay về menu chính.

3. **Thao tác 3 — Báo cáo thống kê 12 tháng (Menu `6`):**
   - Bấm `6` -> `6` (Xem đầy đủ & xuất file báo cáo) -> nhập `2026`.
     > *“Ở phần báo cáo năm 2026, chương trình tổng hợp doanh thu từng tháng, số lượt khách và số CCCD duy nhất, tỷ lệ lấp đầy/phòng trống, vẽ biểu đồ cột so sánh lượt đặt phòng, và xuất toàn bộ ra `reports/baocao_2026.txt`.”*
   - Bấm `0` quay về menu chính.

4. **Thao tác 4 — Chatbox trợ lý nội bộ & Thoát lưu dữ liệu (Menu `8` rồi `0`):**
   - Bấm `8`, gõ lần lượt 3 câu hỏi (không dấu hoặc có dấu đều được):
     - `phong nao dang thue` *(chỉ còn `B018` - `P301` do `B017` vừa check-out)*
     - `doanh thu thang 10`
     - `goi y phong duoi 500k`
   - Gõ `thoat` để về menu chính, rồi bấm **`0`** để thoát chương trình.
     > *“Khi chọn `0. Thoat`, chương trình lưu đồng bộ lại toàn bộ 7 file JSON trong thư mục `data/`. Em xin kết thúc phần trình bày, rất mong nhận được câu hỏi và góp ý từ thầy/cô ạ.”*

---

## C. Checklist 30 giây trước khi vào phòng bảo vệ

- [ ] **Biên dịch sạch:** Không sửa code sát giờ mà chưa chạy lại `g++ -std=c++17 -Wall -Wextra -Ithird_party src/*.cpp -static -o hotel`.
- [ ] **Giữ dữ liệu demo sạch:** Nếu vừa tập demo làm check-out `B017` hay đổi `P104` xong, nhớ cân nhắc giữ nguyên hoặc reset lại dữ liệu trước lúc thi thật (hiện tại `B017` và `B018` đang ở, `P104` đang dọn).
- [ ] **Đọc kỹ 10 câu hỏi ở `doc/ON_TAP_VAN_DAP.md`:** Trọng tâm là `virtual ~Room()`, `unique_ptr<Room>`, *object slicing*, `ReportManager` tách tính/in, `ServiceUsage` snapshot giá, `JsonUtils` ghi `.tmp`.

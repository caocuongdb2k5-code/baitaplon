# Tai Lieu Doc Hieu Du An & On Tap Van Dap (OOP C++17)

Tai lieu nay giup ban nam chac toan bo kien truc, luong chay cua du an **Quan ly Khach san** (24 file `.h` va 23 file `.cpp` trong `src/`) va tra loi tu tin khi thay co hoi van dap.

---

## PHAN 1: BUC TRANH TONG QUAN DU AN

### 1.1. Ban do toan bo ma nguon trong `src/`

Du an chia thanh **4 nhom** ro rang, khong chong cheo nhiem vu:

1. **Nhom Entity (Doi tuong du lieu + validate + `toJson`/`fromJson`):**
   - `Enums.h`: dinh nghia `RoomStatus`, `BookingStatus`, `ServiceCategory` va cac ham doi qua lai chuoi hien thi / chuoi JSON.
   - `Room.h/.cpp`, `SingleRoom.h/.cpp`, `DoubleRoom.h/.cpp`, `VipRoom.h/.cpp`: cay ke thua da hinh cho phong.
   - `Customer.h/.cpp`: khach hang (`cccd` 12 so, `name`, `phone` 10 so).
   - `Booking.h/.cpp`: don dat phong (`B001`, `B002`...), luu `cccd`, `roomId`, gio du kien/thuc te, `status`.
   - `Service.h/.cpp` & `ServiceUsage.h/.cpp`: danh muc dich vu va nhat ky dung dich vu theo booking.
   - `Promotion.h/.cpp`: khuyen mai theo `(quarter, roomType)`.
   - `Invoice.h/.cpp`: hoa don thanh toan va ham `print(...)` can cot.
2. **Nhom Manager (Tang Nghiep vu - Business Logic):**
   - `RoomManager.h/.cpp`: quan ly danh sach `unique_ptr<Room>`, Factory tao phong, chuyen trang thai phong an toan.
   - `CustomerManager.h/.cpp`: CRUD va tim kiem khach theo CCCD, SDT, ten.
   - `BookingManager.h/.cpp`: dieu phoi dat phong, huy, check-in, check-out, xac nhan don phong xong.
   - `ServiceManager.h/.cpp`: quan ly danh muc dich vu & ghi nhan dich vu phat sinh cho booking dang o.
   - `PromotionManager.h/.cpp`: quan ly khuyen mai va tra cuu `%` giam gia.
   - `InvoiceManager.h/.cpp`: tinh tien phong + dich vu - khuyen mai, sinh `INVxxx` va xuat file `invoices/hoadon_<bookingId>.txt`.
   - `ReportManager.h/.cpp`: tinh toan thong ke 12 thang va xuat bao cao `reports/baocao_<nam>.txt`.
3. **Nhom Chatbox tro ly noi bo:**
   - `IChatEngine.h`: interface thuan ao chi co ham `reply(question)`.
   - `KeywordChatEngine.h/.cpp`: cai dat `IChatEngine`, chuan hoa tieng Viet (co dau/khong dau), nhan dien y dinh tu khoa va chi doc du lieu qua `const` reference toi 7 Manager.
4. **Nhom Giao dien & Tien ich:**
   - `Menu.h/.cpp` & `main.cpp`: khoi tao cac Manager (Dependency Injection), nap/luu JSON, hien thi 8 menu chuc nang va boc `try/catch`.
   - `JsonUtils.h/.cpp`: doc mang JSON an toan, ghi an toan qua file `.tmp` roi doi ten.
   - `TimeUtils.h/.cpp`: parse/format `"YYYY-MM-DD HH:MM"`, tinh quy, tinh so ngay thue.
   - `InputUtils.h/.cpp`: nhap so/chuoi/ngay gio chong troi lenh va lap vo han khi nhap sai.

### 1.2. Luong khoi dong va van hanh tu `main.cpp`

1. `main()` trong `src/main.cpp` khoi tao lan luot 7 Manager va truyen tham chieu phu thuoc vao constructor (Dependency Injection):
   - `RoomManager`, `CustomerManager` (khong phu thuoc ai)
   - `BookingManager` nhan `RoomManager&`, `CustomerManager&`
   - `ServiceManager` nhan `const BookingManager&`
   - `PromotionManager` (doc lap)
   - `InvoiceManager` nhan `const` reference toi `BookingManager`, `RoomManager`, `CustomerManager`, `ServiceManager`, `PromotionManager`
   - `ReportManager` nhan `const` reference toi `RoomManager`, `BookingManager`, `InvoiceManager`, `CustomerManager`
2. `Menu::run()` goi `loadAllData()` de nap toan bo 7 file JSON trong `data/`, chay vong lap menu chinh, moi thao tac goi Manager deu duoc boc trong `try/catch(const std::exception&)`.
3. Khi chon `0. Thoat`, `Menu::run()` goi `saveAllData()` de dong bo toan bo du lieu ra `data/*.json`. (Ngoai ra cac thao tac dat/huy/check-in/check-out, them dich vu, tao hoa don, sua khuyen mai cung luu ngay xuong file de tranh mat du lieu neu tat dot ngot.)

---

## PHAN 2: DOC HIEU SAU 4 FILE XUONG SONG

Day la 4 file thay co hay mo ra hoi nhat vi chung chua toan bo tinh than OOP va logic nghiep vu chinh cua bai.

### 2.1. `src/Room.h` (+ `SingleRoom.h`, `DoubleRoom.h`, `VipRoom.h`) — Truu tuong & Da hinh

- **Ban chat thiet ke:**
  - `Room` la **lop co so truu tuong** (Abstract Base Class) vi chua 3 ham thuan ao (`= 0`):
    - `virtual std::string getType() const = 0;`
    - `virtual double getPricePerDay() const = 0;`
    - `virtual std::string getAmenities() const = 0;`
  - Vi co ham thuan ao nen khong the tao truc tiep doi tuong `Room r(...)` ma bat buoc phai thong qua cac lop con cu the:
    - `SingleRoom`: `getType()` -> `"SINGLE"`, `getPricePerDay()` -> `getBasePrice()`, tien ich `"1 giuong don, TV"`.
    - `DoubleRoom`: `getType()` -> `"DOUBLE"`, `getPricePerDay()` -> `getBasePrice() * 1.2`, tien ich `"1 giuong doi, TV, dieu hoa"`.
    - `VipRoom`: `getType()` -> `"VIP"`, `getPricePerDay()` -> `getBasePrice() * 1.5`, tien ich `"giuong lon, bon tam, an sang, minibar"`.
  - Cac ham ao dung chung (`toString()`, `display()`, `toJson()`) duoc cai dat san o `Room` nhung ben trong lai goi toi cac ham ao `getType()`, `getPricePerDay()`, `getAmenities()`. Nho co che **rang buoc dong (dynamic binding)**, khi goi `roomPtr->toJson()` hay `roomPtr->toString()`, no tu dong lay dung loai phong va don gia cua lop con.
  - `virtual ~Room() = default;`: destructor ao de dam bao huy dung doi tuong lop con khi xoa qua con tro/smart pointer kieu `Room`.

### 2.2. `src/BookingManager.h` — Dieu phoi nghiep vu & May trang thai phong

- **Ban chat thiet ke:**
  - `BookingManager` la trung tam dieu phoi giua **Khach (`CustomerManager`)**, **Phong (`RoomManager`)** va **Don dat (`Booking`)**.
  - No giu `RoomManager&` va `CustomerManager&` (tham chieu khong `const` toi `RoomManager` vi can goi `markBooked`, `markOccupied`, `markCleaning`, `markAvailable` de doi trang thai phong dong bo voi trang thai booking).
- **4 ham nghiep vu cot loi (phai nho thu tu kiem tra):**
  1. `createBooking(cccd, roomId, expIn, expOut)`:
     - Kiem tra theo thu tu: (1) khach co `cccd` ton tai -> (2) phong `roomId` ton tai -> (3) phong dang `AVAILABLE` -> (4) `expOut > expIn`.
     - Sinh ma tu tang `B001`, `B002`... (`generateNextBookingId()`), goi `roomManager.markBooked(roomId)`, them `Booking` trang thai `RESERVED`, roi `saveAll()` luu ca `rooms.json` lan `bookings.json`.
  2. `cancelBooking(bookingId)`:
     - Chi cho huy khi booking dang `RESERVED`. Chuyen phong ve `AVAILABLE` (`markAvailable`), booking thanh `CANCELLED`.
  3. `checkIn(bookingId, actualCheckInTime)`:
     - Chi cho khi booking dang `RESERVED` va phong dang `BOOKED`. Ghi gio thuc te (mac dinh gio hien tai) vao `actualCheckIn`, goi `markOccupied`, doi booking thanh `CHECKED_IN`.
  4. `checkOut(bookingId, actualCheckOutTime)`:
     - Chi cho khi booking dang `CHECKED_IN`. Kiem tra `actualCheckOut >= actualCheckIn`. Goi `markCleaning`, ghi `actualCheckOut`, doi booking thanh `CHECKED_OUT`, tra ve `Booking` de tang tren goi tiep `InvoiceManager::createInvoice`.
  5. `finishCleaning(roomId)`:
     - Chi cho khi phong dang `CLEANING`, chuyen ve `AVAILABLE`.

### 2.3. `src/InvoiceManager.h` — Ket hop da nguon & Chot so lieu lich su

- **Ban chat thiet ke:**
  - `InvoiceManager` nhan `const` reference toi **ca 5 Manager** (`BookingManager`, `RoomManager`, `CustomerManager`, `ServiceManager`, `PromotionManager`). No chi doc du lieu tu 5 Manager do de tinh toan va ghi ra `invoices.json` + file text `invoices/hoadon_<bookingId>.txt`.
- **Cong thuc va thu tu trong `createInvoice(bookingId)`:**
  1. Kiem tra booking ton tai, trang thai phai la `CHECKED_OUT`, va chua tung tao hoa don cho `bookingId` do (tranh xuat trung).
  2. Lay `days = TimeUtils::calculateRentalDays(actualCheckIn, actualCheckOut)` = `max(1, ceil((out - in) / 86400.0))` (o duoi 24h van tinh toi thieu 1 ngay).
  3. Lay don gia phong **da hinh**: `pricePerDay = room->getPricePerDay()`.
  4. `roomCost = days * pricePerDay`.
  5. `serviceCost = serviceManager.calcServiceTotal(bookingId)` (cong `quantity * unitPriceAtUse`).
  6. Lay quy theo **NGAY CHECK-OUT THUC TE**: `quarter = TimeUtils::getQuarter(booking->getActualCheckOut())`.
  7. Lay phan tram giam: `discountPercent = promotionManager.getDiscount(quarter, room->getType())` (uu tien dung loai phong, khong co moi lay `"ALL"`, khong co nua tra `0`).
  8. `discountAmount = (roomCost + serviceCost) * discountPercent / 100.0` va `total = roomCost + serviceCost - discountAmount`.
  9. Luu snapshot day du thong tin (`customerName`, `roomType`, `pricePerDay`,...) vao `Invoice` de du sau nay khach sua ten hay phong doi gia thi hoa don cu van dung nguyen ven.

### 2.4. `src/ReportManager.h` — Tach tinh toan (Data) khoi Trinh bay (View)

- **Ban chat thiet ke:**
  - `ReportManager` dung 4 `const` reference (`RoomManager`, `BookingManager`, `InvoiceManager`, `CustomerManager`).
  - Tat ca cac ham thong ke **khong in truc tiep ra `std::cout`** ma tra ve kieu du lieu sach (`std::map<int, double>`, `std::map<int, MonthlyGuestStats>`, `std::vector<MonthlySummaryRow>`, `CurrentAvailabilityStats`).
  - Cac ham `print*` nhan `std::ostream& os` nen co the in ra man hinh (`std::cout`) hoac in ra file (`std::ofstream` trong `exportReportToFile`) bang cung mot code dinh dang.
- **Chi tiet 4 chi so thong ke quan trong:**
  1. `getMonthlyRevenue(year)`: cong `inv.getTotal()` theo thang cua `inv.getCheckOut()` trong `year`.
  2. `getMonthlyGuestStats(year)`: voi booking `CHECKED_IN` hoac `CHECKED_OUT` co `actualCheckIn` trong `year`, dem ca 2 chi so: `checkedInBookings` (so luot) va `distinctCustomers` (dung `std::set<std::string>` loc theo CCCD duy nhat trong thang).
  3. `getMonthlyRoomNights(year)` & `getMonthlyOccupancyRate(year)`:
     - Booking vat qua 2 thang (vi du `2026-06-29` den `2026-07-02`) duoc chia dung tung dem cho tung thang bang cach lap `DateYMD` tung ngay (`nextDate`, xu ly nam nhuan cho thang 2).
     - Neu check-in va check-out trong cung 1 ngay thi tinh 1 phong-dem tai ngay do.
     - Cong thuc lap day: `(nights[m] / (totalRooms * daysInMonth(year, m))) * 100.0`, co kiem tra `totalRooms == 0` de tranh chia cho 0.
     - Ty le trong theo thang = `100.0 - occupancy[m]`, tach biet voi `getCurrentAvailability()` (ty le phong `AVAILABLE` ngay luc hien tai).
  4. `getMonthlyBookingCounts(year)`: dem booking khac `CANCELLED` theo thang `expectedCheckIn`.

---

## PHAN 3: BO CAU HOI VAN DAP TRONG TAM & GOI Y TRA LOI

### Cau 1: Tai sao lop `Room` phai co `virtual ~Room() = default;`?
- **Tra loi ngan gon:** Vi `RoomManager` luu danh sach phong bang con tro lop co so `std::unique_ptr<Room>` nhung thuc te tro toi doi tuong lop con (`SingleRoom`, `DoubleRoom`, `VipRoom`).
- **Neu khong co `virtual`:** Khi xoa phong hoac khi `unique_ptr<Room>` bi huy luc ket thuc chuong trinh, C++ chi goi destructor cua lop cha `Room` ma **khong goi destructor cua lop con** -> trong C++ day la *Undefined Behavior* (va neu lop con co tai nguyen rieng se bi ro ri bo nho - memory leak). Co `virtual` thi vtable se dam bao huy tu lop con truoc roi moi toi lop cha.

### Cau 2: Tai sao `RoomManager` dung `std::vector<std::unique_ptr<Room>>` thay vi `std::vector<Room>` hay `std::vector<Room*>`?
- **Khong dung duoc `std::vector<Room>` vi 2 ly do:**
  1. `Room` la lop truu tuong (co ham thuan ao `= 0`), trinh bien dich cam tao doi tuong `Room` truc tiep.
  2. Gia su `Room` khong thuan ao thi luu theo gia tri van gay loi **Object Slicing (cat doi tuong)**: khi nhet `VipRoom` vao `vector<Room>`, phan mo rong va vtable cua `VipRoom` bi cat mat, goi `getPricePerDay()` se khong con da hinh nua.
- **Dung `unique_ptr<Room>` hon `Room*` (raw pointer) o cho:**
  - `unique_ptr` ap dung RAII, tu dong `delete` khi `removeRoom` (`rooms.erase(it)`) hoac khi `RoomManager` bi huy -> khong bao gio quen `delete` gay leak bo nho.
  - The hien ro quyen so huu doc quyen (*single ownership*): `RoomManager` la chu so huu duy nhat cua cac doi tuong phong; cac cho khac chi muon con tro tho `const Room*` de doc (`findRoom`, `filterByType`).

### Cau 3: Tai sao `ReportManager` khong in thang ket qua trong ham tinh toan ma phai tra ve `struct`/`map`?
- **Tra loi theo nguyen ly Single Responsibility (SRP):**
  1. Tach biet **Logic tinh toan** khoi **Giao dien hien thi**: ham tinh chi lo so lieu chinh xac, ham `print*` chi lo ke bang dep.
  2. **Tai su dung duoc ket qua:** `KeywordChatEngine` co the goi truc tiep `reportManager.getMonthlyRevenue(year)` hoac `getMonthlyOccupancyRate(year)` de lay dung 1 con so tra loi chatbox ma khong bi dinh khung bang ke cua terminal.
  3. **De kiem thu (Unit Test) va mo rong:** Co the viet test kiem tra gia tri `map`/`struct` tra ve, hoac sau nay doi tu console sang giao dien web/GUI ma khong can sua code tinh toan trong `ReportManager`.

### Cau 4: Tai sao `RoomManager` lai co ham `static createRoom(...)` (Factory)?
- Khi doc file `data/rooms.json` hoac khi nguoi dung chon loai phong `"SINGLE"` / `"DOUBLE"` / `"VIP"` luc them/sua phong, ta chi co **chuoi ten loai phong**.
- Ham `createRoom` dong vai tro **Factory Method**: tap trung logic chuyen chuoi thanh dung lop con (`make_unique<SingleRoom>`, `DoubleRoom`, `VipRoom`) tai mot cho duy nhat. Neu sau nay them `SuiteRoom`, chi can them 1 nhanh trong `createRoom` ma khong phai sua khap noi.
- Ngoai ra khi doi loai phong trong `RoomManager::updateRoom`, khong the bien mot `SingleRoom` dang ton tai thanh `VipRoom` bang setter duoc, ma phai tao doi tuong lop con moi qua `createRoom` giu nguyen `id` va `status` de thay the trong vector.

### Cau 5: Tai sao trong `Booking`, `cccd` va `roomId` luu dang `std::string` ma khong luu con tro `Customer*` hay `Room*`?
- **Tranh loi treo con tro (Dangling Pointer):** `CustomerManager` va `RoomManager` luu du lieu trong `std::vector`. Khi `push_back` lam `vector` cap phat lai bo nho (reallocation) hoac khi `removeRoom` xoa phan tu, dia chi vung nho cu bi thay doi/huy — neu `Booking` giu `Customer*` se bi loi truy cap bo nho rac ngay lap tuc.
- **De doc/ghi JSON:** Khi luu xuong `bookings.json`, chi can ghi `"cccd"` va `"roomId"` nhu khoa ngoai (Foreign Key) trong CSDL, khong lo vong lap tham chieu.

### Cau 6: Tai sao `BookingManager` nhan `RoomManager&` (khong `const`), con `InvoiceManager` va `KeywordChatEngine` lai nhan `const ...&`?
- `BookingManager` can thay doi trang thai phong (`markBooked`, `markOccupied`, `markCleaning`, `markAvailable`) khi dat/huy/check-in/check-out/don xong -> bat buoc phai dung tham chieu thuong (`RoomManager&`).
- `InvoiceManager`, `ReportManager`, `ServiceManager` va dac biet la `KeywordChatEngine` **khong duoc phep sua** du lieu phong/khach/booking -> truyen `const` reference de **trinh bien dich khoa cung quyen chi doc** (const-correctness), lo vo tinh goi ham sua se bao loi ngay luc bien dich.

### Cau 7: Tai sao `ServiceUsage` phai luu `serviceName` va `unitPriceAtUse` thay vi chi luu `serviceId`?
- Vi gia dich vu trong `services.json` co the thay doi theo thoi gian (vi du hom nay "Giat ui" gia 50.000, thang sau tang len 70.000 hoac xoa khoi danh muc).
- Luu **snapshot** (`unitPriceAtUse`, `serviceName`) tai thoi diem goi `ServiceManager::addUsage` dam bao khi doi gia dich vu, cac hoa don cu va cac dong dich vu da dung truoc do khong bi sai lech so tien.

### Cau 8: Tai sao tach `IChatEngine` va `KeywordChatEngine`?
- Ap dung **Abstraction & Dependency Inversion**: `Menu` chi giu `std::unique_ptr<IChatEngine>` va goi `chatEngine->reply(question)`.
- Neu sau nay nang cap chatbot tu bo luat tu khoa sang AI/LLM API, chi can viet them lop `ApiChatEngine : public IChatEngine` va doi 1 dong khoi tao trong `Menu.cpp`, toan bo phan giao dien `handleChatboxMenu` giu nguyen.

### Cau 9: Chuong trinh xu ly loi nhu the nao de khong bi crash khi nguoi dung nhap sai hoac file JSON hong?
- **Khi nhap tu ban phim (`InputUtils`):** Luon doc va kiem tra `std::cin.fail()`, goi `cin.clear()` + `cin.ignore(...)` de xoa bo dem loi (tranh lap vo han neu nguoi dung nhap chu vao cho nhap so).
- **Khi xu ly nghiep vu (`Menu`):** Moi chuc nang goi Manager deu boc trong `try { ... } catch (const std::exception& ex) { ... }` de in `[LOI] ...` roi quay ve menu an toan.
- **Khi doc/ghi JSON (`JsonUtils`):**
  - File chua co hoac file JSON hong hoan toan -> `readJsonArray` in canh bao va tra ve mang rong `[]`, khong crash.
  - Tung phan tu trong mang JSON khi load trong cac Manager deu co `try/catch (const nlohmann::json::exception&)` va `catch (const std::exception&)` rieng -> hong 1 dong thi bo qua dong do va nap tiep cac dong dung.
  - Khi ghi (`writeJsonArray`) ghi ra file `.tmp` truoc, `flush()` kiem tra khong loi moi `rename` de len file that -> tranh mat trang du lieu neu dang ghi bi ngat giua chung.

### Cau 10: Tinh so ngay thue va khuyen mai co gi dac biet?
- **So ngay thue (`TimeUtils::calculateRentalDays`):** `std::max(1, static_cast<int>(std::ceil(diffSeconds / 86400.0)))` — quy dinh khach san: du chi o vai tieng (duoi 24h) van tinh tron 1 ngay; vuot qua 24h lam tron len.
- **Khuyen mai (`PromotionManager::getDiscount`):** Tinh quy theo **thoi gian check-out thuc te** (`TimeUtils::getQuarter(actualCheckOut)`). Khi tra cuu muc giam, uu tien tim quy + dung loai phong (`SINGLE`/`DOUBLE`/`VIP`) truoc; neu khong co moi lay quy + `"ALL"`; khong co nua tra `0%`.

# Kien Truc 3 Tang, Luong Nghiep Vu & Chuan Bi Van Dap

---

## 1. Kien truc 3 tang (3-Tier Architecture)

Du an duoc to chuc theo mo hinh phan tang ro rang:

1. **Tang Giao dien (Presentation Layer):**
   - [`Menu`](../src/Menu.h) (`Menu.cpp`) va [`InputUtils`](../src/InputUtils.h): chi lo hien thi menu, nhan du lieu nhap an toan, boc `try / catch (const std::exception&)` de hien thong bao loi ma khong lam sap chuong trinh.
2. **Tang Nghiep vu (Business Logic Layer):**
   - Cac lop `*Manager` ([`RoomManager`](../src/RoomManager.h), [`CustomerManager`](../src/CustomerManager.h), [`BookingManager`](../src/BookingManager.h), [`ServiceManager`](../src/ServiceManager.h), [`PromotionManager`](../src/PromotionManager.h), [`InvoiceManager`](../src/InvoiceManager.h), [`ReportManager`](../src/ReportManager.h)) va [`KeywordChatEngine`](../src/KeywordChatEngine.h).
   - Khong chua `std::cin` / `std::cout` truc tiep trong logic nghiep vu; cac ham thong ke tra ve `struct` / `map` rieng biet voi ham `print*` nhan `std::ostream&`.
3. **Tang Du lieu & Tien ich (Data & Utility Layer):**
   - Cac lop Entity (`Room`, `Customer`, `Booking`, `Service`, `ServiceUsage`, `Promotion`, `Invoice`) cung cap `toJson()` / `fromJson()`.
   - [`JsonUtils`](../src/JsonUtils.h): doc mang JSON an toan (bo qua phan tu loi va in canh bao, khong crash) va ghi an toan qua file tam roi doi ten (`writeJsonArray`).
   - [`TimeUtils`](../src/TimeUtils.h): phan tich chuoi `"YYYY-MM-DD HH:MM"`, tinh quy, tinh so ngay thue `max(1, ceil((out - in) / 86400.0))`.

---

## 2. May trang thai phong (Room State Machine)

Trang thai phong duoc dieu phoi chat che thong qua `BookingManager` va `RoomManager`:

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE : Them phong moi
    AVAILABLE --> BOOKED : createBooking()
    BOOKED --> AVAILABLE : cancelBooking()
    BOOKED --> OCCUPIED : checkIn()
    OCCUPIED --> CLEANING : checkOut()
    CLEANING --> AVAILABLE : finishCleaning()
```

**Rang buoc quan trong:**
- Khong cho dat phong neu phong khong o trang thai `AVAILABLE`.
- Khong cho check-in neu booking khong o `RESERVED` hoac phong khong o `BOOKED`.
- Chi cho ghi dich vu phat sinh (`ServiceManager::addUsage`) khi booking dang `CHECKED_IN`.
- Chi cho xoa phong khi phong khong o trang thai `BOOKED` hoac `OCCUPIED`.

---

## 3. Luong Check-out & Tu dong tao Hoa don

```mermaid
sequenceDiagram
    actor LeTan as Le tan (Menu)
    participant BM as BookingManager
    participant RM as RoomManager
    participant IM as InvoiceManager
    participant SM as ServiceManager
    participant PM as PromotionManager

    LeTan->>BM: checkOut(bookingId)
    BM->>RM: markCleaning(roomId)
    BM-->>LeTan: Booking (CHECKED_OUT)
    LeTan->>IM: createInvoice(bookingId)
    IM->>RM: findRoom(roomId) -> getPricePerDay()
    IM->>SM: calcServiceTotal(bookingId)
    IM->>PM: getDiscount(quarter(actualOut), roomType)
    IM-->>LeTan: Invoice (da luu invoices.json)
    LeTan->>IM: saveInvoiceToFile(bookingId)
    IM-->>LeTan: invoices/hoadon_<bookingId>.txt
```

---

## 4. Cac file du lieu JSON trong `data/`

| File | Noi dung |
| :--- | :--- |
| `data/rooms.json` | Danh sach phong (`id`, `type`, `basePrice`, `status`). |
| `data/customers.json` | Danh sach khach hang (`cccd`, `name`, `phone`). |
| `data/bookings.json` | Don dat phong va moc thoi gian du kien / thuc te. |
| `data/services.json` | Bang gia danh muc dich vu. |
| `data/service_usage.json` | Nhat ky su dung dich vu theo booking (luu gia tai luc dung). |
| `data/promotions.json` | Chuong trinh khuyen mai theo `(quarter, roomType)`. |
| `data/invoices.json` | Hoa don da xuat sau check-out. |

---

## 5. Goi y tra loi cac cau hoi van dap OOP thuong gap

1. **Tai sao lop `Room` can `virtual ~Room() = default;`?**
   - Vi `RoomManager` luu con tro lop co so `std::unique_ptr<Room>` tro toi doi tuong lop con (`SingleRoom`, `DoubleRoom`, `VipRoom`). Neu destructor khong `virtual`, khi huy qua con tro co so se khong goi destructor cua lop con (undefined behavior).
2. **Tai sao dung `std::vector<std::unique_ptr<Room>>` ma khong dung `std::vector<Room>`?**
   - `Room` la lop truu tuong (co ham thuan ao) nen khong the khoi tao truc tiep; dong thoi luu gia tri `Room` se gay cat doi tuong (*object slicing*) mat tinh da hinh. `unique_ptr<Room>` vua giu duoc da hinh vua tu dong quan ly bo nho.
3. **Tai sao `ServiceUsage` lai luu them `serviceName` va `unitPriceAtUse`?**
   - De dam bao tinh lich su nghiep vu: neu quan ly tang gia dich vu hoac doi ten dich vu trong `services.json`, cac hoa don va lan su dung cu cua khach van giu nguyen dung gia tai thoi diem khach da su dung.
4. **Tai sao tach `IChatEngine` khoi `KeywordChatEngine`?**
   - Ap dung tinh truu tuong & Dependency Inversion: `Menu` chi phu thuoc vao giao dien `IChatEngine`, sau nay muon thay bang AI/LLM API hay engine khac chi can tao lop con moi implement `IChatEngine` ma khong phai sua `Menu`.
5. **Tai sao `ReportManager` tach ham tra `struct`/`map` rieng voi ham `print*`?**
   - Tach logic tinh toan khoi dinh dang hien thi: `KeywordChatEngine` hoac unit test co the goi truc tiep `getMonthlyRevenue`, `getMonthlyOccupancyRate` de lay so lieu tho ma khong bi dinh chuoi in ra man hinh.


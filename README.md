# He Thong Quan Ly Khach San (C++17 OOP)

Bai tap lon mon **Lap trinh Huong doi tuong (OOP)** xay dung phan mem quan ly khach san chay tren terminal/console bang **C++17**, luu tru du lieu bang file **JSON** (`nlohmann/json`) va khong su dung co so du lieu ngoai.

## 1. Mo ta bai toan & Chuc nang chinh

Phan mem ho tro nhan vien le tan / quan ly khach san thuc hien tron ven nghiep vu van hanh:

1. **Quan ly phong (`Room`, `SingleRoom`, `DoubleRoom`, `VipRoom`, `RoomManager`)**:
   - Them, sua, xoa, xem danh sach, loc theo loai phong (`SINGLE`, `DOUBLE`, `VIP`) va trang thai (`AVAILABLE`, `BOOKED`, `OCCUPIED`, `CLEANING`).
   - Xac nhan don phong xong (`CLEANING -> AVAILABLE`).
   - Tinh don gia thue/ngay da hinh theo tung loai phong (`Single = basePrice`, `Double = 1.2 * basePrice`, `VIP = 1.5 * basePrice`).
2. **Quan ly khach hang (`Customer`, `CustomerManager`)**:
   - Them, cap nhat thong tin (kiem tra dinh dang CCCD 12 chu so, SDT 10 chu so).
   - Tra cuu theo CCCD, SDT, ten khach hang va xem lich su luu tru.
3. **Dat phong & Vong doi luu tru (`Booking`, `BookingManager`)**:
   - Dat phong (`AVAILABLE -> BOOKED`), huy dat phong (`BOOKED -> AVAILABLE`), check-in (`BOOKED -> OCCUPIED`), check-out (`OCCUPIED -> CLEANING`) va tu dong tao + xuat hoa don.
4. **Dich vu phat sinh (`Service`, `ServiceUsage`, `ServiceManager`)**:
   - Quan ly danh muc dich vu (`FOOD`, `LAUNDRY`, `OTHER`).
   - Chi cho phep ghi dich vu khi booking dang `CHECKED_IN` va chot don gia tai thoi diem su dung (`unitPriceAtUse`).
5. **Khuyen mai theo quy & Hoa don (`Promotion`, `PromotionManager`, `Invoice`, `InvoiceManager`)**:
   - Ap dung giam gia theo quy check-out thuc te va loai phong (uu tien dung loai phong, sau do den `ALL`).
   - Xuat hoa don ra man hinh va luu file van ban tai `invoices/hoadon_<bookingId>.txt`.
6. **Bao cao thong ke (`ReportManager`)**:
   - Thong ke theo tung thang trong nam: doanh thu, luot khach/CCCD duy nhat, ty le lap day (chia chinh xac so dem voi booking vat qua 2 thang, xu ly nam nhuan), ty le phong trong, bieu do cot ky tu luot dat phong va xuat file `reports/baocao_<nam>.txt`.
7. **Chatbox tro ly noi bo (`IChatEngine`, `KeywordChatEngine`)**:
   - Tro ly tu khoa tieng Viet (co dau va khong dau) chi doc du lieu giup nhan vien tra cuu nhanh phong trong, gia phong, khach dang o, khuyen mai, doanh thu, goi y phong theo ngan sach.

---

## 2. Cau truc thu muc

```text
hotel-management/
|-- data/                  # Du lieu JSON (rooms, customers, bookings, services, ...)
|-- doc/                   # Tai lieu thiet ke & so do UML
|   |-- CLASS_DIAGRAM.md
|   `-- ARCHITECTURE_AND_FLOWS.md
|-- invoices/              # Hoa don thanh toan dang text (hoadon_Bxxx.txt)
|-- reports/               # Bao cao thong ke xuat ra file (baocao_YYYY.txt)
|-- src/                   # Ma nguon C++17 (Entity, Manager, UI, Utils)
|-- third_party/
|   `-- nlohmann/json.hpp  # Thu vien JSON header-only (v3.11.3)
|-- Makefile               # Cau hinh bien dich nhanh
|-- hotel.exe              # File thuc thi da bien dich san (Windows, -static)
`-- README.md
```

---

## 3. Yeu cau moi truong, Bien dich & Cach chay

- **Trinh bien dich:** `g++` ho tro C++17 (da kiem thu tren MinGW-W64 `g++ 16.2.0`).
- **Thu vien:** `nlohmann/json` (da co san trong `third_party/nlohmann/json.hpp`).

### Chay ngay tren Windows (khong can bien dich lai)

```powershell
.\hotel.exe
```

### Bien dich lai tu ma nguon

```powershell
g++ -std=c++17 -Wall -Wextra -Ithird_party src/*.cpp -static -o hotel
.\hotel.exe
```

*(Hoac dung `make` neu may da cai GNU Make — xem chi tiet trong `Makefile`.)*

> **Luu y khi su dung:** Chon muc **`0. Thoat`** o menu chinh de chuong trinh luu day du du lieu ra cac file JSON trong `data/`.

---

## 4. Bo du lieu demo co san

Thu muc `data/` va `invoices/` da duoc nap san du lieu mau de kiem thu ngay:
- **12 phong** (`P101`–`P104`, `P201`–`P204`, `P301`–`P304`) voi du cac trang thai (`7` trong, `2` dang o, `2` dang dat, `1` dang don).
- **16 khach hang**, **6 dich vu**, **6 khuyen mai** (Quy 1–4).
- **20 booking nam 2026** (`B001`–`B015` da check-out + 15 hoa don, `B016` da huy, `B017`–`B018` dang o, `B019`–`B020` dang dat).

---

## 5. Tai lieu chi tiet trong `doc/`

- [So do lop UML & Phan tich OOP](doc/CLASS_DIAGRAM.md)
- [Kien truc 3 tang, Luong nghiep vu & Cau hoi van dap](doc/ARCHITECTURE_AND_FLOWS.md)
- [Tai lieu doc hieu du an & On tap van dap chi tiet](doc/ON_TAP_VAN_DAP.md)
- [Bai noi & Kich ban demo bao ve truc tiep](doc/SLIDE_THUYET_TRINH.md)


# So Do Lop UML (Class Diagram) & Phan Tich OOP

Tai lieu nay mo ta cau truc cac lop trong `src/` theo dung ma nguon C++17 hien tai.

---

## 1. So do lop tang Entity & Chatbox (Ke thua, Da hinh & Interface)

```mermaid
classDiagram
    class Room {
        <<abstract>>
        -string id
        -double basePrice
        -RoomStatus status
        +Room(id, basePrice, status)
        +~Room()*
        +getId() string
        +getBasePrice() double
        +getStatus() RoomStatus
        +setId(id) void
        +setBasePrice(basePrice) void
        +setStatus(status) void
        +getType()* string
        +getPricePerDay()* double
        +getAmenities()* string
        +toString() string
        +display(os) void
        +toJson() json
    }

    class SingleRoom {
        +SingleRoom(id, basePrice, status)
        +getType() string
        +getPricePerDay() double
        +getAmenities() string
    }

    class DoubleRoom {
        +DoubleRoom(id, basePrice, status)
        +getType() string
        +getPricePerDay() double
        +getAmenities() string
    }

    class VipRoom {
        +VipRoom(id, basePrice, status)
        +getType() string
        +getPricePerDay() double
        +getAmenities() string
    }

    Room <|-- SingleRoom
    Room <|-- DoubleRoom
    Room <|-- VipRoom

    class Customer {
        -string cccd
        -string name
        -string phone
        +Customer(cccd, name, phone)
        +getCccd() string
        +getName() string
        +getPhone() string
        +setName(name) void
        +setPhone(phone) void
        +validateCccd(cccd)$ void
        +validatePhone(phone)$ void
        +validateName(name)$ void
        +toString() string
        +toJson() json
        +fromJson(j)$ Customer
    }

    class Booking {
        -string bookingId
        -string cccd
        -string roomId
        -string expectedCheckIn
        -string expectedCheckOut
        -string actualCheckIn
        -string actualCheckOut
        -BookingStatus status
        +Booking(...)
        +setActualCheckIn(time) void
        +setActualCheckOut(time) void
        +setStatus(status) void
        +toString() string
        +toJson() json
        +fromJson(j)$ Booking
    }

    class Service {
        -string serviceId
        -string name
        -double unitPrice
        -ServiceCategory category
        +Service(serviceId, name, unitPrice, category)
        +setName(name) void
        +setUnitPrice(unitPrice) void
        +setCategory(category) void
        +toJson() json
        +fromJson(j)$ Service
    }

    class ServiceUsage {
        -string bookingId
        -string serviceId
        -string serviceName
        -int quantity
        -double unitPriceAtUse
        -string usedAt
        +getTotal() double
        +toJson() json
        +fromJson(j)$ ServiceUsage
    }

    class Promotion {
        -int quarter
        -string roomType
        -double discountPercent
        -string description
        +validateQuarter(quarter)$ void
        +normalizeRoomType(roomType)$ string
        +validateDiscountPercent(percent)$ void
        +toJson() json
        +fromJson(j)$ Promotion
    }

    class Invoice {
        -string invoiceId
        -string bookingId
        -string cccd
        -string customerName
        -string roomId
        -string roomType
        -double pricePerDay
        -string checkIn
        -string checkOut
        -int days
        -double roomCost
        -double serviceCost
        -double discountPercent
        -double discountAmount
        -double total
        -string issuedAt
        -vector~ServiceUsage~ serviceDetails
        +print(os) void
        +print(os, usages) void
        +toJson() json
        +fromJson(j)$ Invoice
    }

    class IChatEngine {
        <<interface>>
        +~IChatEngine()*
        +reply(question)* string
    }

    class KeywordChatEngine {
        -const RoomManager& roomManager
        -const CustomerManager& customerManager
        -const BookingManager& bookingManager
        -const ServiceManager& serviceManager
        -const PromotionManager& promotionManager
        -const InvoiceManager& invoiceManager
        -const ReportManager& reportManager
        +reply(question) string
    }

    IChatEngine <|.. KeywordChatEngine
    Invoice o-- ServiceUsage : serviceDetails
    Booking ..> Customer : cccd
    Booking ..> Room : roomId
    ServiceUsage ..> Booking : bookingId
    ServiceUsage ..> Service : serviceId
```

---

## 2. So do lop tang Manager & Giao dien (Menu)

```mermaid
classDiagram
    class RoomManager {
        -unique_ptr~Room~[] rooms
        -createRoom(type, id, basePrice, status)$ unique_ptr~Room~
        +addRoom(type, id, basePrice) void
        +updateRoom(id, newBasePrice, newType) void
        +removeRoom(id) void
        +findRoom(id) Room*
        +filterByType(type) vector~const Room*~
        +filterByStatus(status) vector~const Room*~
        +markBooked(id) void
        +markOccupied(id) void
        +markCleaning(id) void
        +markAvailable(id) void
        +loadFromFile(path) void
        +saveToFile(path) void
    }

    class CustomerManager {
        -vector~Customer~ customers
        +addCustomer(cccd, name, phone) void
        +updateCustomer(cccd, newName, newPhone) void
        +findByCccd(cccd) Customer*
        +findByPhone(phone) const Customer*
        +searchByName(keyword) vector~const Customer*~
        +loadFromFile(path) void
        +saveToFile(path) void
    }

    class BookingManager {
        -RoomManager& roomManager
        -CustomerManager& customerManager
        -vector~Booking~ bookings
        -int nextBookingNumber
        +createBooking(cccd, roomId, expIn, expOut) const Booking&
        +cancelBooking(bookingId) void
        +checkIn(bookingId, actualCheckInTime) void
        +checkOut(bookingId, actualCheckOutTime) Booking
        +finishCleaning(roomId) void
        +findBooking(bookingId) Booking*
        +getByCustomer(cccd) vector~const Booking*~
        +getActiveBookings() vector~const Booking*~
        +loadFromFile(path) void
        +saveToFile(path) void
    }

    class ServiceManager {
        -const BookingManager& bookingManager
        -vector~Service~ services
        -vector~ServiceUsage~ usages
        +addService(id, name, price, category) void
        +updateService(id, name, price, category) void
        +removeService(id) void
        +addUsage(bookingId, serviceId, quantity) const ServiceUsage&
        +getUsagesByBooking(bookingId) vector~const ServiceUsage*~
        +calcServiceTotal(bookingId) double
        +loadServicesFromFile(path) void
        +saveServicesToFile(path) void
        +loadUsagesFromFile(path) void
        +saveUsagesToFile(path) void
    }

    class PromotionManager {
        -vector~Promotion~ promotions
        +setPromotion(quarter, roomType, percent, desc) void
        +removePromotion(quarter, roomType) void
        +getDiscount(quarter, roomType) double
        +loadFromFile(path) void
        +saveToFile(path) void
    }

    class InvoiceManager {
        -const BookingManager& bookingManager
        -const RoomManager& roomManager
        -const CustomerManager& customerManager
        -const ServiceManager& serviceManager
        -const PromotionManager& promotionManager
        -vector~Invoice~ invoices
        +createInvoice(bookingId) const Invoice&
        +printInvoice(bookingId, os) void
        +saveInvoiceToFile(bookingId) string
        +findInvoice(bookingId) Invoice*
        +loadFromFile(path) void
        +saveToFile(path) void
    }

    class ReportManager {
        -const RoomManager& roomManager
        -const BookingManager& bookingManager
        -const InvoiceManager& invoiceManager
        -const CustomerManager& customerManager
        +getMonthlyRevenue(year) map~int, double~
        +getMonthlyGuestStats(year) map~int, MonthlyGuestStats~
        +getMonthlyOccupancyRate(year) map~int, double~
        +getMonthlyVacancyRate(year) map~int, double~
        +getCurrentAvailability() CurrentAvailabilityStats
        +getMonthlyBookingCounts(year) map~int, int~
        +getAnnualSummary(year) vector~MonthlySummaryRow~
        +printFullReport(year, os) void
        +exportReportToFile(year, reportsDir) string
    }

    class Menu {
        -RoomManager& roomManager
        -CustomerManager& customerManager
        -BookingManager& bookingManager
        -ServiceManager& serviceManager
        -PromotionManager& promotionManager
        -InvoiceManager& invoiceManager
        -ReportManager& reportManager
        -unique_ptr~IChatEngine~ chatEngine
        +run() void
    }

    RoomManager *-- Room : unique_ptr
    CustomerManager *-- Customer
    BookingManager *-- Booking
    ServiceManager *-- Service
    ServiceManager *-- ServiceUsage
    PromotionManager *-- Promotion
    InvoiceManager *-- Invoice

    BookingManager --> RoomManager
    BookingManager --> CustomerManager
    ServiceManager --> BookingManager
    InvoiceManager --> BookingManager
    InvoiceManager --> RoomManager
    InvoiceManager --> CustomerManager
    InvoiceManager --> ServiceManager
    InvoiceManager --> PromotionManager
    ReportManager --> RoomManager
    ReportManager --> BookingManager
    ReportManager --> InvoiceManager
    ReportManager --> CustomerManager
    Menu --> RoomManager
    Menu --> CustomerManager
    Menu --> BookingManager
    Menu --> ServiceManager
    Menu --> PromotionManager
    Menu --> InvoiceManager
    Menu --> ReportManager
    Menu *-- IChatEngine
```

---

## 3. Cac nguyen ly OOP duoc ap dung trong du an

| Nguyen ly / Ky thuat | The hien cu the trong ma nguon |
| :--- | :--- |
| **Truu tuong (Abstraction)** | Lop co so [`Room`](../src/Room.h) khai bao cac ham thuan ao (`getType()`, `getPricePerDay()`, `getAmenities()`); giao dien [`IChatEngine`](../src/IChatEngine.h) chi dinh nghia hop dong `reply(question)`. |
| **Ke thua (Inheritance)** | [`SingleRoom`](../src/SingleRoom.h), [`DoubleRoom`](../src/DoubleRoom.h), [`VipRoom`](../src/VipRoom.h) ke thua `public Room`; [`KeywordChatEngine`](../src/KeywordChatEngine.h) ke thua `public IChatEngine`. |
| **Da hinh (Polymorphism)** | [`RoomManager`](../src/RoomManager.h) luu `std::vector<std::unique_ptr<Room>>`. Khi goi `room->getPricePerDay()`, `room->getType()`, `room->toJson()`, chuong trinh tu dong goi dung phien ban cua lop con qua virtual table (vtable). |
| **Dong goi (Encapsulation)** | Thuoc tinh de `private`; thay doi trang thai bat buoc di qua setter/method co kiem tra dieu kien (vd: `Customer::validateCccd`, `RoomManager::markBooked`, `BookingManager::checkOut`). |
| **Nap chong toan tu (Operator Overloading)** | `operator<<` cho `Room`, `Customer`, `Booking`, `Service`, `ServiceUsage`, `Promotion`, `Invoice`; `operator==` cho `Customer`, `Booking`, `Service`, `Promotion`, `Invoice`. |
| **Factory & Smart Pointer** | `RoomManager::createRoom(...)` khoi tao dung lop con tu chuoi `"SINGLE"`/`"DOUBLE"`/`"VIP"` va tra ve `std::unique_ptr<Room>`, giup tu dong giai phong bo nho (RAII). |
| **Dependency Injection (DI)** | Cac lop Manager va `KeywordChatEngine` nhan tham chieu toi cac Manager phu thuoc qua constructor, giam rang buoc cung va giu `main.cpp` gon gang. |

# FreshMart Grocery Delivery System (Student ID: K2635831)

Java 25 OOP Console Application implementing **Builder**, **Observer**, **Strategy**, **State**, and **Decorator** design patterns.

## Project Structure
- `src/com/freshmart/model/` — Domain models & enums (`K2635831_Product`, `K2635831_Customer`, `K2635831_Order`, `K2635831_OrderItem`, `K2635831_Invoice`, etc.)
- `src/com/freshmart/pattern/builder/` — `K2635831_OrderBuilder`, `K2635831_OrderValidationException`
- `src/com/freshmart/pattern/observer/` — `K2635831_OrderObserver`, `K2635831_OrderSubject`, `K2635831_NotificationAuditObserver`
- `src/com/freshmart/pattern/strategy/` — `K2635831_CategoryPricingStrategy`, concrete category strategies, `K2635831_PricingStrategyRegistry`
- `src/com/freshmart/pattern/state/` — `K2635831_OrderState`, `Placed`, `Packed`, `OutForDelivery`, `Delivered`, `Cancelled`
- `src/com/freshmart/pattern/decorator/` — `K2635831_BillComponent`, `K2635831_BaseProductBill`, `K2635831_BillDecorator`, Discount/DeliveryFee/Tax decorators
- `src/com/freshmart/service/` — Inventory, Customer, Billing, Order services & seed data loader
- `src/com/freshmart/ui/` — `K2635831_Main`, `K2635831_FreshMartCLI`
- `test/com/freshmart/` — `K2635831_FreshMartTestSuite` (66 automated assertions)

## How to Compile and Run (PowerShell)
```powershell
mkdir out -Force
Get-ChildItem -Recurse -Filter *.java src,test | ForEach-Object { ($_.FullName -replace '\\','/') } | Out-File -Encoding ascii sources.txt
javac -d out "@sources.txt"

# Run Console Application
java -cp out com.freshmart.ui.K2635831_Main

# Run Automated Test Suite
java -cp out com.freshmart.K2635831_FreshMartTestSuite
```

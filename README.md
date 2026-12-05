# Board phát triển STM32F407VET6
[Board phát triển STM32F407VET6](TaskPCB/)

## Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [Kiến trúc phần cứng](#2-kiến-trúc-phần-cứng)
3. [Sơ đồ nguyên lý](#3-sơ-đồ-nguyên-lý)
4. [Lựa chọn linh kiện](#4-lựa-chọn-linh-kiện)
5. [Layout PCB](#5-layout-pcb)
6. [Tài liệu tham khảo](#6-tài-liệu-tham-khảo)

## 1. Tổng quan

Board phát triển dùng **STM32F407VET6**, tích hợp khối ST-Link, USB–UART, hai khối giao tiếp CAN, màn hình LCD 16×2, cảm biến nhiệt độ LM35 và khe thẻ microSD. Thiết kế dùng KiCad 10 và PCB **4 lớp**, phục vụ thực hành ngoại vi và giao tiếp trên STM32.

| Thông số | Giá trị |
|---|---|
| Vi điều khiển | STM32F407VET6, Arm Cortex-M4F, tối đa 168 MHz, Flash 512 KB |
| Nguồn vào | 5 V từ một trong hai cổng Micro USB, chọn bằng jumper `JP001` |
| Nguồn logic | 3,3 V từ AMS1117-3.3 |
| Kích thước PCB | 96,26 × 88,60 mm |
| Số lớp đồng | 4 |

| Mặt trên | Mặt dưới |
| :---: | :---: |
| ![Mô hình 3D mặt trên STM32F407](Images/3d_front.jpg) | ![Mô hình 3D mặt dưới STM32F407](Images/3d_bottom.jpg) |

## 2. Kiến trúc phần cứng

![Sơ đồ khối phần cứng STM32F407 và các ngoại vi](Images/Block_Diagram.png)

- **Nguồn và MCU.** Jumper `JP001` chọn đường 5 V từ cổng USB của khối ST-Link hoặc USB–UART. AMS1117-3.3 tạo nguồn 3,3 V cho MCU và các ngoại vi tương ứng. Trang chính cũng chứa mạch dao động, cấu hình BOOT0 và reset.
- **Nạp và giao tiếp máy tính.** Khối ST-Link onboard dùng STM32F103C8T6, có cổng Micro USB và header `J102` để nạp hoặc debug chính STM32F103. Cổng Micro USB còn lại nối với CH340C để giao tiếp UART với STM32F407.
- **Hai khối CAN.** Nhánh CAN của STM32F407 dùng SN65HVD230 để đưa `CANH` và `CANL` ra `J501`. Nhánh CAN ngoài dùng MCP2515, với các tín hiệu SPI đưa ra header `J301`, một SN65HVD230 riêng và đầu ra `J302`. Mỗi đầu ra CAN có điện trở 120 Ω mắc giữa `CANH` và `CANL`.
- **Hiển thị và đo nhiệt độ.** PCF8574AP điều khiển LCD1602 qua I²C. Hai BSS138 chuyển mức cho `SCL` và `SDA` giữa hai phía 3,3 V và 5 V. Điện áp từ LM35 được đưa đến ngõ ADC trên `PA0`.
- **Lưu trữ và điều khiển.** Khe microSD nối qua SDIO 4 bit với các đường `CLK`, `CMD`, `D0`–`D3`. Hai nút người dùng `SW801` và `SW802` nối lần lượt tới `PC3` và `PC2`.

## 3. Sơ đồ nguyên lý

[Sơ đồ nguyên lý STM32F407 (PDF, 9 trang)](Schematic/STM32F407.pdf)

Mỗi khối có một trang và một dải số riêng. Khi lắp ráp, có thể tra `U301` ở trang CAN ngoài, `U401` ở trang LCD và `J701` ở trang microSD.

| Trang | Khối chức năng | Dải số linh kiện |
| :---: |---| :---: |
| 1 | STM32F407, nguồn, dao động và reset | `001–099` |
| 2 | ST-Link onboard | `101–199` |
| 3 | USB–UART | `201–299` |
| 4 | Bộ điều khiển CAN ngoài | `301–399` |
| 5 | LCD1602 và chuyển mức I²C | `401–499` |
| 6 | Transceiver cho CAN của STM32F407 | `501–599` |
| 7 | Cảm biến nhiệt độ LM35 | `601–699` |
| 8 | Khe thẻ microSD | `701–799` |
| 9 | Nút nhấn người dùng | `801–899` |

## 4. Lựa chọn linh kiện

[BOM STM32F407 (Excel)](BOM/BOM_STM32F407_hoan_chinh.xlsx) liệt kê 99 linh kiện theo số lượng, giá trị và footprint, kèm tên hàng, giá tham khảo và liên kết mua khi có.

| Chức năng | Linh kiện chính |
|---|---|
| Xử lý chính | STM32F407VET6 (`UU001`), LQFP-100 |
| Debugger onboard | STM32F103C8T6 (`U101`), LQFP-48 |
| Ổn áp 3,3 V và USB–UART | AMS1117-3.3 (`U001`), CH340C (`U201`) |
| Điều khiển và thu phát CAN | MCP2515 (`U301`), SN65HVD230 (`U302`, `U501`) |
| Hiển thị | LCD1602 (`DS401`), PCF8574AP (`U401`), BSS138 (`Q401`, `Q402`) |
| Đo nhiệt độ và lưu trữ | LM35 (`U601`), khe microSD (`J701`) |

## 5. Layout PCB

### 5.1. Layout tổng thể PCB 4 lớp

![Layout tổng thể PCB STM32F407 với bốn lớp đồng](Images/layout4lop.jpg)

*Hình 5.1 — Layout tổng thể. Ảnh hiển thị các lớp đồng chồng lên nhau cùng với vị trí linh kiện, đường mạch và via trên board.*

[Bản vẽ layout PDF — mỗi lớp đồng trên một trang riêng](Layout/STM32F407.pdf)

### 5.2. Layout từng lớp đồng

| **Lớp 1 — F.Cu (mặt trên)** | **Lớp 2 — In1.Cu (nguồn 3,3 V)** |
| :---: | :---: |
| ![Lớp đồng 1 F.Cu](Images/layout_lop1.jpg) | ![Lớp đồng 2 In1.Cu](Images/layout_lop2.jpg) |
| *Hình 5.2 — Lớp đi dây mặt trên, bố trí phần lớn linh kiện và phủ đồng GND.* | *Hình 5.3 — Lớp trong thứ nhất, có vùng đồng phân phối nguồn +3,3 V.* |

| **Lớp 3 — In2.Cu (GND)** | **Lớp 4 — B.Cu (mặt dưới)** |
| :---: | :---: |
| ![Lớp đồng 3 In2.Cu](Images/layout_lop3.jpg) | ![Lớp đồng 4 B.Cu](Images/layout_lop4.jpg) |
| *Hình 5.4 — Lớp trong thứ hai, có vùng đồng GND làm đường hồi dòng.* | *Hình 5.5 — Lớp đi dây mặt dưới, bố trí một phần linh kiện và phủ đồng GND.* |

### 5.3. Kỹ thuật layout và luật thiết kế

**Kỹ thuật đã sử dụng**

- **Phân bổ lớp đồng.** Hai lớp ngoài dùng để đi dây và phủ GND. Hai lớp trong dành vùng đồng riêng cho +3,3 V và GND.
- **Đặt tụ decoupling gần chân nguồn MCU.** Tụ được bố trí gần các chân cấp nguồn của STM32F407 để giảm độ dài vòng dòng qua tụ.
- **Dùng via xuyên lớp.** Via đưa đường mạch giữa hai mặt PCB và nối các điểm cấp nguồn hoặc GND vào vùng đồng tương ứng.
- **Đi dây nguồn rộng hơn dây tín hiệu.** Đường cấp 5 V dùng bề rộng 0,60 mm. Các nhánh phân phối 3,3 V chủ yếu dùng 0,50 mm, với đoạn hẹp hơn ở một số vị trí nối chân.

**Thông số luật thiết kế (design rules)**

| Hạng mục | Giá trị | Phạm vi áp dụng |
|---|---:|---|
| Bề rộng dây mặc định | 0,20 mm | Net class `Default` |
| Bề rộng dây tối thiểu | 0,20 mm | Giới hạn trong Board Setup |
| Khoảng cách đồng (clearance) mặc định | 0,20 mm | Net class `Default` |
| Via xuyên lớp (đường kính pad / lỗ khoan) | 0,60 / 0,30 mm | Kích thước via dùng trên board |
| Khoảng cách đồng đến mép PCB | 0,50 mm | Từ đồng đến `Edge.Cuts` |
| Khoảng hở vùng đổ đồng | 0,50 mm | Thiết lập của các vùng đổ đồng |
| Bề rộng tối thiểu của vùng đổ đồng | 0,25 mm | Thiết lập của các vùng đổ đồng |

Bản KiCad dùng để đối chiếu có 0 kết nối thiếu trong DRC.

## 6. Tài liệu tham khảo

- [Datasheet STM32F407VE — STMicroelectronics](https://www.st.com/resource/en/datasheet/stm32f407ve.pdf)
- [RM0090 — Reference manual STM32F4 — STMicroelectronics](https://www.st.com/resource/en/reference_manual/rm0090-stm32f4xx-reference-manual-stmicroelectronics.pdf)
- [AN4488 — Hướng dẫn thiết kế phần cứng STM32F4 — STMicroelectronics](https://www.st.com/resource/en/application_note/dm00115714.pdf)
- [MCP2515 — Bộ điều khiển CAN qua SPI — Microchip](https://www.microchip.com/en-us/product/MCP2515)
- [SN65HVD230 — Bộ thu phát CAN 3,3 V — Texas Instruments](https://www.ti.com/product/SN65HVD230)

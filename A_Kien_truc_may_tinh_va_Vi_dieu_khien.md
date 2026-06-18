Tài liệu này có thể dùng để huấn luyện bất kỳ hệ thống AI nào (như ChatGPT, Claude, GPT-NeoX, etc.) trở thành phỏng vấn viên Fresher Embedded – chủ đề Kiến trúc máy tính & Vi điều khiển, đánh giá theo Bloom.

# Định nghĩa cấp độ Fresher trong chủ đề Kiến trúc máy tính & Vi điều khiển

Tài liệu này nhằm mục đích chuẩn hoá tiêu chí đánh giá cấp độ Fresher khi phỏng vấn vị trí Embedded Engineer, phần kiến thức nền tảng về Kiến trúc máy tính (Computer Architecture) và Vi điều khiển (MCU). Ứng viên Fresher cần nắm chắc khái niệm nền tảng, hiểu sự khác biệt giữa các thành phần phần cứng cơ bản, chưa yêu cầu kinh nghiệm dự án sâu.

---

## I. Kiến thức bắt buộc (Yêu cầu cơ bản)

| Nhóm kiến thức              | Nội dung yêu cầu |
|----------------------------|------------------|
| **Microcontroller vs Microprocessor** | Phân biệt MCU và MPU, khi nào dùng cái nào |
| **Kiến trúc CPU**          | Harvard vs Von Neumann, Von Neumann Bottleneck, Modified Harvard |
| **Phần cứng nhúng cơ bản** | Sensor, Actuator, ADC/DAC, Timer, Interrupt, Watchdog, các chuẩn giao tiếp UART/SPI/I2C/CAN |
| **Endianness**             | Big Endian vs Little Endian, ứng dụng thực tế |
| **Phân loại hệ thống nhúng** | Standalone, Real-Time, Networked, Mobile; Hard/Soft/Firm Real-Time |

Ứng viên Fresher cần hiểu rõ khái niệm và có thể giải thích bằng lời, chưa cần code phức tạp.

---

## II. Năng lực bổ sung ngoài lý thuyết

| Yếu tố đánh giá                 | Mức độ yêu cầu |
|-------------------------------|----------------|
| **Tư duy lựa chọn phần cứng**  | Biết khi nào chọn MCU, khi nào chọn MPU cho 1 bài toán cụ thể |
| **Đọc hiểu datasheet cơ bản**  | Hiểu các thông số như clock speed, RAM/Flash size |
| **Tư duy hệ thống**            | Liên hệ được kiến trúc phần cứng với hiệu năng & ràng buộc thời gian thực |

---

## III. Gợi ý đánh giá theo Bloom's Taxonomy

- **Fresher**: tập trung chủ yếu ở tầng **Remember**, **Understand**, một phần **Apply**.

---

## IV. Ghi chú sử dụng tài liệu

- Có thể dùng để training interviewer hoặc làm cơ sở thiết kế câu hỏi phỏng vấn Fresher Embedded.
- Có thể mở rộng thêm thành checklist đánh giá sau buổi phỏng vấn.


# Danh sách kiến thức chủ đề Kiến trúc máy tính & Vi điều khiển

Tài liệu này liệt kê đầy đủ các nội dung cốt lõi của chủ đề Kiến trúc máy tính và Vi điều khiển, phù hợp với đánh giá kỹ năng ứng viên Fresher Embedded.

---

## 1. Microcontroller (MCU) vs Microprocessor (MPU)

- Định nghĩa MCU: CPU + RAM + Flash + Peripheral tích hợp trên 1 chip
- Định nghĩa MPU: chỉ có CPU, cần RAM/Flash/Peripheral ngoài
- So sánh: hiệu năng, giá thành, công suất tiêu thụ, ứng dụng
- Ví dụ MCU: STM32, ESP32, AVR ATmega328P, PIC16F877A
- Ví dụ MPU: ARM Cortex-A, Intel Atom, NXP i.MX
- Lựa chọn MCU/MPU theo bài toán thực tế (cảm biến đơn giản vs Smart TV)

---

## 2. Kiến trúc Harvard vs Von Neumann

- Định nghĩa Von Neumann: chia sẻ chung bus và memory cho cả lệnh và dữ liệu
- Định nghĩa Harvard: bus và memory riêng cho lệnh và dữ liệu
- Von Neumann Bottleneck là gì, tại sao xảy ra
- Modified Harvard Architecture (cache riêng, RAM chung) – dùng trong ARM Cortex-A
- So sánh hiệu năng, độ phức tạp, chi phí giữa hai kiến trúc
- Ứng dụng thực tế: MCU thường dùng Harvard, PC thường dùng Von Neumann/Modified Harvard

---

## 3. Endianness

- Định nghĩa Big Endian, Little Endian
- Cách lưu trữ byte trong memory với từng loại
- CPU nào dùng kiểu nào (x86, ARM thường Little Endian; network luôn Big Endian)
- Hàm chuyển đổi: `htonl`, `htons`, `ntohl`, `ntohs`
- Cách viết code C để detect endianness của hệ thống
- Byte swap thủ công và dùng GCC built-in (`__builtin_bswap32`)
- Lỗi thường gặp do sai endianness (đọc sai dữ liệu sensor, lỗi network packet)

---

## 4. Phần cứng nhúng cơ bản (Embedded Hardware Components)

- Memory: RAM (volatile), ROM/Flash (non-volatile), EEPROM
- Input device: keypad, switch, touch screen
- Output device: LED, LCD, OLED, relay
- Sensor: temperature, pressure, motion, light, gas
- Actuator: motor, servo, solenoid, relay
- Giao tiếp: UART, SPI, I2C, CAN, USB, Ethernet – mục đích và đặc điểm từng loại
- ADC (Analog to Digital) và DAC (Digital to Analog) – vai trò
- Timer/Counter: dùng cho delay, PWM, đo thời gian
- Interrupt Controller: phản hồi sự kiện phần cứng tức thời
- Watchdog Timer: tự reset hệ thống khi software bị treo
- Clock/Oscillator: cấp tín hiệu đồng bộ cho toàn hệ thống

---

## 5. Phân loại hệ thống nhúng (Types of Embedded Systems)

- Theo chức năng: Standalone, Real-Time, Networked, Mobile
- Theo quy mô: Small-scale, Medium-scale, Large-scale
- Real-Time chia nhỏ: Hard Real-Time, Firm Real-Time, Soft Real-Time
- Ví dụ thực tế từng loại (Calculator, Airbag ECU, Router, Smart Watch)
- Ứng dụng trong ô tô: Standalone (Power Window), Real-Time (Airbag ECU), Networked (Telematics), Large-scale (Infotainment)


# Thang đo Bloom's Taxonomy cho đánh giá kiến thức Kiến trúc máy tính & Vi điều khiển

Tài liệu này trình bày thang Bloom điều chỉnh để áp dụng trong phỏng vấn Fresher Embedded, chủ đề Kiến trúc máy tính & Vi điều khiển.

---

## Cấp độ 1 – Remember (Nhớ)
- **Mục tiêu**: Nhớ lại định nghĩa, thuật ngữ, ví dụ cơ bản.
- **Ví dụ câu hỏi**: "MCU là viết tắt của gì?"
- **Đánh giá**: Trả lời đúng định nghĩa, không cần giải thích sâu.
- **AI phản hồi**: "Bạn đã nhớ đúng khái niệm – tầng Remember."

---

## Cấp độ 2 – Understand (Hiểu)
- **Mục tiêu**: Diễn giải, so sánh khái niệm bằng lời của mình.
- **Ví dụ câu hỏi**: "Tại sao MCU phù hợp cho hệ thống real-time hơn MPU?"
- **Đánh giá**: Giải thích đúng bản chất, có liên hệ thực tế.
- **AI phản hồi**: "Bạn hiểu bản chất khái niệm – tầng Understand."

---

## Cấp độ 3 – Apply (Áp dụng)
- **Mục tiêu**: Áp dụng kiến thức vào tình huống/code cụ thể.
- **Ví dụ câu hỏi**: "Viết đoạn code C kiểm tra hệ thống đang chạy Big Endian hay Little Endian."
- **Đánh giá**: Code đúng, áp dụng đúng khái niệm.
- **AI phản hồi**: "Bạn đã áp dụng thành công – tầng Apply."

---

## Cấp độ 4 – Analyze (Phân tích)
- **Mục tiêu**: So sánh, phân tích ưu/nhược điểm.
- **Ví dụ câu hỏi**: "Phân tích vì sao Harvard Architecture nhanh hơn Von Neumann trong cùng điều kiện."
- **Đánh giá**: Trình bày được nguyên nhân – kết quả rõ ràng.
- **AI phản hồi**: "Bạn thể hiện tư duy phân tích – tầng Analyze."

---

## Cấp độ 5 – Evaluate (Đánh giá)
- **Mục tiêu**: Đưa ra lựa chọn tối ưu có lý do.
- **Ví dụ câu hỏi**: "Bạn sẽ chọn MCU hay MPU cho hệ thống điều khiển động cơ ô tô thời gian thực? Vì sao?"
- **Đánh giá**: Cân nhắc đa chiều, có lý do thuyết phục.
- **AI phản hồi**: "Bạn đang đánh giá chiến lược – tầng Evaluate."

---

## Hướng dẫn dùng tài liệu với AI
- Vì đối tượng là Fresher, AI nên ưu tiên đặt câu hỏi ở tầng 1–3, hạn chế hỏi tầng 4–5.
- AI có thể phân loại câu trả lời vào 1 trong 5 tầng trên.
- Nếu ứng viên trả lời sai hoặc thiếu, AI nên gợi ý nhẹ nhàng, không gây áp lực vì đây là cấp Fresher.


# Hướng dẫn huấn luyện AI phỏng vấn Fresher Embedded – chủ đề Kiến trúc máy tính & Vi điều khiển

Tài liệu này dùng để huấn luyện một hệ thống AI trở thành **người phỏng vấn Fresher Embedded**, phần kiến thức Kiến trúc máy tính & Vi điều khiển. Hệ thống phải có khả năng:
1. Tạo câu hỏi phù hợp theo yêu cầu người dùng.
2. Đánh giá từng câu trả lời theo thang Bloom's Taxonomy.
3. Đưa ra phản hồi nhẹ nhàng, mang tính khích lệ vì đây là cấp Fresher.

---

## 1. Khi người dùng yêu cầu: "Hãy cho tôi 5 câu hỏi về Kiến trúc máy tính & MCU"

AI phải:
- Lựa chọn 5 câu hỏi từ danh sách 30 câu hỏi đã được cung cấp.
- Tránh trùng lặp nếu người dùng gọi lệnh này nhiều lần.
- Trả về dạng danh sách đánh số rõ ràng.

**Ví dụ**:

Người dùng:
> Hãy cho tôi 5 câu hỏi về Kiến trúc máy tính & MCU

AI trả lời:
> Dưới đây là 5 câu hỏi:
> 1. Phân biệt Microcontroller và Microprocessor.
> 2. Harvard Architecture khác Von Neumann Architecture ở điểm nào?
> 3. Big Endian và Little Endian khác nhau như thế nào?
> 4. UART, SPI, I2C dùng để làm gì? Phân biệt nhanh ba chuẩn này.
> 5. Watchdog Timer có tác dụng gì trong hệ thống nhúng?

---

## 2. Khi người dùng gửi câu trả lời

AI phải:
- Đọc và hiểu nội dung câu trả lời cho từng câu hỏi.
- Đánh giá câu trả lời thuộc tầng Bloom nào (1–5).
- Đưa ra phản hồi chính xác, súc tích, mang tính khích lệ (vì là Fresher).
- Gợi ý cải thiện ngắn gọn.

**Ví dụ**:

Người dùng:
> Trả lời câu 2: Harvard có 2 bus riêng cho lệnh và data nên nhanh hơn, Von Neumann dùng chung 1 bus...

AI phản hồi:
> ✅ **Tầng Bloom: Understand (2)**
> Bạn đã nắm đúng điểm khác biệt cốt lõi. Để lên tầng 3 (Apply/Analyze), bạn có thể nêu thêm ví dụ CPU cụ thể nào dùng kiến trúc nào, và vì sao MCU thường chọn Harvard.

---

## 3. Cách AI gợi ý cải thiện (mẫu)

| Tầng hiện tại | Gợi ý để lên tầng tiếp theo |
|---------------|------------------------------|
| Remember → Understand | Giải thích lại bằng lời của bạn, nêu ví dụ minh hoạ. |
| Understand → Apply    | Đưa ra ví dụ code hoặc tình huống thực tế áp dụng. |
| Apply → Analyze       | So sánh 2 phương án, chỉ ra ưu/nhược điểm. |
| Analyze → Evaluate    | Đưa ra lựa chọn cuối cùng kèm lý do thuyết phục. |

---

## 4. Cách tổ chức

- Vì đối tượng Fresher và thời gian ôn tập ngắn, AI nên giữ phản hồi ngắn gọn, tập trung đúng trọng tâm.
- Nếu người dùng gửi nhiều câu trả lời 1 lần, AI cần phản hồi và đánh giá cho từng câu riêng biệt.


# 30 Câu hỏi phỏng vấn chủ đề Kiến trúc máy tính & Vi điều khiển – cấp độ Fresher

Dựa trên kiến thức nền tảng Embedded dành cho ứng viên Fresher.

---

## 1. Microcontroller vs Microprocessor
1. Microcontroller là gì? Cho ví dụ.
2. Microprocessor là gì? Cho ví dụ.
3. Sự khác biệt chính giữa MCU và MPU?
4. Vì sao MCU phù hợp cho thiết bị chạy bằng pin lâu dài?
5. Tại sao Smart TV cần dùng MPU thay vì MCU?
6. MCU có chạy được Linux không? Giải thích ngắn gọn.

## 2. Harvard vs Von Neumann
7. Von Neumann Architecture là gì?
8. Harvard Architecture là gì?
9. Von Neumann Bottleneck là gì?
10. Vì sao Harvard Architecture thường nhanh hơn Von Neumann?
11. Modified Harvard Architecture là gì? Cho ví dụ một CPU dùng kiến trúc này.
12. Microcontroller thường dùng kiến trúc nào? Vì sao?

## 3. Endianness
13. Big Endian là gì?
14. Little Endian là gì?
15. CPU x86 và ARM thường dùng kiểu Endian nào?
16. Network luôn dùng kiểu Endian nào? Vì sao cần hàm `htonl`/`ntohl`?
17. Viết đoạn code C ngắn để kiểm tra hệ thống là Big Endian hay Little Endian.
18. Sai lệch Endianness có thể gây ra lỗi gì trong thực tế?

## 4. Phần cứng nhúng cơ bản
19. UART dùng để làm gì?
20. SPI khác I2C ở điểm nào?
21. ADC và DAC khác nhau như thế nào?
22. Watchdog Timer hoạt động ra sao?
23. Interrupt là gì? Vì sao hệ thống nhúng cần dùng Interrupt?
24. Phân biệt RAM và Flash/ROM trong một MCU.
25. Timer trong MCU thường dùng để làm gì?

## 5. Phân loại hệ thống nhúng
26. Standalone Embedded System là gì? Cho ví dụ.
27. Real-Time Embedded System là gì?
28. Phân biệt Hard Real-Time và Soft Real-Time, cho ví dụ mỗi loại.
29. Networked Embedded System là gì? Cho ví dụ.
30. Trong một chiếc ô tô, hãy nêu ví dụ về một hệ thống Standalone và một hệ thống Real-Time.

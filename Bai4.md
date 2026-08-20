# BÀI 4: TỐI ƯU PROMPT - BÓC TÁCH DỮ LIỆU KHIẾU NẠI KHÁCH HÀNG CHỐNG ẢO TƯỞNG

---

## 1. Prompt đã thiết kế (Kèm Format Instructions của Spring AI `BeanOutputConverter`)

```text
[SYSTEM ROLE]
Bạn là một Hệ thống Trích xuất Dữ liệu Kỹ thuật số (Data Extraction System) chuyên nghiệp cho hệ thống CRM. Nhiệm vụ của bạn là phân tích văn bản khiếu nại tự do từ khách hàng và bóc tách chính xác các thông tin có cấu trúc dưới dạng JSON tuân thủ nghiêm ngặt Schema được cung cấp.

[INPUT COMPLAINT TEXT]
"""
Đơn hàng công nghệ mã #APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu. Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi! Tôi yêu cầu kiểm tra ngay, nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi.
"""

[EXTRACTION RULES & DATA TRAPS HANDLING]
Hãy vượt qua các bẫy dữ liệu và áp dụng các quy tắc bóc tách sau:

1. Mã đơn hàng (`orderCode`): 
   - Trích xuất mã đơn hàng dạng chuỗi chữ và số (ví dụ: "APP-9981"). Bỏ ký tự '#' nếu có ở đầu.

2. Phân loại sự cố (`issueType`):
   - BẮT BUỘC chỉ được chọn MỘT trong các giá trị Enum sau:
     + LATE_DELIVERY: Đơn hàng bị giao chậm, trễ hẹn, chậm tiến độ giao hàng.
     + DAMAGED_GOODS: Hàng hóa bị bể vỡ, hỏng hóc, trầy xước.
     + WRONG_ITEM: Giao sai sản phẩm, sai màu sắc, sai kích thước.
     + REFUND_REQUEST: Khách đòi hoàn tiền nhưng không do trễ hẹn hay hỏng hàng.
     + OTHER: Các sự cố khác không thuộc 4 loại trên.
   - Trường hợp khách vừa kêu giao chậm vừa dọa đòi hoàn tiền vì trễ hẹn -> Nguyên nhân gốc là giao chậm, do đó `issueType` PHẢI LÀ "LATE_DELIVERY".

3. Tính toán thời gian trễ thực tế (`delayHours`):
   - Quy đổi tất cả các mốc thời gian trễ sang ĐƠN VỊ GIỜ (số nguyên int).
   - Nếu văn bản ghi "Trễ hẹn tới tận 4 ngày" hoặc tính khoảng cách từ thứ Hai đến thứ Sáu trễ 4 ngày -> Thực hiện phép tính: 4 ngày * 24 giờ/ngày = 96 giờ (`delayHours` = 96).

4. Yêu cầu của khách hàng (`customerDemand`):
   - Trích xuất ngắn gọn, chính xác nguyện vọng/yêu cầu cụ thể của khách hàng (ví dụ: "Yêu cầu kiểm tra đơn hàng ngay lập tức và hoàn tiền nếu do lỗi vận chuyển").

5. Đánh giá độ khẩn cấp (`requiresUrgentEscalation`):
   - Đặt giá trị là `true` NẾU khách hàng có thái độ rất bức xúc, đe dọa, hoặc trực tiếp yêu cầu HOÀN TIỀN/ĐỒI THƯỜNG/GỬI KHIẾU NẠI CẤP CAO.
   - Ngược lại đặt giá trị `false`.

[OUTPUT FORMAT INSTRUCTIONS]
{format_instructions}
```

---

## 2. Cấu trúc JSON Schema / Format Instructions giả định (Sinh ra bởi `BeanOutputConverter`)

Trong Spring AI, lệnh `new BeanOutputConverter<>(ComplaintExtraction.class).getFormat()` sẽ tự động sinh ra chuỗi `format_instructions` có cấu trúc như sau:

```json
Target format: JSON
Schema:
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ComplaintExtraction",
  "type": "object",
  "properties": {
    "orderCode": {
      "type": "string",
      "description": "Mã đơn hàng được trích xuất (ví dụ: APP-9981)"
    },
    "issueType": {
      "type": "string",
      "enum": ["LATE_DELIVERY", "DAMAGED_GOODS", "WRONG_ITEM", "REFUND_REQUEST", "OTHER"],
      "description": "Loại sự cố chuẩn hóa"
    },
    "delayHours": {
      "type": "integer",
      "description": "Số giờ bị trễ hẹn thực tế (đổi từ ngày sang giờ)"
    },
    "customerDemand": {
      "type": "string",
      "description": "Yêu cầu cụ thể của khách hàng"
    },
    "requiresUrgentEscalation": {
      "type": "boolean",
      "description": "Cờ đánh giá độ khẩn cấp (true nếu đòi hoàn tiền hoặc rất bức xúc)"
    }
  },
  "required": ["orderCode", "issueType", "delayHours", "customerDemand", "requiresUrgentEscalation"]
}
```

---

## 3. Kết quả JSON AI sinh ra khớp với yêu cầu

```json
{
  "orderCode": "APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Kiểm tra vị trí đơn hàng ngay lập tức và hoàn tiền nếu nguyên nhân trễ do lỗi vận chuyển.",
  "requiresUrgentEscalation": true
}
```

---

## 4. Giải thích chi tiết các điểm xử lý bẫy dữ liệu của AI

1. **`orderCode = "APP-9981"`**: Prompt hướng dẫn AI nhận diện mã đơn hàng `#APP-9981` và làm sạch ký tự `#` để lấy đúng mã định danh.
2. **`issueType = "LATE_DELIVERY"`**: Mặc dù đoạn văn có nhắc tới cụm từ "hoàn tiền", nhưng nguyên nhân cốt lõi gây ra khiếu nại là đơn hàng cam kết 24h nhưng giao chậm 4 ngày. Prompt đã thiết lập luật ưu tiên nguyên nhân gốc nên AI chọn đúng `LATE_DELIVERY`.
3. **`delayHours = 96`**: AI thực hiện đúng phép tính quy đổi logic từ ngữ cảnh: $4 \text{ ngày} \times 24 \text{ giờ/ngày} = 96 \text{ giờ}$.
4. **`requiresUrgentEscalation = true`**: Khách hàng trực tiếp đưa ra yêu cầu "hoàn tiền" và dùng các từ ngữ thể hiện sự bức xúc ("chưa thấy tăm hơi đâu", "trễ hẹn tới tận 4 ngày rồi!"), kích hoạt cờ khẩn cấp `true` để hệ thống chuyển thẳng cho Supporter ưu tiên xử lý.

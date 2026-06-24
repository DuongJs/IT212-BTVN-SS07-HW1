# BÀI 1: Phân tích & Lựa chọn Prompt — Viết hàm Parse XML giao dịch

**Họ và tên:** Nguyễn Đăng Dương  
**Mã sinh viên:** PTIT-HN-092  
**Lớp:** SS07

---

## ✅ Đáp án lựa chọn: **Phương án B**

---

## Phân tích chi tiết tại sao Phương án B tối ưu nhất

### 1. Cấu trúc 4 cấu phần kỹ thuật

| Cấu phần | Phương án B | Phân tích |
|---|---|---|
| **Input** | Định nghĩa rõ ràng: chuỗi XML với các nút `<id>`, `<amount>`, `<status>`. Liệt kê chi tiết cấu trúc đầu vào. | AI biết chính xác định dạng dữ liệu cần xử lý, không phải suy đoán. |
| **Processing** | Yêu cầu cụ thể: dùng DOM/SAX Parser tích hợp sẵn của Java, kiểm duyệt biên (amount > 0, id không null/rỗng), xử lý ngoại lệ XML cụ thể (XMLStreamException, ParserConfigurationException). | Phạm vi xử lý được giới hạn chặt chẽ, tránh AI làm quá (over-engineering) hoặc thiếu sót. |
| **Output** | Trả về `List<TransactionDTO>` với định nghĩa `TransactionDTO` là Java record gồm `String id, double amount, String status`. | Output chuẩn xác, kiểu dữ liệu rõ ràng. |
| **Language** | Yêu cầu Java 17, dùng thư viện XML tích hợp sẵn. Không thêm công nghệ ngoài luồng. | Giữ đúng ngữ cảnh kỹ thuật, không lạm dụng thư viện bên thứ ba. |

### 2. Kỹ thuật Dry-run CoT (Chain-of-Thought)

Phương án B là phương án **duy nhất** áp dụng kỹ thuật Dry-run CoT với 3 bước:
1. **Phác thảo thuật toán bằng mã giả (Pseudocode):** Buộc AI phải tư duy cấu trúc giải thuật trước khi viết code thật.
2. **Dry-run với dữ liệu lỗi:** Yêu cầu chạy thử tay với XML thiếu thẻ đóng `</id>`, buộc AI giải thích cách bắt lỗi — đảm bảo AI thực sự hiểu luồng xử lý ngoại lệ.
3. **Sinh mã nguồn:** Chỉ viết code sau khi đã kiểm chứng logic qua 2 bước trên.

Cơ chế này **buộc AI "nghĩ trước, viết sau"**, giảm thiểu tối đa nguy cơ AI sinh code sai hoặc thiếu xử lý biên.

---

## Phân tích lý do loại trừ các phương án còn lại

### Phương án A — "Viết hộ tôi một hàm Java..."

**Nhược điểm:**
- **Input mơ hồ:** Không mô tả cấu trúc XML đầu vào, AI phải tự suy đoán định dạng tag → dễ sai lệch.
- **Processing thiếu chi tiết:** "Hãy bắt các lỗi dữ liệu" là mệnh lệnh quá chung chung. Không chỉ rõ cần bắt ngoại lệ nào (XML parse exception, validation exception, IO exception…).
- **Không ràng buộc ngôn ngữ/thư viện:** AI có thể chọn thư viện XML parser bất kỳ (JAXB, DOM4J, XStream…) không đúng yêu cầu Java thuần.
- **Không có CoT/Dry-run:** AI sẽ sinh code ngay lập tức mà không kiểm chứng logic xử lý lỗi, dễ dẫn đến code thiếu sót các trường hợp biên.
- **Output không định nghĩa:** TransactionDTO không được định nghĩa cấu trúc → AI tự đặt tên field, kiểu dữ liệu có thể sai lệch.

**Nguy cơ khi AI thực thi:** Sinh ra code thiếu kiểm tra biên, thiếu xử lý ngoại lệ XML, hoặc dùng sai thư viện.

---

### Phương án C — "Hãy viết một class Java sử dụng Java Stream API song song và Spring XML Reader..."

**Nhược điểm:**
- **Vi phạm yêu cầu đề bài:** Yêu cầu dùng **Spring XML Reader** và **Stream API song song** — không phải thư viện XML tích hợp sẵn của Java như đề bài yêu cầu.
- **"Bỏ qua các dòng lỗi" — sai logic nghiệp vụ:** Đề bài yêu cầu ném ra `InvalidTransactionException` nếu giao dịch không hợp lệ, nhưng prompt lại yêu cầu bỏ qua → vi phạm trực tiếp đặc tả.
- **"Lưu thẳng vào database":** Đề bài KHÔNG yêu cầu lưu database. Đây là hành vi vượt quá phạm vi (scope creep), khiến code phức tạp hơn cần thiết.
- **Parallel Stream không phù hợp:** Parse XML không phải tác vụ CPU-bound thuần túy để hưởng lợi từ song song hóa, thậm chí còn gây lãng phí tài nguyên và khó debug.
- **Không có Dry-run CoT:** Không kiểm chứng logic, không xử lý biên.

**Nguy cơ khi AI thực thi:** AI sinh ra code phụ thuộc Spring (tăng coupling), bỏ qua giao dịch lỗi thay vì ném ngoại lệ, có side-effect ghi database không mong muốn.

---

## Mã nguồn Java hoàn chỉnh do AI sinh ra dựa trên Prompt B

```java
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

/**
 * DTO biểu diễn một giao dịch.
 *
 * @param id     Mã giao dịch, không được null hoặc rỗng.
 * @param amount Số tiền giao dịch, phải lớn hơn 0.
 * @param status Trạng thái giao dịch.
 */
record TransactionDTO(String id, double amount, String status) {}

/**
 * Ngoại lệ tùy chỉnh cho giao dịch không hợp lệ.
 */
class InvalidTransactionException extends Exception {
    public InvalidTransactionException(String message) {
        super(message);
    }

    public InvalidTransactionException(String message, Throwable cause) {
        super(message, cause);
    }
}

/**
 * Lớp tiện ích đồng bộ giao dịch từ chuỗi XML.
 */
public class TransactionSyncParser {

    /**
     * Đọc chuỗi XML và chuyển đổi thành danh sách TransactionDTO.
     *
     * @param xmlString Chuỗi XML đầu vào chứa danh sách giao dịch.
     * @return Danh sách TransactionDTO hợp lệ.
     * @throws InvalidTransactionException Nếu dữ liệu giao dịch không hợp lệ.
     * @throws XMLParseException           Nếu XML bị lỗi định dạng.
     */
    public List<TransactionDTO> parseTransactions(String xmlString)
            throws InvalidTransactionException, XMLParseException {

        List<TransactionDTO> transactions = new ArrayList<>();

        if (xmlString == null || xmlString.isBlank()) {
            throw new XMLParseException("Chuỗi XML đầu vào bị null hoặc rỗng.");
        }

        try {
            // Bước 1: Khởi tạo DocumentBuilder
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            DocumentBuilder builder = factory.newDocumentBuilder();

            // Bước 2: Parse chuỗi XML thành Document
            InputSource inputSource = new InputSource(new StringReader(xmlString));
            Document document = builder.parse(inputSource);

            // Bước 3: Lấy danh sách các thẻ <transaction>
            NodeList transactionNodes = document.getElementsByTagName("transaction");

            // Bước 4: Duyệt từng thẻ <transaction>
            for (int i = 0; i < transactionNodes.getLength(); i++) {
                Element transactionElement = (Element) transactionNodes.item(i);

                // Đọc các trường con
                String id = getElementTextContent(transactionElement, "id");
                String amountStr = getElementTextContent(transactionElement, "amount");
                String status = getElementTextContent(transactionElement, "status");

                // Kiểm duyệt dữ liệu biên
                validateTransaction(id, amountStr, i);

                // Chuyển đổi kiểu dữ liệu
                double amount = Double.parseDouble(amountStr);

                // Tạo đối tượng DTO
                TransactionDTO dto = new TransactionDTO(id, amount, status);
                transactions.add(dto);
            }

        } catch (ParserConfigurationException | SAXException | IOException e) {
            throw new XMLParseException("Lỗi phân tích cú pháp XML: " + e.getMessage(), e);
        }

        return transactions;
    }

    /**
     * Lấy nội dung text của một thẻ con từ thẻ cha.
     */
    private String getElementTextContent(Element parent, String tagName) {
        NodeList nodeList = parent.getElementsByTagName(tagName);
        if (nodeList.getLength() > 0) {
            return nodeList.item(0).getTextContent();
        }
        return null;
    }

    /**
     * Kiểm duyệt điều kiện biên của giao dịch.
     */
    private void validateTransaction(String id, String amountStr, int index)
            throws InvalidTransactionException {

        // id không được null hoặc rỗng
        if (id == null || id.trim().isEmpty()) {
            throw new InvalidTransactionException(
                    "Giao dịch thứ " + (index + 1) + " có mã giao dịch (id) bị null hoặc rỗng."
            );
        }

        // amount phải lớn hơn 0
        if (amountStr == null || amountStr.trim().isEmpty()) {
            throw new InvalidTransactionException(
                    "Giao dịch thứ " + (index + 1) + " có số tiền (amount) bị null hoặc rỗng."
            );
        }

        try {
            double amount = Double.parseDouble(amountStr);
            if (amount <= 0) {
                throw new InvalidTransactionException(
                        "Giao dịch thứ " + (index + 1) + " có số tiền (amount) phải lớn hơn 0, nhưng nhận được: " + amount
                );
            }
        } catch (NumberFormatException e) {
            throw new InvalidTransactionException(
                    "Giao dịch thứ " + (index + 1) + " có số tiền (amount) không phải số hợp lệ: " + amountStr
            );
        }
    }
}

/**
 * Ngoại lệ cho lỗi phân tích cú pháp XML.
 */
class XMLParseException extends Exception {
    public XMLParseException(String message) {
        super(message);
    }

    public XMLParseException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### Ví dụ XML đầu vào hợp lệ

```xml
<?xml version="1.0" encoding="UTF-8"?>
<transactions>
    <transaction>
        <id>TXN001</id>
        <amount>250.00</amount>
        <status>COMPLETED</status>
    </transaction>
    <transaction>
        <id>TXN002</id>
        <amount>150.00</amount>
        <status>PENDING</status>
    </transaction>
</transactions>
```

### Giải thích Dry-run với XML lỗi (thiếu thẻ `</id>`)

**XML lỗi:**
```xml
<transaction>
    <id>TXN001
    <amount>250.00</amount>
    <status>COMPLETED</status>
</transaction>
```

**Cơ chế bắt lỗi:**
1. `DocumentBuilder.parse()` gặp thẻ `<id>` không có thẻ đóng `</id>`.
2. SAX parser (nền tảng của DOM parser) phát hiện cấu trúc XML không well-formed.
3. Ném ra `SAXException` với thông báo dạng: `"XML document structures must start and end within the same entity."`
4. `SAXException` được catch tại khối `catch (ParserConfigurationException | SAXException | IOException e)`.
5. Hàm ném ra `XMLParseException` bao bọc thông báo lỗi gốc.
6. Luồng xử lý dừng lại an toàn, không crash ứng dụng.

---

## BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

### 1. Đáp án lựa chọn:

**Phương án B**

### 2. Phân tích chi tiết tại sao Phương án B là tối ưu nhất:

Phương án B tuân thủ hoàn hảo **Khung cấu trúc Prompt sinh mã nguồn tiêu chuẩn** và áp dụng xuất sắc kỹ thuật **Dry-run
CoT** nâng cao để định hướng AI sinh code an toàn 100%:

* **Bao phủ trọn vẹn 4 cấu phần kỹ thuật cốt lõi:**
    * **Input (Đầu vào):** Khai báo rõ ràng kiểu dữ liệu là một chuỗi XML multi-line, mô tả chi tiết cấu trúc các nút
      con bên trong cấu thành thực thể (`<id>`, `<amount>`, `<status>`).
    * **Output (Đầu ra):** Khóa chặt kiểu dữ liệu trả về là `List<TransactionDTO>`, đồng thời định nghĩa cấu trúc lưu
      trữ hiện đại thông qua tính năng **Java Record** (`id`, `amount`, `status`).
    * **Processing Logic (Logic xử lý & Ràng buộc):** Đặt ra các ranh giới tự vệ nghiêm ngặt cho code: Ép kiểm tra giá
      trị biên nghiệp vụ (`amount > 0`, `id` khác null/rỗng), quy định rõ các lớp Exception cần ném ra (
      `InvalidTransactionException`) và bắt các ngoại lệ cú pháp hệ thống (`XMLStreamException`).
    * **Language/Technology (Chỉ định công nghệ):** Chỉ định đích danh phiên bản **Java 17** và giới hạn thư viện lõi
      của Java (`DOM` hoặc `SAX/StAX`), ngăn AI lạm dụng các thư viện bên ngoài không cần thiết.
* **Quyền năng của Quy trình Dry-run CoT:** Lệnh thắt chặt *"Đừng viết code ngay lập tức. Hãy thực hiện theo các
  bước..."* buộc AI phải tư duy chậm lại. Việc ép mô phỏng chạy bằng tay với một ca dữ liệu lỗi biên (thiếu thẻ đóng
  `</id>`) giúp AI tự "nhận thức" được vị trí dễ sập luồng, từ đó bao bọc khối lệnh `try-catch` chuẩn xác và triệt tiêu
  hoàn toàn lỗi ảo giác cú pháp.

---

### 3. Phân tích lý do loại trừ các phương án còn lại:

* **Tại sao Phương án A bị loại:**
    * **Nhược điểm lớn:** Thuộc dạng Prompt thô (Zero-shot) mang tính chất "ăn liền", cực kỳ hời hợt. Nó thiếu hoàn toàn
      cấu trúc dữ liệu đầu vào, không định nghĩa `TransactionDTO` gồm những trường gì, không chỉ định công nghệ áp dụng
      và không có quy trình bẻ gãy tư duy.
    * **Nguy cơ thực tế:** AI sẽ đoán mò và sinh ra một đoạn mã chắp vá sử dụng kiểu dữ liệu `double` thô sơ, bỏ qua
      việc kiểm tra chuỗi rỗng hay số tiền âm. Khi gặp XML lỗi định dạng, chương trình sẽ lập tức bị sập (`Crash`) vì AI
      không được định hướng bẫy các lớp `Parser Exception` cụ thể.

* **Tại sao Phương án C bị loại:**
    * **Nhược điểm lớn:** Lạm dụng công nghệ (*Over-engineering*), định hướng sai lệch kiến trúc và vi phạm nguyên lý
      đơn nhiệm (SRP).
    * **Nguy cơ thực tế:** Dữ liệu chuỗi XML truyền vào là một chuỗi văn bản tuần tự đơn luồng. Việc ép sử dụng *Java
      Stream API song song (Parallel Stream)* để phân tích cú pháp một chuỗi XML không những không làm tăng hiệu năng mà
      còn gây xung đột luồng và Overhead tài nguyên hệ thống rất nặng. Hơn nữa, việc bắt AI vừa parse XML, vừa lọc lỗi,
      vừa gánh thêm logic "lưu thẳng vào database" khiến hàm phình to, vi phạm nghiêm trọng tính đơn nhiệm và không thể
      viết Unit Test độc lập.

---

### 4. Minh chứng lịch sử trò chuyện (Text Block) & Mã nguồn Java hoàn chỉnh do AI kết xuất:

```text
[BẠN]:
(Đã gửi toàn bộ nội dung câu Prompt tối ưu ở Phương án B)

[AI]:
Chào bạn, tôi là Java Tech Lead. Tôi đã thực hiện phân tích tài liệu nghiệp vụ, phác thảo mã giả và thực hiện Dry-run ca lỗi biên trước khi sinh mã nguồn Java 17 hoàn chỉnh cho bạn dưới đây:

PHẦN 1: QUY TRÌNH PHÂN TÍCH SUY LUẬN (DRY-RUN COT)

Bước 1: Phác thảo thuật toán bằng mã giả (Pseudocode)
Hàm parseTransactions(String xmlData):
    Khởi tạo List<TransactionDTO> result
    Nếu xmlData null hoặc rỗng -> Trả về result rỗng
    Thử (Try):
        Khởi tạo XMLInputFactory và XMLStreamReader để đọc xmlData theo cơ chế StAX (Streaming) nhằm tối ưu RAM
        Vòng lặp (Khi reader còn phần tử tiếp theo):
            Đọc sự kiện hiện tại
            Nếu sự kiện là START_ELEMENT và tên là "transaction":
                Khởi tạo các biến tạm: id = null, amountStr = null, status = null
            Nếu nằm trong các thẻ con: Đọc Text nội dung gán vào biến tương ứng
            Nếu sự kiện là END_ELEMENT và tên là "transaction":
                Kiểm tra biên: 
                    Nếu id null/rỗng HOẶC amountStr null -> Ném InvalidTransactionException
                    Thử parse amountStr sang kiểu double
                    Nếu amount <= 0 -> Ném InvalidTransactionException
                Nạp đối tượng new TransactionDTO(id, amount, status) vào result
    Bắt lỗi (Catch XMLStreamException hoặc NumberFormatException):
        In ra System.err.println("Lỗi cú pháp XML hoặc định dạng số")
        Ném ra hoặc xử lý ngoại lệ an toàn tùy cấu hình hệ thống
    Trả về result

Bước 2: Dry-run mô phỏng với ca dữ liệu lỗi (Thiếu thẻ đóng </id>)
- Dữ liệu mẫu lỗi: <transaction><id>TXN001<amount>150000</amount><status>SUCCESS</status></transaction>
- Quá trình tra vết (Tracing):
  + Khi `XMLStreamReader` duyệt qua thẻ mở `<id>`, nó chuyển sang trạng thái đọc text là "TXN001".
  + Tiếp theo, thay vì gặp sự kiện `END_ELEMENT (</id>)`, con trỏ StAX lập tức va phải sự kiện `START_ELEMENT (<amount>)`.
  + Theo đặc tả cấu trúc XML chuẩn, đây là hành vi vi phạm nghiêm trọng tính hợp lệ của tài liệu cấu trúc. Trình đọc lõi của Java (`Woodstox` hoặc `Sun StAX`) sẽ lập tức kích hoạt và ném ra một ngoại lệ `javax.xml.stream.XMLStreamException: Message: Unexpected element...`.
  + Khối lệnh `try-catch` bao bọc bên ngoài sẽ đánh chặn ngoại lệ này tại tầng biên tập, ghi vết log ra màn hình hệ thống thông qua `System.err.println`, giúp ứng dụng QuickPay không bị sập (Crash) bộ nhớ chạy ngầm.

---

PHẦN 2: MÃ NGUỒN JAVA 17 HOÀN CHỈNH TIÊU CHUẨN

import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;
import javax.xml.stream.XMLInputFactory;
import javax.xml.stream.XMLStreamConstants;
import javax.xml.stream.XMLStreamException;
import javax.xml.stream.XMLStreamReader;

public class TransactionParser {

    // Định nghĩa cấu trúc TransactionDTO theo chuẩn Java Record (Java 17)
    public record TransactionDTO(String id, double amount, String status) {}

    // Định nghĩa Custom Runtime Exception để phục vụ bẫy lỗi biên nghiệp vụ QuickPay
    public static class InvalidTransactionException extends RuntimeException {
        public InvalidTransactionException(String message) {
            super(message);
        }
    }

    /**
     * Chuyển đổi chuỗi XML giao dịch thành danh sách đối tượng TransactionDTO
     * SỬ DỤNG: StAX Parser (XMLStreamReader) để đạt hiệu năng O(N) và tối ưu hóa bộ nhớ
     */
    public static List<TransactionDTO> parseTransactions(String xmlData) {
        List<TransactionDTO> transactionList = new ArrayList<>();

        // Chặn điều kiện biên chuỗi đầu vào null hoặc rỗng hoàn toàn
        if (xmlData == null || xmlData.trim().isEmpty()) {
            return transactionList;
        }

        XMLInputFactory factory = XMLInputFactory.newInstance();
        
        // Cấu hình an toàn: Chặn các lỗ hổng bảo mật liên quan đến thực thể bên ngoài (XXE Injection)
        factory.setProperty(XMLInputFactory.IS_SUPPORTING_EXTERNAL_ENTITIES, Boolean.FALSE);
        factory.setProperty(XMLInputFactory.SUPPORT_DTD, Boolean.FALSE);

        try (StringReader stringReader = new StringReader(xmlData)) {
            XMLStreamReader reader = factory.createXMLStreamReader(stringReader);
            
            String currentId = null;
            String currentAmountStr = null;
            String currentStatus = null;
            String currentElementName = "";

            while (reader.hasNext()) {
                int event = reader.next();

                switch (event) {
                    case XMLStreamConstants.START_ELEMENT:
                        currentElementName = reader.getLocalName();
                        break;

                    case XMLStreamConstants.CHARACTERS:
                        String text = reader.getText().trim();
                        if (!text.isEmpty()) {
                            if ("id".equals(currentElementName)) {
                                currentId = text;
                            } else if ("amount".equals(currentElementName)) {
                                currentAmountStr = text;
                            } else if ("status".equals(currentElementName)) {
                                currentStatus = text;
                            }
                        }
                        break;

                    case XMLStreamConstants.END_ELEMENT:
                        String endElementName = reader.getLocalName();
                        currentElementName = ""; // Reset tên thẻ sau khi đọc xong nội dung

                        // Khi duyệt hết một nút đóng </transaction>, tiến hành xác thực dữ liệu biên
                        if ("transaction".equals(endElementName)) {
                            
                            // 1. Kiểm tra dữ liệu biên nghiệp vụ cốt lõi
                            if (currentId == null || currentId.trim().isEmpty()) {
                                throw new InvalidTransactionException("Lỗi nghiệp vụ: Mã giao dịch (id) không được rỗng.");
                            }
                            if (currentAmountStr == null) {
                                throw new InvalidTransactionException("Lỗi nghiệp vụ: Không tìm thấy thông tin số tiền (amount).");
                            }

                            try {
                                double amount = Double.parseDouble(currentAmountStr);
                                
                                // Kiểm tra ranh giới số tiền dương
                                if (amount <= 0) {
                                    throw new InvalidTransactionException("Lỗi nghiệp vụ: Số tiền amount phải lớn hơn 0. Giao dịch ID: " + currentId);
                                }

                                // Nạp bản ghi hợp lệ vào danh sách trả về
                                transactionList.add(new TransactionDTO(currentId, amount, currentStatus));

                            } catch (NumberFormatException e) {
                                System.err.println("Cảnh báo: Định dạng số tiền không hợp lệ tại ID " + currentId + " -> " + currentAmountStr);
                                throw new InvalidTransactionException("Lỗi định dạng số tiền của giao dịch ID: " + currentId);
                            }

                            // Reset các biến tạm để chuẩn bị đón nhận vòng lặp nút tiếp theo
                            currentId = null;
                            currentAmountStr = null;
                            currentStatus = null;
                        }
                        break;
                }
            }
        } catch (XMLStreamException e) {
            // Đánh chặn toàn bộ các lỗi XML sai cấu trúc cú pháp (như thiếu thẻ đóng)
            System.err.println("Thảm họa cú pháp: Chuỗi XML bị lỗi định dạng cấu trúc hoặc thiếu thẻ đóng! Chi tiết: " + e.getMessage());
            throw new RuntimeException("Sập luồng đồng bộ: Tài liệu XML không hợp lệ.");
        }

        return transactionList;
    }

    public static void main(String[] args) {
        // Chạy thử kiểm thử luồng dữ liệu chuẩn
        String validXml = "<transactions>" +
                "<transaction><id>TXN001</id><amount>150000</amount><status>SUCCESS</status></transaction>" +
                "<transaction><id>TXN002</id><amount>250000</amount><status>FAILED</status></transaction>" +
                "</transactions>";

        List<TransactionDTO> res = parseTransactions(validXml);
        System.out.println("Đồng bộ thành công số bản ghi: " + res.size()); // Đầu ra: 2
    }
}
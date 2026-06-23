Dưới đây là phần phân tích và giải quyết Bài 3 theo yêu cầu của bạn.

1. Phân tích lý do thất bại của Prompt thô
Prompt gốc: "Code này có chạy được không?"

Prompt này thất bại trong việc dò lỗi logic và trường hợp biên (edge cases) vì thiếu hụt nghiêm trọng các thành phần cốt lõi trong giao tiếp với AI:

Thiếu Role (Vai trò): AI mặc định đóng vai trò là một trợ lý ảo chung chung. Dưới góc độ ngôn ngữ, đoạn code trên hoàn toàn đúng cú pháp Java (không có lỗi compile), nên AI sẽ kết luận một cách máy móc là "có chạy được".

Thiếu Goal (Mục tiêu): Người dùng chỉ hỏi "chạy được không" thay vì yêu cầu "hãy tìm các lỗ hổng, lỗi logic hoặc trường hợp có thể làm sập ứng dụng". Do đó, AI không chủ động thực hiện bài test kiểm thử nào trong "đầu" nó cả.

Thiếu Context & Constraint (Bối cảnh & Ràng buộc): Không có ràng buộc yêu cầu AI phải kiểm tra các giá trị đầu vào đặc biệt (như null, rỗng, hoặc danh sách chứa phần tử null). Khác với con người có tư duy phản biện, AI cần được "bật công tắc" để chú ý đến các kịch bản ngoại lệ này.

2. Nội dung Prompt tối ưu
Để AI hoạt động như một công cụ dò lỗi sắc bén, chúng ta sẽ áp dụng mô hình 5 thành phần (Role - Goal - Context - Constraint - Format):

Đóng vai (Role): Hãy đóng vai là một Chuyên gia Kiểm thử phần mềm (Senior QA/Tester) và một Lập trình viên Java dạn dày kinh nghiệm. Bạn có tư duy sắc bén trong việc tìm kiếm các lỗ hổng logic và các kịch bản ngoại lệ (edge cases).

Bối cảnh (Context): Tôi có một đoạn mã nguồn Java tính giá trị trung bình của một danh sách số nguyên như sau:

Java
public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        return (double) sum / numbers.size();
    }
}
Mục tiêu (Goal): Nhiệm vụ của bạn là phân tích đoạn code trên, tìm ra tất cả các trường hợp biên có thể làm sập chương trình hoặc trả về kết quả sai logic, sau đó viết lại mã nguồn đã khắc phục lỗi và cung cấp kịch bản kiểm thử tự động.

Ràng buộc (Constraint): > 1. Bắt buộc phải chỉ ra cụ thể chuyện gì xảy ra nếu numbers bị null, nếu numbers bị rỗng (empty), và nếu danh sách chứa phần tử null.
2. Khắc phục lỗi bằng cách ném ra IllegalArgumentException với thông báo lỗi rõ ràng nếu đầu vào không hợp lệ.
3. Cung cấp file Test sử dụng thư viện JUnit 5 để bao phủ tất cả các trường hợp biên vừa nêu.

Định dạng (Format): Trình bày mạch lạc. Phần phân tích lỗi dùng danh sách (bullet points). Đoạn code Java đã sửa và JUnit test case phải được đặt trong các khối code markdown (block code) rõ ràng.

3. Kết quả mô phỏng từ AI sau khi chạy Prompt tối ưu
Dưới đây là kết quả phân tích, mã nguồn đã sửa và kịch bản kiểm thử dựa trên yêu cầu của bạn:

Phân tích các trường hợp biên (Edge Cases) gây lỗi:
Trường hợp numbers là null: Vòng lặp for-each trong Java sẽ ném ra NullPointerException (NPE) ngay lập tức khi cố gắng duyệt qua một đối tượng null.

Trường hợp numbers rỗng (isEmpty()): Hàm numbers.size() sẽ trả về 0. Biểu thức (double) sum / 0 trong Java sẽ không ném ra ArithmeticException do tử số đã được ép kiểu sang số thực (double), thay vào đó nó sẽ trả về giá trị NaN (Not a Number). Đây là một lỗi logic âm thầm rất nguy hiểm vì không làm sập ngay chương trình nhưng sẽ làm sai lệch hoàn toàn các tính toán phía sau.

Trường hợp danh sách chứa phần tử null (VD: [1, 2, null]): Do sử dụng kiểu dữ liệu nguyên thủy int num trong vòng lặp for-each, Java sẽ tự động "mở hộp" (auto-unboxing) từ Integer sang int. Nếu gặp giá trị null, thao tác unboxing này sẽ ném ra NullPointerException.

Mã nguồn Java đã được sửa lỗi:
Java
import java.util.List;

public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        // Kiểm tra danh sách null hoặc rỗng
        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách không được null hoặc rỗng.");
        }
        
        int sum = 0;
        for (Integer num : numbers) {
            // Kiểm tra phần tử null bên trong danh sách để tránh lỗi auto-unboxing
            if (num == null) {
                throw new IllegalArgumentException("Danh sách không được chứa phần tử null.");
            }
            sum += num;
        }
        
        return (double) sum / numbers.size();
    }
}
JUnit 5 Test Cases để kiểm thử mã nguồn:
Java
import org.junit.jupiter.api.Test;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

public class AverageCalculatorTest {

    @Test
    public void testCalculateAverage_Success() {
        List<Integer> numbers = Arrays.asList(2, 4, 6, 8);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(5.0, result, "Giá trị trung bình phải bằng 5.0");
    }

    @Test
    public void testCalculateAverage_NullList_ThrowsException() {
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(null);
        });
        assertEquals("Danh sách không được null hoặc rỗng.", exception.getMessage());
    }

    @Test
    public void testCalculateAverage_EmptyList_ThrowsException() {
        List<Integer> emptyList = Collections.emptyList();
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(emptyList);
        });
        assertEquals("Danh sách không được null hoặc rỗng.", exception.getMessage());
    }

    @Test
    public void testCalculateAverage_ListWithNullElement_ThrowsException() {
        List<Integer> listWithNull = Arrays.asList(1, 2, null, 4);
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(listWithNull);
        });
        assertEquals("Danh sách không được chứa phần tử null.", exception.getMessage());
    }
}

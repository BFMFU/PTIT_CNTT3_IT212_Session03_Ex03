1. Phân tích vì sao prompt "Code này có chạy được không?" thất bại

Prompt:

"Code này có chạy được không?"

là một prompt quá ngắn và mơ hồ nên AI thường chỉ kiểm tra ở mức cơ bản:

Mã có đúng cú pháp Java hay không.
Có biên dịch được hay không.
Có lỗi syntax hay không.

Trong khi đó, prompt không yêu cầu AI:

Phân tích lỗi logic.
Kiểm tra các trường hợp biên (edge cases).
Đóng vai trò QA/Tester.
Tìm nguyên nhân làm chương trình sập.
Sinh test case kiểm thử.
Các vấn đề của prompt này theo cấu trúc Prompt Engineering
Thành phần	Thiếu sót
Vai trò (Role)	Không chỉ định AI là QA/Tester
Bối cảnh (Context)	Không nói đây là code cần review chất lượng
Nhiệm vụ (Task)	Chỉ hỏi "có chạy được không"
Ràng buộc (Constraints)	Không yêu cầu kiểm tra null, empty list, edge case
Đầu ra mong muốn (Output Format)	Không yêu cầu báo cáo lỗi hoặc mã sửa

Kết quả là AI có xu hướng trả lời:

"Code đúng cú pháp, có thể chạy được."

Trong khi bỏ sót:

Trường hợp 1: numbers == null
calculateAverage(null);

Khi thực hiện:

for (int num : numbers)

sẽ phát sinh:

NullPointerException
Trường hợp 2: numbers.isEmpty()
calculateAverage(new ArrayList<>());

Lúc đó:

numbers.size() == 0

và phép chia:

(double) sum / 0

là lỗi logic nghiêm trọng.

Mặc dù Java sẽ trả về:

Infinity

đối với phép chia số thực cho 0, nhưng kết quả này không phản ánh giá trị trung bình hợp lệ và có thể gây lỗi dây chuyền trong hệ thống.

2. Prompt mới áp dụng cấu trúc 5 thành phần
Bạn là một Senior QA Engineer và Java Code Reviewer với hơn 10 năm kinh nghiệm trong việc tìm lỗi logic, lỗi biên (Edge Cases), lỗi Runtime Exception và thiết kế kiểm thử phần mềm.


Tôi đang review một đoạn mã Java tính giá trị trung bình của danh sách số nguyên. Đoạn mã đã được xác nhận là đúng cú pháp nhưng nghi ngờ tồn tại lỗi logic ở các trường hợp dữ liệu biên.


public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}

Hãy thực hiện các bước sau:

1. Phân tích mã nguồn dưới góc nhìn QA/Tester.
2. Xác định tất cả các trường hợp biên (Edge Cases) có thể gây lỗi hoặc làm hệ thống trả về kết quả sai.
3. Chỉ rõ loại Exception hoặc hành vi bất thường có thể xảy ra.
4. Giải thích nguyên nhân gốc rễ của từng lỗi.
5. Đề xuất phương án sửa lỗi phù hợp theo Java Best Practices.
6. Sinh lại phiên bản mã nguồn hoàn chỉnh đã được sửa lỗi.
7. Viết đầy đủ JUnit 5 test cases để kiểm thử:
   - numbers == null
   - danh sách rỗng
   - danh sách 1 phần tử
   - danh sách nhiều phần tử
   - danh sách chứa số âm
   - danh sách chứa giá trị Integer lớn
8. Giải thích ngắn gọn ý nghĩa của từng test case.

- Phải phân tích trước khi sửa code.
- Không bỏ qua bất kỳ trường hợp biên nào.
- Mã nguồn phải sử dụng Java chuẩn.
- Test sử dụng JUnit 5.
- Kết quả trả về theo thứ tự:
  1. Danh sách lỗi
  2. Phân tích nguyên nhân
  3. Mã nguồn đã sửa
  4. JUnit Test Cases
  5. Tổng kết QA
  6. Toàn bộ kết quả nằm trong một khối code markdown

3. Kết quả thử prompt mới

# 1. Danh sách lỗi

## Lỗi 1: NullPointerException khi numbers == null

### Tình huống
```java
calculateAverage(null);
```

### Hành vi
Chương trình ném:

```java
java.lang.NullPointerException
```

### Vị trí lỗi
```java
for (int num : numbers)
```

hoặc

```java
numbers.size()
```

---

## Lỗi 2: Chia cho 0 khi danh sách rỗng

### Tình huống
```java
calculateAverage(Collections.emptyList());
```

### Hành vi

```java
(double) 0 / 0
```

Kết quả:

```java
NaN
```

Không phát sinh Exception nhưng trả về kết quả không hợp lệ.

### Vị trí lỗi
```java
return (double) sum / numbers.size();
```

---

## Lỗi 3: Integer Overflow khi tổng vượt quá giới hạn int

### Tình huống

```java
List<Integer> numbers =
    Arrays.asList(Integer.MAX_VALUE, Integer.MAX_VALUE);
```

### Hành vi

```java
sum += num;
```

gây tràn số:

```java
2147483647 + 2147483647
=
-2
```

Kết quả trung bình sai hoàn toàn.

### Ví dụ

Giá trị đúng:

```java
(2147483647 + 2147483647) / 2
=
2147483647
```

Giá trị thực tế:

```java
-2 / 2
=
-1
```

---

## Lỗi 4: Danh sách chứa phần tử null

### Tình huống

```java
Arrays.asList(1, null, 3)
```

### Hành vi

Java phải auto-unboxing:

```java
Integer -> int
```

tại:

```java
for (int num : numbers)
```

sẽ phát sinh:

```java
NullPointerException
```

---

## Lỗi 5: Không xác thực dữ liệu đầu vào

Hiện tại method chấp nhận mọi đầu vào mà không kiểm tra:

- null list
- empty list
- phần tử null

Điều này vi phạm nguyên tắc Fail Fast.

---

# 2. Phân tích nguyên nhân

| STT | Lỗi | Nguyên nhân gốc rễ |
|------|------|------|
| 1 | NullPointerException | Không kiểm tra numbers == null |
| 2 | NaN khi list rỗng | Chia cho 0 |
| 3 | Integer Overflow | Dùng int để cộng dồn |
| 4 | NullPointerException | Auto-unboxing phần tử Integer null |
| 5 | Thiếu validation | Không kiểm tra dữ liệu đầu vào |

---

# 3. Mã nguồn đã sửa

## Mục tiêu

- Fail Fast
- Không chia cho 0
- Không bị Integer Overflow
- Thông báo lỗi rõ ràng
- Tuân thủ Java Best Practices

```java
import java.util.List;
import java.util.Objects;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException(
                    "Input list must not be null");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "Input list must not be empty");
        }

        long sum = 0;

        for (Integer num : numbers) {

            if (num == null) {
                throw new IllegalArgumentException(
                        "List must not contain null elements");
            }

            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

---

# 4. JUnit 5 Test Cases

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void shouldThrowExceptionWhenListIsNull() {

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(null));

        assertEquals(
                "Input list must not be null",
                exception.getMessage());
    }

    @Test
    void shouldThrowExceptionWhenListIsEmpty() {

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(
                                Collections.emptyList()));

        assertEquals(
                "Input list must not be empty",
                exception.getMessage());
    }

    @Test
    void shouldReturnAverageForSingleElement() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(10));

        assertEquals(10.0, result);
    }

    @Test
    void shouldReturnAverageForMultipleElements() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(10, 20, 30, 40));

        assertEquals(25.0, result);
    }

    @Test
    void shouldReturnAverageForNegativeNumbers() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(-10, -20, -30));

        assertEquals(-20.0, result);
    }

    @Test
    void shouldHandleLargeIntegerValuesWithoutOverflow() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(
                                Integer.MAX_VALUE,
                                Integer.MAX_VALUE));

        assertEquals(
                (double) Integer.MAX_VALUE,
                result);
    }

    @Test
    void shouldThrowExceptionWhenListContainsNullElement() {

        List<Integer> numbers =
                Arrays.asList(1, null, 3);

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(numbers));

        assertEquals(
                "List must not contain null elements",
                exception.getMessage());
    }
}
```

---

# 5. Ý nghĩa của từng Test Case

| Test Case | Mục đích |
|------------|------------|
| shouldThrowExceptionWhenListIsNull | Kiểm tra xử lý đầu vào null |
| shouldThrowExceptionWhenListIsEmpty | Đảm bảo không xảy ra chia cho 0 |
| shouldReturnAverageForSingleElement | Kiểm tra trường hợp tối thiểu hợp lệ |
| shouldReturnAverageForMultipleElements | Kiểm tra luồng xử lý thông thường |
| shouldReturnAverageForNegativeNumbers | Kiểm tra tính toán với số âm |
| shouldHandleLargeIntegerValuesWithoutOverflow | Xác nhận đã loại bỏ lỗi tràn số int |
| shouldThrowExceptionWhenListContainsNullElement | Kiểm tra phần tử null trong danh sách |

---

# 6. Tổng kết QA

## Mức độ nghiêm trọng

| Lỗi | Severity |
|------|------|
| numbers == null | High |
| list rỗng | High |
| integer overflow | Critical |
| phần tử null | High |

## Đánh giá phiên bản gốc

Ưu điểm:
- Đơn giản
- Dễ đọc
- Đúng cú pháp

Nhược điểm:
- Không xử lý dữ liệu biên
- Có thể trả về NaN
- Có thể ném NullPointerException
- Có thể sinh kết quả sai do Integer Overflow

## Đánh giá phiên bản đã sửa

Đã xử lý đầy đủ:

✓ numbers == null  
✓ danh sách rỗng  
✓ phần tử null  
✓ integer overflow bằng long accumulator  
✓ Fail Fast với IllegalArgumentException  
✓ Có bộ JUnit 5 bao phủ các edge cases quan trọng

Mức độ bao phủ kiểm thử đề xuất: ~95% cho toàn bộ các nhánh logic của phương thức calculateAverage().
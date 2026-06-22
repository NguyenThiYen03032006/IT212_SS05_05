# BÀI 5: Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất (Rate Limiter) - SafePay API Gateway

## 1. Mô tả ý đồ thiết kế quy trình 3 bước

Mục tiêu của quy trình ba bước là áp dụng kết hợp nhiều kỹ thuật Prompt Engineering để xây dựng một hệ thống **Rate Limiter** vừa đúng nghiệp vụ, vừa có khả năng hoạt động trong môi trường phân tán (Distributed System).

* **Bước 1 - Multiple Options & Trade-offs:**
  Không yêu cầu AI viết code ngay mà trước tiên phân tích nhiều thuật toán Rate Limiting phổ biến, so sánh ưu/nhược điểm để lựa chọn giải pháp phù hợp.

* **Bước 2 - What-if Distributed Scenario:**
  Đặt giả định hệ thống chạy trên nhiều máy chủ. AI cần phân tích rủi ro của việc lưu biến đếm trong bộ nhớ cục bộ và đề xuất sử dụng Redis làm bộ nhớ dùng chung nhằm đảm bảo dữ liệu giới hạn tần suất nhất quán.

* **Bước 3 - Code Generation with CoT:**
  Sau khi lựa chọn kiến trúc, yêu cầu AI thiết kế mã nguồn Java Spring Boot với Spring Data Redis, xử lý các trường hợp lỗi thực tế như Redis mất kết nối, có cơ chế Fallback để bảo vệ API và ghi log chuyên nghiệp bằng `@Slf4j`.

---

# 2. Bước 1 - Prompt tư vấn thuật toán (Multiple Options & Trade-offs)

## Prompt

```text
Bạn là một System Architect chuyên thiết kế API Gateway có khả năng chịu tải cao.

Bối cảnh:
Tôi đang xây dựng hệ thống SafePay API Gateway. Mỗi API Key chỉ được phép gửi tối đa 100 request trong vòng 1 phút. Nếu vượt quá giới hạn, hệ thống phải trả về HTTP 429 (Too Many Requests).

Nhiệm vụ:
Hãy phân tích ít nhất 2 thuật toán Rate Limiting phổ biến trong Java, bao gồm:
- Fixed Window Counter.
- Token Bucket.

Yêu cầu:
1. Giải thích nguyên lý hoạt động của từng thuật toán.
2. Lập bảng so sánh Trade-offs theo:
   - Độ chính xác khi giới hạn request.
   - Khả năng xử lý traffic tăng đột biến (burst traffic).
   - Độ phức tạp triển khai.
   - Mức sử dụng bộ nhớ.
   - Mức độ phù hợp cho API Gateway.
3. Đưa ra khuyến nghị thuật toán phù hợp nhất cho SafePay.

Định dạng đầu ra:
- Giải thích từng thuật toán.
- Có bảng so sánh.
- Có kết luận lựa chọn cuối cùng.
```

---

# 3. Minh chứng Log Chat - Lượt 1

## User

```text
[Prompt Bước 1 ở trên]
```

## AI

### Thuật toán 1: Fixed Window Counter

Nguyên lý:

* Chia thời gian thành các cửa sổ cố định (ví dụ 1 phút).
* Mỗi API Key có một bộ đếm số request trong cửa sổ hiện tại.
* Khi request mới đến:

  * Nếu số lượng request < 100 → cho phép truy cập.
  * Nếu đạt 100 → từ chối và trả HTTP 429.
* Khi sang phút tiếp theo, bộ đếm được reset về 0.

Ưu điểm:

* Dễ triển khai.
* Tiêu tốn ít tài nguyên.
* Tốc độ xử lý nhanh.

Nhược điểm:

* Có thể xảy ra hiện tượng burst ở ranh giới cửa sổ.
* Ví dụ người dùng gửi 100 request ở giây thứ 59 và 100 request ở giây thứ 60, tổng cộng 200 request chỉ trong 2 giây.

---

### Thuật toán 2: Token Bucket

Nguyên lý:

* Mỗi API Key sở hữu một "xô token".
* Token được nạp vào xô theo một tốc độ cố định.
* Mỗi request tiêu thụ một token.
* Nếu còn token → cho phép truy cập.
* Hết token → trả về HTTP 429.

Ưu điểm:

* Cho phép một lượng nhỏ burst traffic hợp lệ.
* Kiểm soát lưu lượng mượt mà hơn.
* Phù hợp với hệ thống API Gateway.

Nhược điểm:

* Cài đặt phức tạp hơn Fixed Window.
* Cần quản lý quá trình nạp token chính xác.

---

### Bảng so sánh Trade-offs

| Tiêu chí            | Fixed Window | Token Bucket |
| ------------------- | ------------ | ------------ |
| Độ chính xác        | Trung bình   | Cao          |
| Burst Traffic       | Kém          | Tốt          |
| Độ phức tạp         | Thấp         | Trung bình   |
| Bộ nhớ              | Thấp         | Trung bình   |
| Phù hợp API Gateway | Khá phù hợp  | Rất phù hợp  |

---

### Kết luận

Đối với SafePay API Gateway, Token Bucket là lựa chọn phù hợp hơn vì kiểm soát lưu lượng ổn định, tránh các đợt tăng đột biến và mang lại trải nghiệm người dùng tốt hơn.

---

# 4. Bước 2 - Prompt phân tích hệ thống phân tán (What-if Distributed Scenario)

## Prompt

```text
Bạn là một Distributed System Architect.

Giả định:
SafePay API Gateway hiện chạy trên cụm 3 máy chủ phía sau Load Balancer.

Vấn đề:
Nếu mỗi máy chủ lưu biến đếm Rate Limiter trong bộ nhớ cục bộ (HashMap hoặc ConcurrentHashMap), giới hạn 100 request/phút sẽ bị sai lệch vì mỗi máy có một bộ đếm riêng.

Yêu cầu:
1. Phân tích tại sao Local Memory Rate Limiter không phù hợp trong hệ thống Distributed.
2. Đề xuất kiến trúc sử dụng Redis làm kho lưu trữ tập trung.
3. Giải thích cách sử dụng Redis Atomic Counter và TTL để giới hạn 100 request trong 1 phút.
4. Đưa ra sơ đồ kiến trúc đơn giản bằng text.
```

---

# 5. Minh chứng Log Chat - Lượt 2

## AI

### Vấn đề của Local Memory

Ví dụ:

* Server A nhận 80 request.
* Server B nhận 80 request.
* Server C nhận 80 request.

Mỗi server đều nghĩ API Key vẫn chưa vượt quá giới hạn.

Tổng thực tế:

* 240 request/phút.

Điều này vi phạm quy tắc giới hạn 100 request/phút.

---

### Giải pháp Redis Distributed Rate Limiter

Kiến trúc:

```text
              Client
                 |
                 v
          Load Balancer
                 |
      +----------+----------+
      |          |          |
 Server A   Server B   Server C
      \          |          /
       \         |         /
        +----------------+
        |     Redis      |
        | Atomic Counter |
        +----------------+
```

Cách hoạt động:

* Key: `rate_limit:{apiKey}`
* Mỗi request gọi lệnh `INCR` trong Redis.
* Redis tăng bộ đếm một cách Atomic.
* Khi key được tạo lần đầu, đặt TTL là 60 giây.
* Nếu giá trị counter > 100 → trả HTTP 429.

---

# 6. Bước 3 - Prompt sinh mã nguồn với CoT

## Prompt

```text
Bạn là một Senior Java Spring Boot Developer.

Hãy thiết kế một Distributed Rate Limiter sử dụng Spring Data Redis.

Quy trình thực hiện:
1. Phân tích từng bước cách kiểm tra giới hạn request.
2. Giải thích chiến lược lưu trữ API Key trong Redis.
3. Thiết kế class RateLimiterService.

Yêu cầu kỹ thuật:
- Sử dụng Spring Boot và Spring Data Redis.
- Giới hạn 100 request/phút cho mỗi API Key.
- Sử dụng Redis Atomic Counter và TTL 60 giây.
- Ghi log bằng Lombok @Slf4j.
- Nếu Redis bị lỗi hoặc mất kết nối:
  + Ghi log ERROR.
  + Áp dụng cơ chế Fallback để bảo vệ hệ thống.
  + Giải thích lựa chọn Fail-Open hoặc Fail-Closed.
- Trả về mã nguồn Java hoàn chỉnh kèm giải thích.
```

---

# 7. Minh chứng Log Chat - Lượt 3

## AI

### Phân tích thiết kế

Quy trình xử lý:

1. Nhận API Key từ request.
2. Tạo Redis key theo mẫu `rate_limit:{apiKey}`.
3. Thực hiện tăng counter bằng Redis `INCR`.
4. Nếu đây là request đầu tiên, đặt thời gian hết hạn 60 giây.
5. Nếu số lượng request vượt quá 100, từ chối và trả HTTP 429.
6. Nếu Redis lỗi, kích hoạt Fallback.

---

### Mã nguồn Java RateLimiterService

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;

@Service
@RequiredArgsConstructor
@Slf4j
public class RateLimiterService {

    private static final int LIMIT = 100;
    private static final Duration WINDOW = Duration.ofMinutes(1);

    private final StringRedisTemplate redisTemplate;

    public boolean allowRequest(String apiKey) {

        String key = "rate_limit:" + apiKey;

        try {
            Long count = redisTemplate
                    .opsForValue()
                    .increment(key);

            if (count != null && count == 1) {
                redisTemplate.expire(key, WINDOW);
            }

            boolean allowed = count != null && count <= LIMIT;

            if (!allowed) {
                log.warn("Rate limit exceeded for API key: {}", apiKey);
            }

            return allowed;

        } catch (Exception ex) {

            log.error("Redis unavailable. Fallback activated.", ex);

            // Fail-Closed: từ chối request khi không thể kiểm tra giới hạn
            return false;
        }
    }
}
```

---

# 8. Giải thích cơ chế Fallback khi Redis gặp sự cố

Có hai chiến lược:

### Fail-Open

* Cho phép request tiếp tục khi Redis lỗi.
* Ưu điểm:

  * Không làm gián đoạn người dùng hợp lệ.
* Nhược điểm:

  * Có nguy cơ bị tấn công DDoS vì Rate Limiter bị vô hiệu hóa.

### Fail-Closed

* Từ chối request khi Redis không hoạt động.

Ưu điểm:

* Bảo vệ hệ thống tài chính khỏi việc vượt quá giới hạn.

Nhược điểm:

* Có thể từ chối cả các yêu cầu hợp lệ.

Với hệ thống tài chính **SafePay**, lựa chọn **Fail-Closed** là phù hợp hơn vì ưu tiên tính an toàn và khả năng chống lạm dụng API.

---

# 9. Kết luận

Quy trình 3 bước này kết hợp nhiều kỹ thuật Prompt Engineering:

* **Multiple Options & Trade-offs:** Giúp lựa chọn thuật toán Rate Limiter phù hợp thay vì viết code ngay.
* **What-if Distributed Scenario:** Đánh giá rủi ro khi triển khai trên nhiều máy chủ và đưa ra kiến trúc Redis phân tán.
* **Chain-of-thought (CoT):** Yêu cầu AI phân tích thiết kế trước khi sinh mã nguồn, giúp tạo ra giải pháp đúng kiến trúc và dễ bảo trì.

Nhờ cách tiếp cận từng bước, hệ thống Rate Limiter của SafePay không chỉ hoạt động đúng nghiệp vụ (100 request/phút, HTTP 429) mà còn đảm bảo khả năng mở rộng, tính nhất quán dữ liệu và khả năng chịu lỗi trong môi trường Production.

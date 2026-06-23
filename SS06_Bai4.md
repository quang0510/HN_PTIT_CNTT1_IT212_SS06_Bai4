1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao do bạn thiết kế.
   Bạn là một Chuyên gia Đào tạo Kỹ thuật (Technical Trainer) kiêm Kiến trúc sư Giải pháp Reactive Programming. Tôi là một lập trình viên Java Spring Boot đang cần nâng cấp tư duy từ xử lý đồng bộ (Blocking) sang bất đồng bộ (Non-blocking) để tích hợp bên thứ 3 cho hệ thống "SpeedyCart".
   Hãy hướng dẫn tôi hiểu sâu sắc về WebClient (Spring WebFlux) thông qua các cấp độ giải thích, ma trận so sánh, và cung cấp mã nguồn triển khai thực tế phục vụ luồng gửi đơn hàng sang đối tác vận chuyển.
   Level-based Explanation:
   Cấp độ 1 (Beginner): Giải thích cơ chế Asynchronous và Non-blocking của WebClient bằng một phép ẩn dụ thực tế trong đời sống (ví dụ: cách phục vụ tại nhà hàng, quán cà phê hoặc quầy gọi món).
   Cấp độ 2 (Senior Developer): Giải thích bản chất kiến trúc bên dưới sử dụng các thuật ngữ chuyên sâu bao gồm: Netty, Event Loop Group, Reactive Streams Specification, Backpressure, và vòng đời của hai Publisher Mono và Flux.
   Comparative Analysis: Lập một bảng so sánh sử dụng Markdown Table giữa RestTemplate (Blocking I/O) và WebClient (Non-blocking I/O) tập trung vào các tiêu chí: Mô hình Thread xử lý (Thread-per-request vs Event Loop), Mức tiêu thụ tài nguyên (CPU/RAM), và Hành vi của hệ thống khi đối mặt với 10,000 request đồng thời (Concurrently).
   Practical Examples: Viết một class Java Spring Boot có tên là DeliveryIntegrationService. Dịch vụ này sử dụng WebClient để thực hiện một lệnh POST request bất đồng bộ gửi dữ liệu đơn hàng (OrderDeliveryDto) sang API của đối tác vận chuyển.
   Ràng buộc kỹ thuật: Cấu hình cơ hạ tầng Netty bên dưới với Connection Timeout là 5 giây, Read/Write Timeout là 5 giây. Tích hợp cơ chế tự động Retry 3 lần (với độ trễ tăng dần - Backoff) nếu gặp lỗi mạng hoặc Timeout trước khi chính thức ném lỗi. Ghi log tường minh bằng @Slf4j.
   Các thuật ngữ kỹ thuật cần giữ nguyên tiếng Anh để đảm bảo tính chuẩn xác.
   Mã nguồn viết theo chuẩn Spring Boot 3.x, sử dụng Java 17+, viết sạch (Clean Code), có comment giải thích rõ ràng tại các toán tử Reactive (như retryWhen, onErrorResume, subscribeOn).
2. Minh chứng chạy thực tế
   Chào bạn, với tư cách là một Chuyên gia Đào tạo Kỹ thuật kiêm Kiến trúc sư Giải pháp Reactive Programming, tôi rất vui được đồng hành cùng bạn trong bước chuyển mình quan trọng từ tư duy Imperative (Mệnh lệnh/Đồng bộ) sang Reactive (Phản ứng/Bất đồng bộ).

Dưới đây là cẩm nang phân tích sâu sắc từ lý thuyết đến thực thi của `WebClient` phục vụ cho hệ thống **SpeedyCart**.

---

## 1. Level-based Explanation (Giải thích theo cấp độ)

### Cấp độ 1: Beginner – Phép ẩn dụ "Quán Cà Phê Công Nghệ"

Để hiểu về **Asynchronous (Bất đồng bộ)** và **Non-blocking (Không chặn)**, hãy so sánh hai mô hình vận hành sau:

- **Mô hình `RestTemplate` (Quán cà phê truyền thống - Blocking I/O):** Bạn đến quầy, gọi một ly Capuccino. Nhân viên thu ngân nhận order của bạn, sau đó họ _đi thẳng vào quầy pha chế và đứng đợi_ cho đến khi ly cà phê hoàn thành (mất 5 phút). Trong suốt 5 phút đó, nhân viên này hoàn toàn bị "khóa" (Blocked), không thể nhận order của người khách tiếp theo. Nếu có 100 khách hàng đến cùng lúc, quán bắt buộc phải thuê đúng 100 nhân viên thu ngân để phục vụ. Hệ thống sẽ rơi vào trạng thái cạn kiệt tài nguyên (_Thread Starvation_).
- **Mô hình `WebClient` (Quán cà phê công nghệ - Non-blocking I/O):** Bạn đến quầy, gọi món và thanh toán. Nhân viên thu ngân nhận order, hệ thống in cho bạn một **Thiết bị báo rung tự động** (đây chính là một `Mono` – lời hứa rằng kết quả sẽ có trong tương lai). Nhân viên thu ngân mời bạn ra ghế ngồi đợi và ngay lập tức tiếp nhận order của người khách tiếp theo. Khi quầy bar pha chế xong, thiết bị trên tay bạn sẽ rung lên (**Event Trigger**), bạn tự ra quầy nhận đồ. Tại đây, chỉ cần 1 hoặc 2 nhân viên thu ngân là có thể xử lý luồng order của hàng trăm khách hàng một cách mượt mà.

---

### Cấp độ 2: Senior Developer – Kiến trúc Reactive Under the Hood

Đi sâu vào tầng Core, `WebClient` thiết lập một mô hình kiến trúc hoàn toàn khác biệt dựa trên nền tảng **Netty**:

1. **Netty & Event Loop Group:** Không giống như Tomcat tạo ra một Thread Pool lớn (mặc định 200 threads) theo mô hình _Thread-per-request_, Netty chạy trên một cụm Thread cực kỳ nhỏ (mặc định bằng số Cores CPU vật lý nhân đôi) gọi là **Event Loop Group**. Mỗi Event Loop chịu trách nhiệm quản lý hàng ngàn kết nối bằng cơ chế Multiplexing thông qua Selector của Hệ điều hành (OS). Khi `WebClient` gửi một HTTP POST request sang API vận chuyển, nó đăng ký một I/O Event và giải phóng ngay Thread đó. Khi dữ liệu phản hồi từ bên thứ 3 đổ về Network Interface Card (NIC), OS sẽ thông báo cho Selector để Event Loop quay lại xử lý payload.
2. **Reactive Streams Specification & Backpressure:** `WebClient` hiện thực hóa đặc tả Reactive Streams, đảm bảo dữ liệu di chuyển theo cơ chế Push-model có kiểm soát. **Backpressure** là vũ khí cốt lõi: nó cho phép Subscriber (SpeedyCart) phát tín hiệu ngược lại cho Publisher (API bên thứ 3 hoặc Netty buffer) về số lượng item mà nó có khả năng xử lý tại một thời điểm, ngăn chặn hoàn toàn thảm họa tràn bộ nhớ (_Out Of Memory - OOM_) khi đối tác trả về lượng payload khổng lồ một cách đột ngột.
3. **Vòng đời của Publisher (`Mono` và `Flux`):** \* `Mono<T>`: Đại diện cho một luồng bất đồng bộ sinh ra **0 hoặc 1** phần tử (phù hợp cho các HTTP Request/Response truyền thống).

- `Flux<T>`: Đại diện cho một luồng sinh ra **0 đến N** phần tử (phù hợp cho luồng dữ liệu Stream, SSE, WebSocket).
- _Vòng đời:_ Cả `Mono` và `Flux` đều tuân theo nguyên lý **Lazy Execution**. Nghĩa là "Nothing happens until you subscribe". Khi bạn thiết lập một chuỗi toán tử (To-be-computed chain), nó chỉ là một bản thiết kế (Blueprint). Chỉ khi có lời gọi `.subscribe()` (hoặc được Spring WebFlux tự động subscribe khi trả về Controller), luồng I/O thực sự mới được kích hoạt.

---

## 2. Comparative Analysis (Ma trận So sánh)

Dưới đây là bảng so sánh bản chất vận hành khi hệ thống đối mặt với mức tải cao (**10,000 Concurrent Requests**):

| Tiêu chí                                        | RestTemplate (Blocking I/O)                                                                                                                                                                                                                                                | WebClient (Non-blocking I/O)                                                                                                                                                                                                              |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mô hình Thread xử lý**                        | **Thread-per-request**. 1 Request = 1 Dedicated Thread từ đầu đến cuối luồng.                                                                                                                                                                                              | **Event Loop Model**. Một vài Thread cố định xử lý vòng lặp sự kiện bất đồng bộ cho tất cả các Request.                                                                                                                                   |
| **Mức tiêu thụ tài nguyên (CPU/RAM)**           | **Rất cao**. Mỗi Thread trong môi trường JVM chiếm dụng trung bình `1MB` Stack Memory. 10,000 requests đồng thời sẽ cần tới $\approx$ **10GB RAM** chỉ để duy trì các Thread ở trạng thái ngủ (Idle/Waiting). CPU bị quá tải do hiện tượng **Context Switching** liên tục. | **Cực thấp**. Vì số lượng Thread cố định (ví dụ: 8 hoặc 16 threads), Stack Memory tiêu tốn không đáng kể. Bộ nhớ RAM chủ yếu dùng để lưu trữ các Event Metadata mỏng. CPU đạt hiệu suất tối đa vì không phải đổi ngữ cảnh luồng liên tục. |
| **Hành vi khi xử lý 10,000 requests đồng thời** | **Thread Starvation & Timeout**. Khi vượt quá giới hạn cấu hình của Thread Pool, các request sau sẽ bị đẩy vào hàng đợi (Queue). Nếu hàng đợi đầy, hệ thống sẽ từ chối dịch vụ (Connection Refused) hoặc gây nghẽn latency nghiêm trọng ($>30s$).                          | **Ổn định & High Throughput**. Hệ thống xử lý mượt mà vì Netty chấp nhận hàng vạn kết nối dạng Socket Channel mở cùng lúc mà không cần sinh Thread mới. Latency được giữ ở mức tối ưu của mạng.                                           |

---

## 3. Practical Examples (Mã nguồn Triển khai Thực tế)

Mã nguồn dưới đây được thiết kế hoàn chỉnh theo chuẩn Enterprise, tích hợp khả năng chống chịu lỗi (Fault Tolerance) cao cấp của Project Reactor.

### Cấu hình Hạ tầng WebClient (`WebClientConfig.java`)

```java
package com.speedycart.config;

import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;
import io.netty.handler.timeout.WriteTimeoutHandler;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;

import java.time.Duration;
import java.util.concurrent.TimeUnit;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient deliveryWebClient(WebClient.Builder builder) {
        // Cấu hình HttpClient của Netty với các thông số timeout Production
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000) // Connection Timeout: 5 giây
                .responseTimeout(Duration.ofSeconds(5)) // Read Timeout cho toàn bộ Request
                .doOnConnected(conn -> conn
                        .addHandlerLast(new ReadTimeoutHandler(5, TimeUnit.SECONDS))  // Read Timeout ở tầng Socket Channel
                        .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS))); // Write Timeout ở tầng Socket Channel

        return builder
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .baseUrl("https://api.ghn.vn/v2") // Giả định domain của Giao Hàng Nhanh
                .build();
    }
}

```

### Các Data Transfer Objects (DTOs)

```java
package com.speedycart.dto;

import java.math.BigDecimal;

public record OrderDeliveryDto(String orderId, String customerName, String shippingAddress, BigDecimal totalWeight) {}
public record DeliveryResponseDto(String trackingCode, String status, String message) {}

```

### Lớp Dịch vụ Tích hợp API Vận chuyển (`DeliveryIntegrationService.java`)

```java
package com.speedycart.service;

import com.speedycart.dto.DeliveryResponseDto;
import com.speedycart.dto.OrderDeliveryDto;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientResponseException;
import reactor.core.publisher.Mono;
import reactor.core.scheduler.Schedulers;
import reactor.util.retry.Retry;

import java.time.Duration;
import java.util.concurrent.TimeoutException;

@Slf4j
@Service
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;

    /**
     * Gửi thông tin đơn hàng sang bên thứ 3 một cách Asynchronous và Non-blocking.
     */
    public Mono<DeliveryResponseDto> sendOrderToDeliveryPartner(OrderDeliveryDto deliveryDto) {
        log.info("Khởi tạo luồng gọi API vận chuyển bất đồng bộ cho Order ID: {}", deliveryDto.orderId());

        return deliveryWebClient.post()
                .uri("/shipment/public/create")
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(deliveryDto)
                .retrieve()
                // Xử lý khi nhận về các HTTP Status Code lỗi (4xx, 5xx)
                .onStatus(status -> status.is4xxClientError() || status.is5xxServerError(), clientResponse -> {
                    log.error("Đối tác vận chuyển trả về mã lỗi HTTP: {}", clientResponse.statusCode());
                    return clientResponse.createException(); // Biến đổi thành WebClientResponseException
                })
                .bodyToMono(DeliveryResponseDto.class)

                // [Toán tử Retry]: Tự động thực hiện lại nếu gặp lỗi sập mạng hoặc Timeout
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(2)) // Thử lại 3 lần, độ trễ tăng dần (Exponential Backoff): 2s, 4s, 8s
                        .filter(this::isRetryableException) // Chỉ kích hoạt retry đối với các lỗi mạng hoặc timeout xác định trước
                        .doBeforeRetry(retrySignal -> log.warn("Gặp sự cố kết nối API vận chuyển. Đang tiến hành Thử lại (Retry) lần {}/3. Lý do: {}",
                                retrySignal.totalRetries() + 1, retrySignal.failure().getMessage()))
                )

                // [Toán tử Fallback]: Xử lý khi toàn bộ số lần thử lại (Retry) đều thất bại hoàn toàn
                .onErrorResume(ex -> {
                    log.error("Tích hợp API vận chuyển cho đơn hàng {} THẤT BẠI HOÀN TOÀN sau tất cả các lần Retry. Lý do: {}",
                            deliveryDto.orderId(), ex.getMessage());
                    // Giải pháp Graceful Degradation: Trả về một Object mock mang trạng thái thất bại để luồng chính tiếp tục chạy,
                    // hoặc có thể lưu vào DB/Queue để tiến hành đồng bộ lại (Reconciliation) sau.
                    return Mono.just(new DeliveryResponseDto(null, "FAILED_INTEGRATION", ex.getMessage()));
                })

                // [Toán tử Thread Tuning]: Đảm bảo toàn bộ luồng callback hoặc xử lý hạ tầng tiếp theo
                // được chạy trên một Thread Pool tối ưu cho tác vụ I/O
                .subscribeOn(Schedulers.boundedElastic());
    }

    /**
     * Bộ lọc kiểm tra Exception xem có đủ điều kiện để thực hiện Retry hay không.
     * Tránh việc Retry vô ích khi lỗi thuộc về Client (ví dụ: 400 Bad Request, 401 Unauthorized).
     */
    private boolean isRetryableException(Throwable throwable) {
        // Retry nếu lỗi là Timeout hoặc mất kết nối vật lý ở tầng Netty
        if (throwable instanceof TimeoutException || throwable instanceof io.netty.channel.ConnectTimeoutException) {
            return true;
        }
        // Hoặc lỗi HTTP trả về từ server là đầu 5xx (Lỗi hệ thống tạm thời từ phía đối tác)
        if (throwable instanceof WebClientResponseException responseEx) {
            return responseEx.getStatusCode().is5xxServerError();
        }
        return false;
    }
}

```

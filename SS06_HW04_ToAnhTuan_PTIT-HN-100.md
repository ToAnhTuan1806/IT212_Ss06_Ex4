# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

---

# 1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao

```text
Hãy đóng vai trò là một Senior Java Backend Developer kiêm giảng viên kỹ thuật.

Tôi đang học cách tích hợp API vận chuyển bên thứ ba trong Spring Boot bằng WebClient (Spring WebFlux).

Hãy giải thích cho tôi cơ chế hoạt động Asynchronous và Non-blocking của WebClient theo 2 cấp độ:

Cấp độ 1:
Giải thích cho người mới bắt đầu bằng ví dụ đời sống thực tế như đặt món ăn tại nhà hàng, dễ hiểu.

Cấp độ 2:
Giải thích chuyên sâu cho Senior Developer với các khái niệm:
- Event Loop
- Reactive Streams
- Publisher / Subscriber
- Mono
- Flux

Tiếp theo hãy lập bảng so sánh giữa RestTemplate và WebClient dựa trên:

- Cơ chế Blocking / Non-blocking
- Mức sử dụng Thread
- Mức sử dụng RAM
- Khả năng xử lý 10.000 request đồng thời
- Khả năng mở rộng hệ thống


Sau phần phân tích, hãy viết class Java Spring Boot tên DeliveryIntegrationService.

Yêu cầu:

- Sử dụng WebClient để gọi API vận chuyển.
- Gửi POST request chứa thông tin đơn hàng.
- Timeout connection tối đa 5 giây.
- Nếu lỗi mạng hoặc timeout thì tự động Retry tối đa 3 lần.
- Sau 3 lần thất bại phải ném ngoại lệ.
- Sử dụng Lombok @Slf4j để ghi log.
- Code phải sạch, có chú thích tiếng Việt.
- Không sử dụng RestTemplate.
- Trả về code Java hoàn chỉnh.
```

---

# 2. Minh chứng chạy thực tế - Log phản hồi AI

## AI Response

---

# Phần 1: Giải thích WebClient

## Cấp độ 1 - Cho người mới

WebClient có thể hiểu giống như việc gọi món trong nhà hàng.

Với cách truyền thống:

Khách gọi món xong phải đứng chờ nhân viên lấy món.

Trong lập trình:

Thread phải chờ API trả kết quả.

Đây gọi là Blocking.


Với WebClient:

Khách gọi món xong có thể đi làm việc khác.

Khi món ăn hoàn thành, nhà hàng gọi khách quay lại nhận.

Trong hệ thống:

Thread không bị giữ lại trong lúc chờ API phản hồi.

Đây là Non-blocking.


---

# Cấp độ 2 - Cho Senior Developer

WebClient hoạt động dựa trên mô hình Reactive Programming.

Các thành phần chính:


## Event Loop

Event Loop là cơ chế xử lý sự kiện.

Một số lượng nhỏ thread có thể xử lý nhiều request bằng cách phân chia công việc.


Không giống mô hình Blocking:

```
10000 request
=
10000 thread
```

WebClient có thể:

```
10000 request
=
một số lượng nhỏ thread
+
event loop
```


---

## Reactive Streams

Reactive Streams sử dụng mô hình:

Publisher -> Subscriber


Publisher phát dữ liệu.

Subscriber nhận dữ liệu khi sẵn sàng.


---

## Mono

Mono đại diện cho:

```
0 hoặc 1 kết quả
```

Ví dụ:

Một API trả về thông tin đơn hàng.


---

## Flux

Flux đại diện cho:

```
nhiều kết quả
```

Ví dụ:

Danh sách nhiều sản phẩm.


---

# So sánh RestTemplate và WebClient

| Tiêu chí | RestTemplate | WebClient |
|-|-|-|
| Kiểu xử lý | Blocking | Non-blocking |
| Thread | Mỗi request giữ một thread | Dùng Event Loop |
| RAM | Cao khi nhiều request | Thấp hơn |
| 10000 request đồng thời | Dễ quá tải | Xử lý tốt |
| Mở rộng | Khó hơn | Tốt hơn |
| Reactive | Không hỗ trợ | Có hỗ trợ |


---

# DeliveryIntegrationService.java

```java
package com.speedycart.delivery;


import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.core.publisher.Mono;

import java.time.Duration;



@Service
@Slf4j
public class DeliveryIntegrationService {



    private final WebClient webClient;



    public DeliveryIntegrationService(
            WebClient.Builder builder
    ){

        this.webClient =
                builder
                .baseUrl(
                "https://api.delivery.com")
                .build();

    }




    public Mono<String> sendDelivery(
            Order order
    ){


        log.info(
        "Bắt đầu gửi đơn hàng {}",
        order.getId()
        );



        return webClient
                .post()
                .uri("/orders")


                .bodyValue(order)


                .retrieve()


                .bodyToMono(String.class)



                .timeout(
                Duration.ofSeconds(5)
                )


                .retry(3)



                .doOnSuccess(
                result ->
                log.info(
                "Gửi vận chuyển thành công {}",
                order.getId()
                )
                )



                .doOnError(
                error ->
                log.error(
                "Gửi vận chuyển thất bại",
                error)
                )



                .onErrorMap(
                ex ->
                new DeliveryException(
                "Không thể gửi đơn hàng",
                ex)
                );

    }

}
```

---

# DeliveryException.java

```java
public class DeliveryException
extends RuntimeException {


    public DeliveryException(
            String message,
            Throwable cause
    ){

        super(message,cause);

    }

}
```

---

# Kết luận

WebClient phù hợp với hệ thống có nhiều request đồng thời vì:

- Không giữ thread khi chờ API.
- Tiết kiệm tài nguyên.
- Phù hợp Microservices.
- Có Retry và Timeout giúp tăng độ ổn định.

Quy trình học gồm:

1. Giải thích từ cơ bản đến nâng cao.
2. So sánh công nghệ.
3. Áp dụng vào code thực tế.

Giúp hiểu bản chất thay vì chỉ sao chép code.
```
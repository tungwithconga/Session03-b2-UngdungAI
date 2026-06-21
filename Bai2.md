# Bài 2: Tối ưu Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập

## 1. Nội dung Prompt sau khi tối ưu

```text
Bạn hãy đóng vai là một Giảng viên Java giàu kinh nghiệm, có khả năng giảng dạy trực quan và dễ hiểu cho lập trình viên Java thực tập.

Nhiệm vụ của bạn là tóm tắt và hệ thống hóa đoạn tài liệu dưới đây về cơ chế Garbage Collection (GC) trong Java.

Yêu cầu thực hiện:
1. Tóm tắt nội dung thành một bảng so sánh giữa Young Generation và Old Generation.
2. Bảng cần có các tiêu chí sau:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của GC
3. Sau bảng so sánh, hãy vẽ thêm một sơ đồ ASCII đơn giản để mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new cho đến khi được thăng cấp sang Old Generation.
4. Trình bày ngắn gọn, dễ học, dùng ngôn ngữ phù hợp với người mới học Java.

Tài liệu đầu vào:
Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC, đối tượng sẽ được thăng cấp sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC hoặc Full GC sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng.
```

---

## 2. Phản hồi từ AI sau khi chạy thử Prompt tối ưu

````markdown
# Tóm tắt cơ chế Garbage Collection trong Java

Garbage Collection (GC) trong Java là cơ chế tự động dọn dẹp các đối tượng không còn được sử dụng trong bộ nhớ Heap. Heap được chia thành hai vùng chính là Young Generation và Old Generation.

## Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
|---|---|---|
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không chia nhỏ rõ như Young Generation trong đoạn tài liệu |
| Loại đối tượng lưu trữ | Đối tượng mới được tạo và các đối tượng còn sống sau vài lần Minor GC | Đối tượng sống lâu, đã vượt qua nhiều lần Minor GC |
| Điều kiện kích hoạt GC | Khi Eden Space đầy, Minor GC được kích hoạt | Khi Old Generation đầy, Major GC hoặc Full GC được kích hoạt |
| Tốc độ thực thi của GC | Nhanh hơn vì chỉ xử lý vùng Young Generation | Chậm hơn vì phải duyệt vùng nhớ lớn hơn, có thể gây Stop-the-world |

## Sơ đồ ASCII đường đi của đối tượng

```text
Đối tượng được tạo bằng new
            |
            v
      Eden Space
            |
            | Eden đầy -> Minor GC
            v
  Survivor Space S0 / S1
            |
            | Sống sót qua nhiều lần Minor GC
            v
      Old Generation
            |
            | Old Generation đầy
            v
   Major GC / Full GC
````

## Kết luận ngắn gọn

* Đối tượng mới thường được tạo trong Eden Space.
* Khi Eden đầy, Minor GC sẽ chạy để dọn rác.
* Đối tượng còn sống được chuyển sang Survivor Space.
* Nếu đối tượng sống đủ lâu, nó sẽ được chuyển sang Old Generation.
* Full GC thường chậm hơn Minor GC và có thể làm tạm dừng toàn bộ ứng dụng.

```
```

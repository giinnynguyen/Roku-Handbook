# 1. Về Roku
Là 1 thiết bị set-top box để stream OTT video ra màn hình TV, phát triển bởi công ty Roku.  (_sex-top box là 1 thiết bị để biến TV thường thành Smart TV_) <br>
Roku chạy hệ điều hành Roku (Roku OS), những app chạy trên thiết bị này gọi là Roku channel.

_Chú thích: OTT là viết tắt của Over-The-Top, dùng để chỉ các dịch vụ cung cấp nội dung (video, âm thanh, tin nhắn, gọi điện) trực tiếp qua kết nối Internet, thay vì thông qua các hạ tầng truyền thống như truyền hình cáp, vệ tinh hay mạng viễn thông cellular.<br>
OTT Video: phổ biến có Netflix, Disney+, YouTube, Amazon Prime Video, Apple TV+_

![CTV: Connected TV](https://im8lr.wordpress.com/wp-content/uploads/2026/09/8e123440-7a73-45e1-b7b5-b6ac14f96279-16572-00000bb9c1875985_file.jpg)

Roku có design UI 10-foot (gọi tắt là 10ft device): chuẩn design thường hiển thị ở màn hình TV.<br>
10ft UI có text hiển thị lớn, sử dụng remote để navigation, và 1 concept quan trọng là focus. <br>
_(Bạn navigate tới UI nào thì component đó có focus, bạn click OK ở remote để chọn nó. Button thường được gọi là CTA - Call To Action)._

Roku-OS là 1 hệ điều hành base trên Linux với tuỳ chỉnh dành riêng cho mục đích cho streamming. Roku-OS viết bằng C++. Mỗi channel trong Roku-OS được chạy ở Brightscript virtual machine, là sandbox nên khi 1 app bị lỗi thì sẽ ko crash cả hệ thống. Brightscript virtual machine là runtime engine tương tự Javascript engine nhưng mà Brightscript engine thì nó dùng UI framework riêng của nó là Scenegraph và Brightscript.

Khi develop một Roku channel, bạn dùng programming language là BrightScript và Scenegraph. Hai công cụ này hoạt động tương tự giống như HTML và JS ở web vậy. Scenegraph đóng vai trò render UI, Brightscript đóng vai trò xử lý business logic, animation, fetch data, model, parser,…

Khi code app Roku xong, bạn deploy app của bạn lên Roku channel store. Bạn sẽ cần tuân thủ các quy định kiểm duyệt của Roku, gọi là Roku Certification.<br>
Sau khi publish app, bạn sẽ có được 1 đường link channel của bạn. Bạn chỉ cần đăng nhập tài khoản Roku (tài khoản đã liên kết với thiết bị Roku của bạn), truy cập đường link này và nhấn Add Channel. Ngay lập tức, ứng dụng sẽ tự động được đồng bộ và xuất hiện trên thiết bị Roku của bạn.

# 2. Các thiết bị cần có để dev Roku:
Một laptop (mac hoặc window đều được)<br>
Một con Roku + remote + tai nghe (khi mua sẽ kèm trong box)
![Roku](https://im8lr.wordpress.com/wp-content/uploads/2026/09/fc9ed424-73f9-47da-a2e1-ea8b818a1772-16572-00000bb828882496_file.jpg)

Một cáp HDMI
![HDMI](https://im8lr.wordpress.com/wp-content/uploads/2026/09/8d6797ab-7f4d-4b85-a1d4-20dde8f6f168-16572-00000bb8479865c2_file.jpg)

Một HDMI Video capture
![Capture](https://im8lr.wordpress.com/wp-content/uploads/2026/09/bc84d62f-4ea2-42e6-aa0d-744120bc5570-16572-00000bb8699199a7_file.jpg)

_(Optional) Một màn hình rời (khi code dùng 2 màn hình sẽ thoải mái hơn nhiều. Một màn hình code, một màn hình hiển thị màn hình Roku).<br>
Note: Roku hiện có 3 cấu hình từ cao tới thấp: Roku Ultra, Roku Express, Roku low-end. Giá tiền cũng sẽ khác nhau, có thể đặt mua qua trang chủ của Roku.<br>
Nếu không có device thì cũng có thể dùng simulator (VD: brs-desktop simulator), nhưng khi cần test để pass cert thì vẫn cần có device thật._

# 3. Setup sideloading:
Bình thường muốn load app lên Roku device thì phải pass Roku cert và publish lên channel store. Sideloading sẽ cho phép upload dev channel lên Roku để testing trong quá trình phát triển.<br>

Step by step:<br>
1. Bạn cắm dây nguồn cho Roku -> expect là Roku sáng đèn như này<br>
![1](https://im8lr.wordpress.com/wp-content/uploads/2026/09/img_0373.jpg?w=1440)

2. Cắm dây hdmi vào cổng roku, đầu còn lại gắn vào hdmi video capture, cắm capture vào usb port ở laptop<br>
![2](https://im8lr.wordpress.com/wp-content/uploads/2026/09/img_0374.jpg?w=1440)

3. Bật camera laptop:<br>
![3](https://im8lr.wordpress.com/wp-content/uploads/2026/09/img_0375.jpg?w=1440)

Với laptop window, bạn sẽ thấy biểu tượng để switch qua video capture ở góc trên bên phải. Sau khi chuyển qua video capture và thấy hiện màn hình Roku thì tức là bạn đã connect thành công.<br>

Đối với Mac thì camera của Mac khi bật capture video thì nó sẽ bị ngược, do đó nếu dùng Mac thì cần tải OBS để stream. https://obsproject.com/<br>

4. Để bật sideload bạn cần bật developer mode và follow steps ở đây: https://developer.roku.com/dev/docs/first-steps<br>

Lưu ý quan trọng: Máy tính của bạn và network của Roku phải kết nối cùng 1 mạng thì mới sideload được.<br>


Hướng dẫn ở link của trang chủ Roku sẽ deploy file zip lên IP address của Roku.<br>
(Mình sẽ hướng dẫn deploy Roku bằng nodejs ở bài sau).<br>

# 4. Port:

Hai port quan trọng trong quá trình phát triển là 8085 và 8086.<br>
+ Port 8085 (telnet) — BrightScript debug console. Runtime errors, print output, and stack traces appear here. Keep a telnet session open whenever you sideload.
+ Port 8060 (HTTP, ECP) — External Control Protocol. Send keypresses, query device info, and launch channels programmatically. Useful for automation and integration testing.

# 5. Tools:
+ IDE: Có thể dùng visual code hoặc Cursor.<br>
Cài Brightscript extension: https://marketplace.visualstudio.com/items?itemName=RokuCommunity.brightscript

+ Roku dev tool: https://devtools.web.roku.com/<br>
Một số tool mình hay dùng:<br>
Roku remote tool: để nhập text từ bàn phím laptop thay vì nhập text từ remote<br>
RALE: để inspect và chỉnh sửa UI mà không cần phải build lại app, giống Developer Tools inspect của html<br>
Resource Monitor: để check performance, Rendezvous

+ Violetbug: https://appimage.github.io/violetbug/<br>
Thay vì dùng debug console của cursor, dùng debug qua port 8085 ở violetbug cho giao diện đồ hoạ trực quan hơn

+ Charles proxy: https://www.charlesproxy.com/<br>
Inspect api data, mock data, block api, simulate slow network.

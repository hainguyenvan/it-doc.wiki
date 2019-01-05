## Top 10 mẫu thiết kế hệ thống
* 1/ Layered pattern
* 2/ Client-server pattern
* 3/ Master-slave pattern
* 4/ Pipe-filter pattern
* 5/ Broker pattern
* 6/ Peer-to-peer pattern
* 7/ Event-bus pattern
* 8/ Model-view-controller pattern
* 9/ Blackboard pattern
* 10/ Interpreter pattern

## 1/ Layered pattern
* Mấu thiết kế này dùng để giải quyết cho một nhóm các task, các level là độc lập nhau và giữa các tầng thì cung cấp các service để có thể giao tiếp với các tần higher layer.
* Mẫu pattern này có 4 tầng phổ biển
  * **Presentation layer** (also known as **UI layer**)
  * **Application layer** (also known as **service layer**)
  * **Business logic layer** (also known as **domain layer**)
  * **Data access layer** (also known as **persistence layer**)
* Usage
  * Thường được dùng trong các hệ thống desktop
  * Thường dùng trong các ứng dụng web thương mại điện tử

## 2/ Client-server pattern
* Mẫu thiết kế này gồm 2 thành phần chính là một server và nhiều clients, clients sẽ gửi các yêu cầu đến server và server sẽ xử lý các yêu cầu đó
* Usage
  * Được sử dụng nhiều trong các ứng dụng email, document sharing and banking

## 3/ Master-slave pattern
* Mẫu thiết kế này gồm 2 thành phần là: master và slaves. Thành phần master là thành phần phân tán và nó làm việc với các slave components và kết quả sẽ trả về cho một slave
* Usage
  * Được sử dụng nhiều trong database replication, master database đóng vai trò cao nhất, và các slave sẽ đồng bộ nó.

## 4/ Pipe-filter pattern
* Mẫu thiết kế  này sử dụng cho qúa trình stream data. Có thể hiểu mẫu thiết kế này như một đường ống và dữ liệu sẽ đi qua các bộ filter
* Usage
  * Compilers: Là thành phần sẽ filter, parsing, semantic analysis, and sinh ra code
  * Dữ liệu sẽ đi qua các bộ filter

## 5/ Broker pattern
* Mẫu thiết kế  này sử  dụng để tách các thành phần của hệ thống, các thành phần của hệ thống tương tác với nhau qua các services dẫn đường

## Tham khảo
* https://towardsdatascience.com/10-common-software-architectural-patterns-in-a-nutshell-a0b47a1e9013
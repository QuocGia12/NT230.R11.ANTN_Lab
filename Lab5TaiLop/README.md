# Lab 5

## Thông tin nhóm 
| Họ và Tên | MSSV | 
| -------- | -------- | 
| Nguyễn Văn Quốc Gia    | 24520415    |
| Trịnh Quang Minh    | 24521089    |

## C1. Mô tả kỹ thuật Direct Syscall 
### 1. Mô tả cách một lời gọi hàm API thông thường từ user-mode đi xuống kernel-mode. Vai trò của `kernel32.dll`, `ntdll.dll` là gì trong quá trình này?
Luồng thực thi cách hàm API thông thường từ user-mode đi xuống kernel-mode như sau: 
Application -> `Kernel32.dll` -> `Ntdll.dll` -> `Kernel`

Tức: 
- Application gọi hàm Win32 API trong `kernel32.dll`
- Hàm Win32 API trong `kernel32.dll` sẽ gọi hàm Native API trong `ntdll.dll`
- Hàm Native API trong `ntdll.dll` sẽ thực hiện gọi Syscall đến kernel 

Ta cần hiểu về Win32 API(các hàm trong `kernel32.dll`) và Native API(các hàmm trong `ntdll.dll`)
- Win32 API cung cấp abstraction thân thiện hơn cho ứng dụng, thực hiện một số công việc như sau: 
    - Kiểm tra và xử lý tham số đầu vào
    - Chuẩn hóa các giá trị được truyền vào 
    - Thực hiện logic ở User Mode nếu cần 
    - Gọi Native API để yêu cầu Kernel thực hiện công việc.
- Native API cung cấp giao diện gần với Kernel hơn: trực tiếp chạy Syscall đến Kernel:
    - Truyền SSN(System service number) vào EAX
    - Chạy lệnh `syscall`, thực hiện gọi đến system service tương ứng 

Từ đó, vai trò của `kernel32.dll` và `ntdll.dll` như sau: 
- `kernel32.dll`: cung cấp các hàm Win32 API: abstraction thân thiện hơn cho ứng dụng, xử lý tham số và gọi Native API trong `ntdll.dll`
- `ntdll.dll`: cung cấp giao diện gần với kernel hơn, nơi trực tiếp chạy Syscall đến Kernel 



### 2. Direct Syscall thay đổi luồng thực thi này như thế nào? Mục đích chính của việc thay đổi này là gì?
Direct Syscall: **Application thực hiện gọi syscall trực tiếp đến kernel mà không sử dụng các hàm Native API trong `ntdll.dll`**

Từ đó luồng thực thi thay đổi như sau: 
Application ->(các hàm API custom nếu có, nhưng không gọi Native API) -> Kernel 

**Mục đích chính của việc thay đổi này là `bypass User-mode API Hooking`**

Thông thường các chương trình phân tích động malware thường dùng phương pháp hook các Native API để phân tích các hàm Native API mà Malware sử dụng cũng như là các tham số gửi vào các hàm Native API này: 
- Giám sát những API mà malware gọi.
- Thu thập các tham số được truyền vào API.
- Phân tích hành vi của malware dựa trên những API được gọi và các tham số tương ứng. 

→ nếu như Malware thực hiện Direct Syscall(không gọi Native API mà thực hiện chạy syscall trực tiếp đến kernel), các hook API ở Native API sẽ không còn được kích hoạt, từ đó làm phân tích sai hoặc không phân tích được hoạt động của Malware 
 



### 3. Tại sao việc lấy Syscall Number (SSN) một cách động lại quan trọng? Có những phương pháp nào để làm điều đó?
#### a. Tại sao việc lấy Syscall Number (SSN) một cách động lại quan trọng?
Có một điều cần lưu ý là SSN(system service number) không phải một giá trị cố định được đảm bảo giữa các phiên bản Windows, tức cùng một system service nhưng khi với hai phiên bản Windows khác nhau có thể có SSN tương ứng khác nhau 

Từ đó nếu ghi cứng SSN vào trong Malware thì Malware đó có thể chỉ hoạt động đúng(gọi đúng system service) với một số phiên bản Windows thôi, các windows version có SSN table khác sẽ không hoạt động đúng(không gọi đúng system service mong muốn)

Vì thế cần dùng SSN động, tức SSN này được tạo khi chạy chương trình, có thể thay đổi tùy theo window version mà nó chạy 

→ từ đó thì SSN khi chạy chương trình sẽ luôn đúng với System service mà mình mong muốn gọi dù chạy ở bất kì window version nào, giúp malware luôn hoạt động đúng dù chạy ở bất kì window version nào 

Những phương pháp để có thể tạo SSN động(thay đổi thành giá trị đúng với window version trên target): 
#### b. Những phương pháp để tạo SSN động 
##### Phương pháp 1: Runtime NTDLL Stub Parsing
Ý tưởng: Đọc nội dung syscall stub của Native API trong `ntdll.dll`, sau đó trích xuất SSN từ instruction tương ứng.

Ưu điểm:
- Lấy SSN trực tiếp từ môi trường hiện tại.
- Không cần hardcode bảng SSN.
- Không cần biết trước Windows build.

Nhược điểm:
- Nếu EDR hook hoặc sửa đổi syscall stub, việc phân tích có thể thất bại.
- Stub có thể khác nhau giữa các phiên bản hoặc kiến trúc Windows.
##### Phương pháp 2: dùng các hàm API để xác định Windows Version trên target rồi sử dụng SSN tương ứng với Windows Version đó 
Windows cung cấp một số hàm API để xác định Windows Version như `RtlGetVersion()` hay `GetVersionEx()`, từ đó chương trình có thể xác định được Windows Version trên target và thay đổi SSN tương ứng với Windows Version đó 

Ưu điểm:
- Không cần phân tích syscall stub.
- Cách triển khai tương đối đơn giản.

Nhược điểm:
- Phải duy trì bảng SSN.
- Có thể lỗi thời sau các bản cập nhật Windows.
- Không đảm bảo chính xác nếu môi trường không khớp với bảng dữ liệu.

### 4. Hãy phác thảo sơ đồ khối minh họa sự khác biệt giữa lời gọi API chuẩn và Direct Syscall.

Như đã phân tích ở câu 1 và 2 thì luồng thực thi giữa gọi API chuẩn và Direct Syscall như sau: 

- **Gọi API chuẩn:** 
    ```
    Application
        → Kernel32.dll / KernelBase.dll
        → ntdll.dll (Native API / Syscall Stub)
        → SYSCALL
        → Windows Kernel (System Call Dispatcher)
        → Kernel Components
    ```
- **Direct Syscall:**

    ```
    Application
        → Custom Syscall Stub (Load SSN, Prepare Arguments)
        → SYSCALL
        → Windows Kernel (System Call Dispatcher)
        → Kernel Components
    ```

Khác biệt: 
- Gọi API chuẩn: gọi native API để thực hiện gọi syscall đến kernel 
- Direct Syscall: gọi syscall trực tiếp đến kernel(không thông qua native API)
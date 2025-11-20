# THIẾT KẾ HỆ THỐNG WORKER PHÂN TÁN (MASTER PLAN)

**Phiên bản:** 1.0 (JSON Prototype) -> Ready for 2.0 (CBOR Future)

Bản tài liệu này mô tả kiến trúc và thiết kế chi tiết cho một hệ thống worker phân tán, 
sử dụng Laravel làm trung tâm điều khiển, 
Redis làm Message Broker, và các ứng dụng client (PC Worker) 
để thực thi các tác vụ trên một farm thiết bị Android.
Nghĩa là biến các thiết bị chúng ta sẵn có thành "checker". 
Server chỉ làm nhiệm vụ quan sát và tổng hợp kết quả

### TL;DR - Dài quá k muốn đọc ?


Lộ trình triển khai (Revised)

1.  **Phase 1: Core Foundation (Hôm nay)**
    *   Setup Redis & Laravel Queue Config.
    *   Viết `JsonSerializer` interface trên Laravel.
    *   Viết Worker C# cơ bản: Connect Redis -> Pull JSON -> Log ra màn hình.

2.  **Phase 2: Business Logic Integration**
    *   Laravel: Làm form submit job đơn giản.
    *   C#: Nhúng code `CheckLiveDead.cs` vào Worker. Map dữ liệu từ JSON vào function `Run`.
    *   C#: Viết logic gọi API báo cáo kết quả.

#### Xong 2 cái này là ta có thể có cái checker để chạy đc rồi


3.  **Phase 3: Management & Scaling**
    *   Laravel: Xây dựng Dashboard (Active workers, Queue size).
    *   C#: Code logic Heartbeat & Multi-threading (quản lý Device Pool).

4.  **Phase 4: Optimization (Future)**
    *   Viết `CborSerializer` (PHP) và `CborDeserializer` (C#).
    *   Switch config.
    *   Tính năng ETA trên Dashboard.


---



### Mục lục
1.  **Tổng quan hệ thống**
    *   Mục tiêu
    *   Các thành phần chính
2.  **Sơ đồ kiến trúc**
    *   Sơ đồ kiến trúc tổng thể
    *   Luồng dữ liệu chính
3.  **Thiết kế chi tiết các thành phần**
    *   3.1. Laravel Server (Backend)
    *   3.2. Message Broker (Redis)
    *   3.3. PC Worker Agent (Client)
4.  **Hợp đồng dữ liệu (Data Contracts - JSON Schema)**
    *   4.1. Job Payload (Laravel → Worker)
    *   4.2. Result Payload (Worker → Laravel)
5.  **Bảo mật kết nối**
    *   Vấn đề
    *   Giải pháp
6.  **Lộ trình triển khai**
    *   Giai đoạn 1: Chuẩn bị Backend
    *   Giai đoạn 2: Xây dựng Worker cơ bản
    *   Giai đoạn 3: Tích hợp toàn diện
    *   Giai đoạn 4: Hoàn thiện và giám sát


---

### 1. Tổng quan chiến lược
*   **Giao thức dữ liệu:** JSON (Giai đoạn 1).
*   **Kiến trúc:** Producer-Consumer qua Redis Queue.
*   **Mô hình quản lý:** Centralized Control (Laravel) - Distributed Execution (PC Workers).

#### Mục tiêu
Xây dựng một hệ thống **"Fire and Forget"** mạnh mẽ, cho phép điều phối các tác vụ (Jobs) từ một giao diện web trung tâm (Laravel) đến một mạng lưới các máy tính (PC Workers). Mỗi PC Worker sẽ điều khiển một nhóm thiết bị Android để thực thi các tác vụ này một cách tự động, song song và báo cáo kết quả về lại server.

#### Các thành phần chính
*   **Laravel Server:** Đóng vai trò là "bộ não". Cung cấp API, giao diện người dùng để tạo và quản lý Jobs, theo dõi trạng thái Workers, và lưu trữ kết quả.
*   **Redis (Message Broker):** Đóng vai trò "bưu điện trung tâm". Là nơi trung gian, lưu trữ các hàng đợi (queues) chứa Jobs, đảm bảo giao tiếp bất đồng bộ và đáng tin cậy giữa Server và Workers.
*   **PC Worker Agent (Client):** Đóng vai trò "công nhân". Là một ứng dụng (C#/Python) chạy trên máy tính của nhân viên, có nhiệm vụ kết nối tới Redis để nhận việc, điều khiển các thiết bị Android qua ADB để thực thi, và báo cáo kết quả.
*   **Android Device Farm:** Là "công cụ", các thiết bị cuối cùng thực hiện các hành động do PC Worker ra lệnh.

---

### 2. Sơ đồ kiến trúc

#### Sơ đồ kiến trúc tổng thể

```mermaid
graph TD
    subgraph "Người dùng & Quản trị viên"
        A[User/Admin]
    end

    subgraph "Hệ thống Trung tâm (Data Center / Cloud)"
        B(Laravel Server)
        C(Database - MySQL/PostgreSQL)
        D(Redis - Message Broker)

        B -- 1. Ghi/Đọc DB --> C
        B -- 2. Đẩy Job (LPUSH) --> D
    end

    subgraph "Môi trường Nhân viên (Remote)"
        E[PC Worker Agent]
        F{{Android Device Farm}}

        E -- 3. Nhận Job (BLPOP) --> D
        E -- 4. Gửi Heartbeat/Báo cáo (API) --> B
        E -- 5. Điều khiển (ADB) --> F
    end

    A -- Tương tác Web --> B

    linkStyle 2 stroke:#ff7f0e,stroke-width:2px;
    linkStyle 3 stroke:#ff7f0e,stroke-width:2px;
    linkStyle 4 stroke:#2ca02c,stroke-width:2px;
```

Tôn chỉ để triển khai:  **"Make it work, then make it better"**. Bắt đầu với những gì ta đã có sẵn (device, paste helper, CERM) giúp scaffold nhanh, nhìn thấy dữ liệu chạy thông suốt, và khi hệ thống đã ổn định (stable), việc tối ưu hiệu năng bằng các công nghệ tối ưu là nước đi của "kẻ thắng cuộc".


---

### 2. Kiến trúc & Luồng dữ liệu



### 3. Chi tiết Web Interface & Dashboard

Phần này mở rộng chi tiết về giao diện quản lý trên Laravel.

#### 3.1. Job Submission Interface (Đầu vào)
*   **Mục tiêu:** Cho phép AE vận hành đẩy số lượng lớn jobs vào hệ thống.
*   **Tính năng:**
    *   **Form Nhập liệu:** Textarea để paste danh sách (ví dụ: list thẻ, list account), mỗi dòng 1 item. Hoặc File Upload (.txt, .csv).
    *   **Cấu hình Job:**
        *   Chọn loại Job (Dropdown: `CheckLiveDead`, `Login`, `Farming`...).
        *   Độ ưu tiên (Priority: High/Normal/Low) -> Đẩy vào các queue Redis khác nhau (`q_high`, `q_default`).
    *   **Action:** Nút "Dispatch Workers".
*   **Logic Backend:**
    *   Khi submit, Controller sẽ loop qua từng dòng dữ liệu.
    *   Tạo UUID cho từng dòng -> Tạo Job Record trong DB (Status: `pending`) -> Đẩy vào Redis.
    *   *Lưu ý:* Sử dụng `Redis Pipeline` hoặc `Insert Chunk` vào DB để tối ưu nếu submit hàng nghìn dòng một lúc.

#### 3.2. Admin Monitoring Dashboard (Giám sát)
Đây là trung tâm chỉ huy. Cần các widget sau:

**A. Khu vực trạng thái tài nguyên (Resource Monitor)**
*   **Active Workers:** Số lượng PC đang kết nối (`status = online` trong bảng `workers`).
*   **Total Thread Capacity:** Tổng số devices sẵn sàng (Sum `total_devices` của các online workers).
*   **Real-time Concurrency:** Số devices đang bận (`busy`).
    *   *Biểu đồ:* Gauge Chart (Đồng hồ đo) hiển thị % công suất đang dùng (Ví dụ: 80/100 devices đang chạy).

**B. Khu vực hàng đợi (Backlog Monitor)**
*   **Pending Jobs:** Số lượng job đang nằm trong Redis (Dùng lệnh `LLEN`).
*   **Processing Jobs:** Số lượng job đã được lấy ra nhưng chưa báo cáo kết quả (Query DB `status = processing`).
*   **Completed/Failed (Today):** Thống kê hiệu quả trong ngày.

**C. Bảng điều khiển Worker (Worker List)**
*   Danh sách chi tiết từng PC Worker:
    *   Tên máy (`DESKTOP-ABC`).
    *   IP (nếu cần).
    *   Last Heartbeat (ví dụ: "20s ago" - Nếu quá 60s chuyển màu đỏ cảnh báo).
    *   Performance (Số job đã làm xong trong phiên này).
    *   **Action:** Nút `Remote Stop` (Gửi lệnh đặc biệt vào queue riêng của worker đó để buộc dừng).

#### 3.3. Future Enhance: ETA Calculation (Dự báo)
*   **Công thức:**
    $$ETA = \frac{\text{Current Queue Size}}{\text{Average Throughput (Jobs/minute)}}$$
*   **Cách tính:**
    1.  Lấy số job hoàn thành trong 10 phút gần nhất từ DB.
    2.  Chia cho 10 để ra tốc độ trung bình/phút.
    3.  Lấy `LLEN` (độ dài hàng đợi) chia cho tốc độ này.
    4.  Hiển thị: "Dự kiến xong sau: 1 giờ 30 phút".

---



### Chi tiết: Datatransfer contracts

**"Hợp đồng dữ liệu" JSON giữa Laravel và Client**

Để Laravel (PHP) và Client (C#, Python, Go...) có thể nói chuyện với nhau mà không cần biết về cấu trúc nội bộ của nhau, chúng ta sử dụng một "hợp đồng" (contract) chung. Ngôn ngữ của hợp đồng này là **JSON**.

#### 2.1. Hợp đồng khi Laravel gửi Job cho Client

Đây là cấu trúc JSON mà Laravel sẽ tạo ra và đẩy vào Redis.

```json
{
  "job_id": "uuid-cua-job-do-laravel-tao-ra",
  "job_type": "CheckLiveDead",
  "created_at": "2025-11-20T10:00:00Z",
  "payload": {
    "card_num": "4111222233334444",
    "card_month": "12",
    "card_year": "25",
    "card_cvv": "123"
  }
}
```

*   **`job_id` (string):** **BẮT BUỘC**. UUID do Laravel sinh ra để định danh duy nhất cho job này. Worker sẽ gửi lại ID này khi báo cáo kết quả.
*   **`job_type` (string):** **BẮT BUỘC**. Cho Worker biết phải chạy logic nào. Ví dụ: "CheckLiveDead", "CreateAccount"...
*   **`created_at` (string):** Thời điểm job được tạo.
*   **`payload` (object):** Một object chứa toàn bộ dữ liệu cần thiết để thực thi job. Cấu trúc bên trong `payload` sẽ thay đổi tùy theo `job_type`.

#### 2.2. Hợp đồng khi Client báo cáo kết quả về Laravel

Đây là cấu trúc JSON mà Client sẽ gửi đến API của Laravel khi một job hoàn thành.

**Endpoint:** `POST /api/jobs/report`

**Payload gửi đi:**
```json
{
  "job_id": "uuid-cua-job-do-laravel-tao-ra",
  "worker_id": "DESKTOP-ABC-NHANVIENA",
  "status": "success", // success, failed
  "completed_at": "2025-11-20T10:05:00Z",
  "result_data": {
    "outcome": "LIVE",
    "message": "Card is live.",
    "live_count": 1,
    "dead_count": 0
  }
}
```

*   **`job_id` (string):** **BẮT BUỘC**. Chính là `job_id` đã nhận được.
*   **`worker_id` (string):** Để biết ai đã hoàn thành công việc.
*   **`status` (string):** Trạng thái cuối cùng của job.
*   **`completed_at` (string):** Thời điểm job hoàn thành.
*   **`result_data` (object):** Một object chứa kết quả trả về. Cấu trúc này cũng có thể thay đổi tùy job.


#### Luồng dữ liệu chính

1.  **Tạo Job:** Người dùng tạo một Job thông qua giao diện web trên **Laravel Server**. Server lưu thông tin job vào **Database** và đẩy một payload JSON chứa thông tin job vào một hàng đợi (List) trong **Redis**.
2.  **Nhận Job:** **PC Worker Agent** đang trong trạng thái chờ bằng lệnh `BLPOP`. Ngay khi có job mới, Redis sẽ giao nó cho Worker.
3.  **Thực thi:** Worker phân tích payload, xác định công việc cần làm và sử dụng ADB để ra lệnh cho một thiết bị Android rảnh trong **Device Farm** để thực thi.
4.  **Báo cáo:** Sau khi hoàn thành, Worker gửi kết quả về **Laravel Server** thông qua một API. Server cập nhật trạng thái job trong **Database**.
5.  **Giám sát:** Worker định kỳ gửi "nhịp tim" (heartbeat) đến API của Server để báo cáo trạng thái (online, số device rảnh...).


### Chi tiết: Quản lý vòng đời Worker (Attach/Detach & Consume)

Đây là cơ chế để Server Laravel biết được "ai đang trực", "ai rảnh", và "ai đã nghỉ". Chúng ta sẽ quản lý trạng thái này thông qua sự kết hợp giữa **API** và một **bảng `workers` trong database**.

**Bảng `workers` trong database Laravel sẽ có cấu trúc:**

*   `id` (PK)
*   `worker_id` (string, unique): Một định danh duy nhất cho mỗi PC Worker, ví dụ: `HOSTNAME-USERNAME` (tên máy + tên user).
*   `status` (string): Trạng thái hiện tại (`online`, `offline`, `draining`).
*   `total_devices` (integer): Tổng số device đang kết nối với Worker này.
*   `available_devices` (integer): Số device đang rảnh.
*   `last_heartbeat_at` (timestamp): Lần cuối cùng Worker gửi tín hiệu "nhịp tim".
*   `created_at`, `updated_at`.

**Vòng đời hoạt động sẽ như sau:**

1.  **Attach (Đăng ký khi khởi động):**
    *   Khi ứng dụng C#/Python trên PC nhân viên được khởi động, việc đầu tiên nó làm là gọi đến một API trên server.
    *   **Endpoint:** `POST /api/workers/register`
    *   **Payload gửi đi:** `{ "worker_id": "DESKTOP-ABC-NHANVIENA", "total_devices": 50 }`
    *   **Logic phía Laravel:** Nhận request, tìm `worker_id` trong bảng `workers`.
        *   Nếu chưa có: Tạo một record mới với `status='online'`, `total_devices=50`, `available_devices=50`, `last_heartbeat_at` = now().
        *   Nếu đã có (trường hợp bị crash trước đó): Cập nhật lại record với thông tin mới.
    *   **Kết quả:** Server giờ đã biết "À, có một Worker mới tên là DESKTOP-ABC-NHANVIENA đang online với 50 thiết bị."

2.  **Heartbeat (Báo cáo trạng thái định kỳ):**
    *   Sau khi đăng ký thành công, Worker sẽ khởi chạy một luồng nền (background thread/task) riêng biệt, cứ mỗi 1 phút lại gọi API một lần.
    *   **Endpoint:** `POST /api/workers/heartbeat`
    *   **Payload gửi đi:** `{ "worker_id": "DESKTOP-ABC-NHANVIENA", "available_devices": 15 }` (số device rảnh tại thời điểm đó).
    *   **Logic phía Laravel:** Tìm Worker, cập nhật `available_devices` và `last_heartbeat_at` = now().
    *   **Mục đích:** Giúp server biết Worker vẫn còn sống và năng lực xử lý hiện tại là bao nhiêu. Đây là dữ liệu VÀNG để bạn làm dashboard theo dõi.

3.  **Consume (Bắt đầu làm việc):**
    *   **Song song** với việc gửi Heartbeat, các luồng chính của Worker sẽ kết nối tới Redis và bắt đầu vòng lặp `BLPOP` để nhận jobs. Việc này hoàn toàn độc lập với API. API chỉ để báo cáo trạng thái.

4.  **Detach (Chủ động ngắt kết nối):**
    *   Khi nhân viên đóng ứng dụng Worker một cách bình thường (nhấn nút Exit), ứng dụng sẽ thực hiện một hành động cuối cùng trước khi tắt hẳn.
    *   **Endpoint:** `POST /api/workers/detach`
    *   **Payload gửi đi:** `{ "worker_id": "DESKTOP-ABC-NHANVIENA" }`
    *   **Logic phía Laravel:** Cập nhật `status` của Worker thành `offline`.
    *   **Mục đích:** Đây là một "cái bắt tay" lịch sự, giúp dashboard của bạn cập nhật trạng thái ngay lập tức.

5.  **Phát hiện Crash (Bị động ngắt kết nối):**
    *   Nếu máy nhân viên bị sập nguồn, mất mạng... họ sẽ không thể gọi API `detach`.
    *   **Logic phía Laravel:** Bạn tạo một **Scheduled Task** (`php artisan schedule:run`) chạy mỗi 5 phút. Task này sẽ query bảng `workers`: "Tìm tất cả các worker có `status = 'online'` và `last_heartbeat_at` cách đây hơn 3 phút".
    *   Với mỗi worker tìm thấy, Task sẽ tự động cập nhật `status` của nó thành `offline`.
    *   **Mục đích:** Tự động dọn dẹp các Worker "chết" mà không được báo trước.

---


### 3. Thiết kế chi tiết các thành phần

#### 3.1. Laravel Server (Backend)

*   **Vai trò:** Cung cấp API, điều phối Jobs, làm giao diện quản lý.
*   **Cấu trúc Database:**
    *   **Bảng `jobs`:**
        *   `id` (uuid, PK)
        *   `type` (string, e.g., 'CheckLiveDead')
        *   `status` (string, e.g., 'pending', 'processing', 'completed', 'failed')
        *   `payload` (json): Dữ liệu gốc khi tạo job.
        *   `result` (json, nullable): Kết quả khi worker báo cáo về.
        *   `worker_id` (string, nullable, FK): ID của worker đã xử lý job này.
        *   `created_at`, `processing_at`, `completed_at`.
    *   **Bảng `workers`:**
        *   `id` (PK)
        *   `worker_id` (string, unique): Định danh duy nhất của PC Worker (e.g., `HOSTNAME-USERNAME`).
        *   `status` (string): `online`, `offline`.
        *   `total_devices` (integer)
        *   `available_devices` (integer)
        *   `last_heartbeat_at` (timestamp)
        *   `created_at`, `updated_at`.
*   **API Endpoints:**
    *   `POST /api/workers/register`: Worker gọi khi khởi động.
    *   `POST /api/workers/heartbeat`: Worker gọi định kỳ.
    *   `POST /api/workers/detach`: Worker gọi khi tắt một cách bình thường.
    *   `POST /api/jobs/report`: Worker gọi khi hoàn thành một job.
*   **Job Dispatching (PHP Code Snippet):**
    ```php
    use Illuminate\Support\Facades\Queue;
    use Illuminate\Support\Str;

    // Trong Controller hoặc Service
    public function createNewJob(array $cardData)
    {
        $jobId = (string) Str::uuid();
        $payload = [
            'job_id'      => $jobId,
            'job_type'    => 'CheckLiveDead',
            'created_at'  => now()->toIso8601String(),
            'payload'     => [
                'card_num'   => $cardData['number'],
                'card_month' => $cardData['month'],
                // ...
            ]
        ];

        // Lưu vào DB
        DB::table('jobs')->insert([
            'id' => $jobId,
            'type' => 'CheckLiveDead',
            'status' => 'pending',
            'payload' => json_encode($payload['payload']),
            'created_at' => now()
        ]);

        // Đẩy vào Redis queue tên là 'q_jobs_default'
        Queue::connection('redis')->pushRaw(json_encode($payload), 'q_jobs_default');
    }
    ```
*   **Scheduled Task:**
    *   Một Artisan Command `workers:cleanup` chạy mỗi 5 phút để kiểm tra `last_heartbeat_at` và đánh dấu các worker bị ngắt kết nối là `offline`.

#### 3.2. Message Broker (Redis)

*   **Vai trò:** Trung gian giao tiếp bất đồng bộ, đáng tin cậy.
*   **Cấu trúc dữ liệu:** Sử dụng cấu trúc **Redis List** để làm hàng đợi.
    *   `q_jobs_default`: Hàng đợi cho các job thông thường.
    *   `q_jobs_priority`: (Tùy chọn) Hàng đợi cho các job ưu tiên cao.
*   **Cơ chế hoạt động:**
    *   **Laravel:** Dùng lệnh `LPUSH` để thêm job vào cuối hàng đợi.
    *   **Worker:** Dùng lệnh `BLPOP` để lấy job từ đầu hàng đợi. Đây là lệnh blocking, hiệu suất cao, sẽ chờ cho đến khi có job mới.

#### 3.3. PC Worker Agent (Client)

*   **Ngôn ngữ:** C# hoặc Python (hoặc bất kỳ ngôn ngữ nào có thư viện Redis client tốt).
*   **Vai trò:** Thực thi công việc.
*   **Luồng hoạt động chính (Sequence Diagram):**

```mermaid
sequenceDiagram
    participant App as PC Worker App
    participant API as Laravel API Server
    participant Redis as Redis Broker
    participant ADB as ADB -> Devices

    App->>API: POST /api/workers/register (Đăng ký)
    API-->>App: 200 OK

    loop Heartbeat (mỗi 60s)
        App->>API: POST /api/workers/heartbeat (Báo cáo trạng thái)
    end

    loop Consume Loop
        App->>Redis: BLPOP q_jobs_default (Chờ job)
        Redis-->>App: Job Payload (JSON)
        App->>ADB: Thực thi các lệnh điều khiển
        ADB-->>App: Kết quả từ device
        App->>API: POST /api/jobs/report (Báo cáo kết quả)
        API-->>App: 200 OK
    end

    Note over App: Khi người dùng tắt ứng dụng...
    App->>API: POST /api/workers/detach (Hủy đăng ký)
```

*   **Quản lý song song (Concurrency):**
    *   Worker cần xác định số lượng device đang kết nối (`N`).
    *   Worker sẽ tạo ra một pool gồm `N` luồng consumer (hoặc `Task` trong C#).
    *   Mỗi consumer chạy vòng lặp `BLPOP` -> Thực thi -> Báo cáo.
    *   Điều này đảm bảo tất cả các device được tận dụng tối đa.
*   **Xử lý lỗi:**
    *   **Job thất bại:** Báo cáo về server với `status: 'failed'` và chi tiết lỗi.
    *   **Mất kết nối Redis/API:** Thực hiện logic retry với cơ chế chờ tăng dần (exponential backoff).

---

### 4. Hợp đồng dữ liệu (Data Contracts - JSON Schema)

Đây là "ngôn ngữ" chung giữa Server và Worker.

#### 4.1. Job Payload (Laravel → Worker)
Gửi vào Redis Queue.

```json
{
  "job_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "job_type": "CheckLiveDead",
  "created_at": "2025-11-20T12:00:00Z",
  "payload": {
    "card_num": "4111222233334444",
    "card_month": "12",
    "card_year": "25",
    "card_cvv": "123"
  }
}
```

#### 4.2. Result Payload (Worker → Laravel)
Gửi đến API `POST /api/jobs/report`.

```json
{
  "job_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "worker_id": "DESKTOP-NHANVIENA",
  "status": "completed",
  "completed_at": "2025-11-20T12:05:30Z",
  "result_data": {
    "outcome": "LIVE",
    "message": "Card is live and added successfully.",
    "error_code": null
  }
}
```

---

### 5. Bảo mật kết nối

#### Vấn đề
Redis server chỉ nên listen trên `127.0.0.1` để đảm bảo an toàn, không thể bị truy cập trực tiếp từ Internet. PC Worker của nhân viên lại ở mạng bên ngoài.

#### Giải pháp

Đã có sẵn trong đầu Zuko :D

---

### 6. Lộ trình triển khai

#### Giai đoạn 1: Chuẩn bị Backend
1.  **Database:** Tạo migrations cho bảng `jobs` và `workers`. << Đã có sẵn trên CERM
2.  **Redis:** Cài đặt và cấu hình Redis. . << Đã có sẵn trên CERM
3.  **Laravel:** Cấu hình `queue.php` để sử dụng Redis. . << Đã có sẵn trên CERM
4.  **API:** Xây dựng các API endpoints cho `register`, `heartbeat`, `detach`, và `report`.
5.  **Job Dispatch:** Xây dựng logic để nhận yêu cầu từ người dùng và đẩy job vào Redis.
6.  **Task Scheduling:** Tạo command `workers:cleanup` và đăng ký vào Kernel.

#### Giai đoạn 2: Xây dựng Worker cơ bản
1.  **Project:** Tạo project C#/Python mới.
2.  **Kết nối:** Thêm thư viện Redis client, viết code kết nối (qua SSH Tunnel).
3.  **Consume:** Viết vòng lặp `BLPOP` để nhận job. Khi nhận được, chỉ `log` ra màn hình.
4.  **Lifecycle:** Tích hợp việc gọi API `register` khi khởi động và `detach` khi tắt.

#### Giai đoạn 3: Tích hợp toàn diện
1.  **Logic:** Tích hợp logic xử lý `CheckLiveDead` vào Worker. << hay của bất cứ gate nào khác - AMZ, Walmart ....
2.  **Báo cáo:** Sau khi xử lý xong, gọi API `report` để gửi kết quả về server.
3.  **Concurrency:** Xây dựng cơ chế quản lý pool thiết bị để xử lý nhiều job song song.
4.  **Heartbeat:** Thêm luồng nền để gửi heartbeat định kỳ.

#### Giai đoạn 4: Hoàn thiện và giám sát
1.  **Error Handling:** Cải thiện xử lý lỗi ở cả client và server. << thực ra là xử lý mấy case captcha nữa :))
2.  **Dashboard:** Xây dựng giao diện trên Laravel để theo dõi trạng thái `workers` (online/offline, số device rảnh), xem danh sách `jobs` và kết quả của chúng.
3.  **Tài liệu hóa:** Viết tài liệu hướng dẫn cài đặt và sử dụng cho nhân viên.


----

#### Dưới đây là phần dành cho tối ưu hoá. Thay đổi cách truyền dữ liệu để tối ưu băng thông và khả năng "gánh"

#### Sơ đồ tương tác hệ thống (System Context)

```mermaid
graph TD
    User[Admin / Operation Team] -->|Submit Jobs / Monitor| WebUI[Laravel Dashboard]
    
    subgraph "Laravel Server"
        WebUI -->|1. Create Job| DB[(MySQL Job History)]
        WebUI -->|2. Push JSON| Serializer[Data Serializer Interface]
        Serializer -->|3. LPUSH| Redis[(Redis Queue)]
    end

    subgraph "Remote Worker Environment"
        WorkerApp[PC Worker App C#]
        WorkerApp -->|4. BLPOP| Redis
        WorkerApp -->|5. Deserialize| Deserializer[Data Serializer Interface]
        
        Deserializer --> Logic[Job Processor]
        Logic -->|6. Control ADB| Devices{{Android Devices}}
        
        Logic -->|7. Report Result| API[Laravel API]
    end

    API -->|8. Update Status| DB
```

---

### 4. Hợp đồng dữ liệu (Contracts) & Adapter Pattern

Để dễ dàng chuyển đổi JSON <-> CBOR sau này, chúng ta sẽ dùng **Interface**.

#### 4.1. Chuẩn bị tại Laravel (Producer)

Tạo một Interface `JobSerializer`.

```php
// 1. Define Interface
interface JobSerializer
{
    public function serialize(array $data): string; // Trả về string (JSON) hoặc binary string (CBOR)
}

// 2. Implement JSON (Dùng cho hiện tại)
class JsonSerializer implements JobSerializer
{
    public function serialize(array $data): string
    {
        return json_encode($data);
    }
}

// 3. Implement CBOR (Dành cho tương lai - Code chờ sẵn)
class CborSerializer implements JobSerializer
{
    public function serialize(array $data): string
    {
        // Logic dùng thư viện CBOR encoder
        return $encoder->encode($data);
    }
}

// 4. Usage in Controller
// Bind trong ServiceContainer của Laravel để đổi 1 chỗ là đổi toàn server
$serializer = app(JobSerializer::class); 
$payload = $serializer->serialize($jobData);
Redis::push($payload);
```

#### 4.2. Chuẩn bị tại C# Worker (Consumer)

Tạo Interface `IJobDeserializer`.

```csharp
// 1. Define Interface
public interface IJobDeserializer
{
    JobPacket Deserialize(dynamic rawData); // rawData là string hoặc byte[]
}

// 2. Implement JSON
public class JsonJobDeserializer : IJobDeserializer
{
    public JobPacket Deserialize(dynamic rawData)
    {
        string json = (string)rawData;
        return JsonSerializer.Deserialize<JobPacket>(json);
    }
}

// 3. Consumer Loop
// Chỉ cần thay đổi instance của deserializer là xong
IJobDeserializer deserializer = new JsonJobDeserializer(); // Sau này đổi thành CborJobDeserializer

while(true) 
{
    var data = redis.BlockingDequeue();
    var job = deserializer.Deserialize(data);
    // ... Process job ...
}
```

---

### 5. Data Contract (JSON - Bản chốt cho Prototype)

**Request (Redis Queue):**

```json
{
  "id": "uuid-v4",
  "type": "CheckLiveDead",
  "timestamp": 1700555555,
  "data": {
    "card_num": "4111222233334444",
    "card_month": "12",
    "card_year": "25",
    "cvv": "100"
  }
}
```

**Response (Report API):**

```json
{
  "job_id": "uuid-v4",
  "worker_id": "PC-01",
  "status": "completed", // or "failed"
  "result": {
    "live": true,
    "msg": "Card added successfully",
    "balance": "N/A" 
  }
}
```


# Retail Intelligence

Portable advisory skill cho các bài toán bán lẻ, eCommerce và omnichannel. Dự án cung cấp cùng một bộ hướng dẫn cho Antigravity, Claude, Codex, Gemini và các nền tảng tương thích với Agent Skills.

Bản phát hành công khai gồm hướng dẫn của skill và cấu hình cài đặt. Nội dung Knowledge Base riêng của Project X, thông tin đăng nhập và dữ liệu người dùng không nằm trong repository công khai.

## Hướng dẫn theo nền tảng

Đã bổ sung HDSD từng bước cho ChatGPT macOS, Codex, Google Antigravity, Claude Code và Gemini CLI: cách cài, cách gọi Retail Intelligence, cập nhật và xử lý khi skill chưa hiện. [Mở hướng dẫn sử dụng đầy đủ](platforms/USAGE.md).

## Tài khoản demo

Trải nghiệm Retail Intelligence tại https://ai.huy.pics. Tên đăng nhập demo là `demo`; mật khẩu được cung cấp riêng.

Đây là tài khoản dùng chung: lịch sử hội thoại và token được chia sẻ giữa người dùng. Không nhập thông tin cá nhân, dữ liệu khách hàng hoặc nội dung nhạy cảm. Repository này không chứa Knowledge Base riêng của Project X; quyền truy cập Knowledge Base trong ứng dụng không được bảo đảm bởi tài khoản demo.

## Cài đặt theo nền tảng

Mỗi nền tảng có cách cài riêng. Chọn đúng nền tảng bạn đang dùng; xem [HDSD chi tiết](platforms/USAGE.md) để biết cách gọi skill và cập nhật.

### ChatGPT trên macOS

- **Workspace:** Quản trị viên vào **Admin Console → Plugins → Add → Import marketplace**, nhập repository `https://github.com/huypics/retail-intelligence-skill`, đặt **Path** là `.agents/plugins`, rồi import và cấp quyền cài.
- **Tài khoản cá nhân:** Thêm marketplace từ Codex CLI:
  ```sh
  codex plugin marketplace add huypics/retail-intelligence-skill --sparse .agents/plugins
  ```
  Sau đó mở ChatGPT → **Plugins**, chọn nguồn **Retail Intelligence** và cài. Hiện plugin chưa được niêm yết trong danh mục công khai.

### Codex

Thêm marketplace và cài plugin trong Terminal:

```sh
codex plugin marketplace add huypics/retail-intelligence-skill \
  --sparse .agents/plugins \
  --sparse plugins/retail-intelligence
codex plugin add retail-intelligence@retail-intelligence
```

Hoặc dùng `/plugins` trong Codex CLI, chọn marketplace **Retail Intelligence** rồi bấm **Install**. Trong Codex desktop, mở **Plugins** sau khi đã thêm marketplace.

### Google Antigravity

```sh
agy plugin install https://github.com/huypics/retail-intelligence-skill
```

### Claude Code

```text
/plugin marketplace add huypics/retail-intelligence-skill
/plugin install retail-intelligence@retail-intelligence
```

### Gemini CLI

```sh
gemini extensions install https://github.com/huypics/retail-intelligence-skill
```

### OpenAI public directory

Gói gửi OpenAI xét duyệt: [retail-intelligence-v0.5.1.zip](https://github.com/huypics/retail-intelligence-skill/raw/refs/heads/main/marketplaces/openai/retail-intelligence-v0.5.1.zip). Người dùng có thể cài trực tiếp từ danh mục sau khi gói được duyệt và niêm yết.

## Flow hoạt động

```mermaid
flowchart TD
    A[Repository công khai trên GitHub] --> B[Chọn nền tảng và cài marketplace hoặc extension]
    B --> C[Gọi Retail Intelligence và nêu yêu cầu]
    C --> D{Chọn chế độ}
    D -->|Không ghi chế độ| E[Tự suy luận chế độ phù hợp]
    D -->|idea / help / analysis / ...| F[Định tuyến theo chế độ]
    E --> G[Hiểu bối cảnh bán lẻ và kiểm tra dữ kiện]
    F --> G
    G --> H[Đề xuất, bước thực hiện và chỉ số đo lường]
```

## Các chế độ yêu cầu

Chế độ là tiền tố để định hướng cách xử lý trong cùng một skill; không phải các plugin riêng. Có thể viết tiền tố trước yêu cầu hoặc yêu cầu bằng ngôn ngữ tự nhiên. Nếu không chọn, skill tự chọn chế độ phù hợp.

| Chế độ | Dùng khi cần | Kết quả mong đợi |
|---|---|---|
| `idea` | Tìm cơ hội hoặc hướng giải quyết mới | Danh sách ý tưởng được ưu tiên theo giá trị, tác động, công sức, rủi ro và dữ kiện cần có |
| `help` | Muốn biết cách làm một việc cụ thể | Hướng dẫn theo bước, điều kiện cần và lỗi thường gặp |
| `analysis` | Muốn hiểu kết quả, vấn đề hoặc nguyên nhân | Tách dữ kiện quan sát được, giả thuyết, khoảng trống dữ liệu và bước kiểm tra tiếp theo |
| `strategy` | Cần chọn định hướng và ưu tiên | Lựa chọn, đánh đổi và lộ trình theo giai đoạn |
| `experiment` | Cần kiểm chứng một giả thuyết | Thiết kế thử nghiệm, nhóm so sánh, chỉ số chính, guardrail và tiêu chí quyết định |
| `audit` | Cần rà soát hành trình, tính năng hoặc vận hành | Phát hiện theo mức độ, bằng chứng, tác động và hướng sửa |
| `decision` | Đang cân nhắc nhiều phương án | So sánh theo tiêu chí và khuyến nghị có nêu giả định |
| `plan` | Đã có hướng đi và cần triển khai | Danh sách hành động, phụ thuộc, mốc và thước đo; không tự bịa người phụ trách hoặc ngày tháng |

## Ví dụ sử dụng

```text
idea: Đưa ra 10 ý tưởng tăng khách quay lại cho chuỗi bán lẻ grocery, rồi xếp hạng theo tác động và độ khó.

analysis: Tỷ lệ thêm giỏ tăng nhưng doanh thu không tăng. Hãy phân tích các nguyên nhân có thể có và dữ liệu cần kiểm tra.

experiment: Thiết kế A/B test kiểm tra tác động của gợi ý mua kèm trên trang sản phẩm.

audit: Rà soát hành trình đặt hàng online có nhận tại cửa hàng và nêu các điểm dễ làm khách bỏ cuộc.

decision: So sánh giao từ cửa hàng gần nhất với giao từ kho trung tâm theo tốc độ, chi phí và độ sẵn có.

plan: Lập kế hoạch 90 ngày cải thiện tỷ lệ thêm giỏ; nêu phụ thuộc và KPI.
```

## Nguyên tắc về Knowledge Base

Skill công khai chỉ chứa các nguyên tắc bán lẻ tổng quát. Skill không tự truy cập `ai.huy.pics` hoặc Knowledge Base riêng. Chỉ sử dụng nội dung riêng khi nền tảng đã kết nối nguồn đó và người dùng có quyền truy cập. Skill không được nói rằng đã đọc nội dung không khả dụng.

## Phiên bản

Xem `manifest.json` để biết phiên bản phát hành và thông tin tương thích.

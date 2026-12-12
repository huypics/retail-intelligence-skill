# Hướng dẫn sử dụng Retail Intelligence

Chọn đúng nền tảng bên dưới. Sau khi cài, bạn có thể hỏi bằng tiếng Việt bình thường; các tiền tố như `idea:`, `analysis:`, `audit:` chỉ giúp định hướng câu trả lời.

## ChatGPT trên macOS

### Cài trong workspace ChatGPT

Dành cho workspace đã được quản trị viên nhập marketplace:

1. Mở **Admin Console → Plugins → Add → Import marketplace**.
2. Nhập repository: `https://github.com/huypics/retail-intelligence-skill`.
3. Đặt **Path** là `.agents/plugins`, rồi import.
4. Quản trị viên cho phép plugin theo chính sách workspace. Người dùng mở **Plugins**, tìm **Retail Intelligence** và cài.

### Cài vào ChatGPT desktop cá nhân

Hiện chưa có mục công khai để tìm Retail Intelligence trong danh mục ChatGPT. Có thể thêm repository marketplace cá nhân từ Codex CLI:

```sh
codex plugin marketplace add huypics/retail-intelligence-skill --sparse .agents/plugins
```

Sau đó mở ChatGPT desktop → **Plugins** → chọn nguồn **Retail Intelligence** → **Install**. Nếu chưa thấy, mở lại ứng dụng ChatGPT.

### Dùng trong chat

Bấm **+** hoặc gõ `@` ở ô soạn tin, chọn **Retail Intelligence**, rồi nhập câu hỏi. Ví dụ:

```text
@Retail Intelligence Hãy phân tích vì sao khách thêm hàng vào giỏ nhưng không hoàn tất đơn.
```

Nếu plugin đã được cài và bật, bạn cũng có thể hỏi tự nhiên mà không cần cú pháp đặc biệt.

## Codex (desktop hoặc CLI)

### Cài

Trong Terminal, thêm marketplace và cài plugin:

```sh
codex plugin marketplace add huypics/retail-intelligence-skill \
  --sparse .agents/plugins \
  --sparse plugins/retail-intelligence
codex plugin add retail-intelligence@retail-intelligence
```

Hoặc trong Codex CLI chạy `/plugins`, mở marketplace **Retail Intelligence**, chọn plugin và **Install**. Trong Codex desktop, sau khi thêm marketplace, mở **Plugins** và cài plugin từ nguồn đó.

### Gọi skill

Bắt đầu tin nhắn bằng `$retail-intelligence`:

```text
$retail-intelligence strategy: Lập chiến lược tăng khách quay lại cho chuỗi grocery.
$retail-intelligence experiment: Thiết kế A/B test cho gợi ý mua kèm trên trang sản phẩm.
```

Có thể bỏ tiền tố chế độ nếu chỉ muốn hỏi nhanh. Nếu không nhận tên skill, mở phiên mới và kiểm tra plugin đã bật.

### Cập nhật

```sh
codex plugin marketplace upgrade retail-intelligence
```

Sau đó mở phiên mới; nếu dùng ChatGPT desktop với marketplace cá nhân, đóng rồi mở lại ChatGPT.

## Google Antigravity

### Cài

Mở Terminal:

```sh
agy plugin install https://github.com/huypics/retail-intelligence-skill
```

Nếu Antigravity hỏi xác nhận nguồn, kiểm tra repository đúng chủ sở hữu `huypics` rồi xác nhận. Sau cài đặt, mở phiên trò chuyện mới để danh sách skill được tải lại.

### Gọi skill

Gõ `/` trong ô chat và chọn skill Retail Intelligence từ gợi ý. Hoặc mô tả yêu cầu bằng ngôn ngữ tự nhiên, ví dụ:

```text
Hãy audit luồng đặt hàng online nhận tại cửa hàng, tìm điểm khiến khách bỏ cuộc và đề xuất cách đo lường.
```

Nếu skill chưa xuất hiện, mở chat mới hoặc dùng `/skills reload` nếu phiên bản của bạn hỗ trợ.

## Claude Code

### Cài

Trong Claude Code, chạy lần lượt:

```text
/plugin marketplace add huypics/retail-intelligence-skill
/plugin install retail-intelligence@retail-intelligence
```

Sau khi cài, mở phiên Claude Code mới.

### Gọi skill

Gõ `/` để xem lệnh/skill khả dụng và chọn Retail Intelligence; nếu danh sách hiển thị tên đầy đủ có namespace, chọn đúng mục đó. Bạn cũng có thể nêu rõ trong yêu cầu:

```text
Dùng Retail Intelligence để phân tích nguyên nhân tỷ lệ chuyển đổi website giảm và liệt kê dữ liệu cần kiểm tra.
```

## Gemini CLI

### Cài

Chạy trong Terminal, bên ngoài phiên chat tương tác:

```sh
gemini extensions install https://github.com/huypics/retail-intelligence-skill
```

Mở lại Gemini CLI sau khi cài. Kiểm tra extension bằng `/extensions list`; kiểm tra skill bằng `/skills list`.

### Dùng

Gemini CLI tự kích hoạt skill khi nhận ra yêu cầu phù hợp. Hãy đặt câu hỏi trực tiếp:

```text
Phân tích cách giảm tình trạng hết hàng sau khi khách đặt online nhưng trước khi cửa hàng xử lý đơn.
```

Nếu vừa cài hoặc cập nhật mà chưa thấy skill, dùng `/skills reload` hoặc khởi động lại CLI.

### Cập nhật

```sh
gemini extensions update retail-intelligence
```

Khởi động lại phiên CLI để nhận các thay đổi của extension.

## OpenAI public plugin directory

Gói gửi xét duyệt nằm tại [retail-intelligence-v0.5.1.zip](https://github.com/huypics/retail-intelligence-skill/raw/refs/heads/main/marketplaces/openai/retail-intelligence-v0.5.1.zip). Người dùng chỉ có thể cài trực tiếp từ danh mục công khai sau khi OpenAI duyệt và niêm yết gói này. Trong lúc chờ, hãy dùng hướng dẫn ChatGPT workspace hoặc marketplace cá nhân phía trên.

## Viết prompt để nhận câu trả lời hữu ích

Nêu bối cảnh, mục tiêu, dữ liệu hiện có và giới hạn triển khai. Ví dụ:

```text
analysis: Website grocery có tỷ lệ thêm giỏ 5,3% nhưng mua hàng thấp. Hãy nêu các nguyên nhân cần kiểm tra, dữ liệu cần lấy và thứ tự ưu tiên.
plan: Lập kế hoạch 90 ngày tăng khách quay lại cho chuỗi 30 cửa hàng. Ngân sách hạn chế, ưu tiên giải pháp có thể đo tác động.
```

Skill hỗ trợ các chế độ `idea`, `help`, `analysis`, `strategy`, `experiment`, `audit`, `decision` và `plan`. Đây là từ khóa định hướng, không phải lệnh bắt buộc.

## Lưu ý

Skill công khai cung cấp kiến thức bán lẻ tổng quát, không tự kết nối tới Knowledge Base riêng ở `ai.huy.pics`. Không gửi dữ liệu khách hàng, thông tin đăng nhập hoặc dữ liệu nội bộ nhạy cảm vào nơi không được doanh nghiệp cho phép.

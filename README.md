<div align="center">
  <img src="assets/retail-intelligence.png" alt="Retail Intelligence logo" width="128">
  <h1>Retail Intelligence</h1>
  <p><strong>Practical retail, eCommerce, and omnichannel advisory.</strong></p>
  <p>Turn retail challenges into clear analysis, practical decisions, and measurable action.</p>
  <p>
    <a href="#vietnamese">🇻🇳 Đọc tiếng Việt</a>
    &nbsp;·&nbsp;
    <a href="#english">🇬🇧 Read in English</a>
  </p>
</div>

---

<a id="vietnamese"></a>

## Tiếng Việt

Retail Intelligence là skill tư vấn cho các bài toán bán lẻ, eCommerce và omnichannel. Dự án cung cấp cùng một bộ hướng dẫn cho Antigravity, Claude, Codex, Gemini và các nền tảng tương thích với Agent Skills.

Bản phát hành công khai gồm hướng dẫn của skill, cấu hình cài đặt và [Knowledge Base tiếng Anh](knowledge/KNOWLEDGE.md). Knowledge Base chứa các bản ghi nháp tổng hợp từ ghi chú và trao đổi của Project X; chưa được xác minh độc lập và không nên xem là chính sách đã phê duyệt. Repository không chứa thông tin đăng nhập hoặc dữ liệu người dùng.

## Tài khoản demo

Trải nghiệm Retail Intelligence tại https://ai.huy.pics. Tên đăng nhập demo: `demo`; mật khẩu: `***` (gửi email đến [app@huy.pics](mailto:app@huy.pics) để được cấp).

Đây là tài khoản dùng chung: lịch sử hội thoại và token được chia sẻ giữa người dùng. Không nhập thông tin cá nhân, dữ liệu khách hàng hoặc nội dung nhạy cảm. Repository này không chứa Knowledge Base riêng của Project X; quyền truy cập Knowledge Base trong ứng dụng không được bảo đảm bởi tài khoản demo.

## Cài đặt theo nền tảng

Mỗi nền tảng có cách cài riêng. Chọn đúng nền tảng bạn đang dùng; xem [HDSD chi tiết](platforms/USAGE.md) để biết cách gọi skill và cập nhật.

### ChatGPT trên macOS, Windows và Linux

Ứng dụng ChatGPT desktop có trên macOS và Windows; trên Linux, dùng [ChatGPT trên web](https://chatgpt.com). Hướng dẫn cài marketplace cho workspace bên dưới áp dụng trên các hệ điều hành này.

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

---

<a id="english"></a>

## English

Retail Intelligence is a portable advisory skill for retail, eCommerce, and omnichannel challenges. It provides a shared set of instructions for Antigravity, Claude, Codex, Gemini, and platforms compatible with Agent Skills.

The public release contains the skill instructions, installation configuration, and an [English Knowledge Base](knowledge/KNOWLEDGE.md). The Knowledge Base contains draft records derived from Project X notes and conversations; they have not been independently verified and should not be treated as approved policy. This repository does not contain login credentials or user data.

### Demo account

Try Retail Intelligence at https://ai.huy.pics. Demo username: `demo`; password: `***` (email [app@huy.pics](mailto:app@huy.pics) to receive it).

This is a shared account: conversation history and tokens are shared with other users. Do not enter personal information, customer data, or sensitive content. This repository does not include the private Project X Knowledge Base, and access to the Knowledge Base through the demo account is not guaranteed.

### Installation by platform

Each platform has its own installation flow. Choose the platform you use, then see the [detailed usage guide](platforms/USAGE.md) for how to invoke and update the skill.

#### ChatGPT for macOS, Windows, and Linux

The ChatGPT desktop app is available on macOS and Windows; on Linux, use [ChatGPT on the web](https://chatgpt.com). The workspace marketplace steps below apply across these operating systems.

- **Workspace:** A workspace administrator can open **Admin Console → Plugins → Add → Import marketplace**, enter `https://github.com/huypics/retail-intelligence-skill`, set **Path** to `.agents/plugins`, then import the marketplace and grant installation access.
- **Personal account:** Add the marketplace from Codex CLI:
  ```sh
  codex plugin marketplace add huypics/retail-intelligence-skill --sparse .agents/plugins
  ```
  Then open ChatGPT → **Plugins**, choose the **Retail Intelligence** source, and install it. The plugin is not currently listed in the public directory.

#### Codex

Add the marketplace and install the plugin in Terminal:

```sh
codex plugin marketplace add huypics/retail-intelligence-skill \
  --sparse .agents/plugins \
  --sparse plugins/retail-intelligence
codex plugin add retail-intelligence@retail-intelligence
```

Alternatively, run `/plugins` in Codex CLI, select the **Retail Intelligence** marketplace, then choose **Install**. In Codex desktop, open **Plugins** after adding the marketplace.

#### Google Antigravity

```sh
agy plugin install https://github.com/huypics/retail-intelligence-skill
```

#### Claude Code

```text
/plugin marketplace add huypics/retail-intelligence-skill
/plugin install retail-intelligence@retail-intelligence
```

#### Gemini CLI

```sh
gemini extensions install https://github.com/huypics/retail-intelligence-skill
```

### How it works

```mermaid
flowchart TD
    A[Public GitHub repository] --> B[Choose a platform and install the marketplace or extension]
    B --> C[Invoke Retail Intelligence and describe the request]
    C --> D{Choose a mode}
    D -->|No mode specified| E[Infer the appropriate mode]
    D -->|idea / help / analysis / ...| F[Route the request by mode]
    E --> G[Understand the retail context and check the facts]
    F --> G
    G --> H[Recommendations, next steps, and success metrics]
```

### Request modes

A mode is an optional prefix that guides how the skill handles a request; modes are not separate plugins. Put the prefix before your request, or describe what you need in natural language. If you do not choose a mode, the skill selects one that fits.

| Mode | Use it when you need | Expected output |
|---|---|---|
| `idea` | Finding opportunities or new approaches | Ideas prioritized by value, impact, effort, risk, and missing information |
| `help` | Learning how to do a specific task | Step-by-step guidance, prerequisites, and common pitfalls |
| `analysis` | Understanding a result, issue, or its causes | Observed facts, hypotheses, data gaps, and next checks |
| `strategy` | Choosing a direction and priorities | Options, trade-offs, and a phased roadmap |
| `experiment` | Testing a hypothesis | Experiment design, comparison groups, primary metric, guardrails, and decision criteria |
| `audit` | Reviewing a journey, feature, or operation | Findings by severity, evidence, impact, and suggested fixes |
| `decision` | Comparing multiple options | A criteria-based comparison and a recommendation with assumptions |
| `plan` | Turning a chosen direction into action | Actions, dependencies, milestones, and measures; no invented owners or dates |

### Examples

```text
idea: Suggest 10 ways to increase repeat visits for a grocery retailer, then rank them by impact and difficulty.

analysis: Add-to-cart is increasing, but revenue is flat. Analyze possible causes and the data we should check.

experiment: Design an A/B test to measure the impact of product recommendations on a product page.

audit: Review an online order with in-store pickup and identify steps where customers may drop off.

decision: Compare fulfillment from the nearest store with fulfillment from a central warehouse by speed, cost, and availability.

plan: Create a 90-day plan to improve add-to-cart rate, including dependencies and KPIs.
```

### Knowledge Base policy

The public skill contains general retail principles only. It does not automatically access `ai.huy.pics` or the private Knowledge Base. Use private content only when the platform is connected to that source and the user has access. The skill must not claim to have read unavailable content.

### Version

See `manifest.json` for the release version and compatibility details.

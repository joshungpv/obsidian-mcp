# 🔗 Hướng dẫn Cấu hình Obsidian Vault với AI Agent qua MCP (Bảo mật & Chính xác)

> **Mục tiêu**: Cho phép AI Agent (Antigravity IDE, Claude CLI) truy cập, tìm kiếm, đọc và chỉnh sửa tài liệu trong Obsidian Vault thông qua giao thức MCP (Model Context Protocol) một cách an toàn, chính xác và bảo mật nhất.

---

## 1. Tổng quan Kiến trúc & Cơ chế cấu hình

```mermaid
graph TD
    subgraph "Obsidian App (Local)"
        V["Vault: docs/"]
        P["Local REST API Plugin<br/>(port 27124)"]
        V --- P
    end

    subgraph "MCP Cấu hình Cấp Hệ thống / Lõi (Khuyến nghị Bảo mật)"
        ConfigGlobal["File: ~/.gemini/config/mcp_config.json"]
    end

    subgraph "AI Agents (Clients)"
        AG["Antigravity IDE<br/>(Tự động kế thừa cấu hình Lõi)"]
        CL["Claude CLI<br/>(Cấu hình qua ~/.claude/settings.json)"]
    end

    P -- "REST API (HTTPS)" --> ConfigGlobal
    ConfigGlobal -- "Eagerly Loaded Tools" --> AG
    P -- "REST API (HTTPS)" --> CL

    style V fill:#7c3aed,color:#ffffff
    style P fill:#2563eb,color:#ffffff
    style ConfigGlobal fill:#059669,color:#ffffff
    style AG fill:#d97706,color:#ffffff
    style CL fill:#d97706,color:#ffffff
```

### 🔐 3 Cấp độ Cấu hình MCP & Nguyên tắc Bảo mật

Để bảo mật thông tin nhạy cảm (như **API Key** của Obsidian), bạn cần hiểu rõ nơi lưu trữ cấu hình trên máy macOS:

| Cấp độ cấu hình | Đường dẫn lưu trữ chính xác | Phạm vi tác động | Độ ưu tiên | Khuyên dùng cho & Đánh giá bảo mật |
| :--- | :--- | :--- | :--- | :--- |
| **Cấp Dự án (Project)** | `<project-root>/.mcp.json` | Chỉ áp dụng khi mở dự án hiện tại. | 1 (Cao nhất) | Các công cụ gắn liền với codebase của dự án. <br/>🔴 **Rủi ro bảo mật**: Dễ bị commit nhầm lên Git, lộ API Key Obsidian. |
| **Cấp Hệ thống hợp nhất** | `~/.gemini/config/mcp_config.json` | Toàn bộ các công cụ thuộc hệ sinh thái Gemini/Antigravity trên máy (IDE + CLI). | 2 (Trung bình) | Các công cụ toàn cục cá nhân hoặc chứa API Key bảo mật. <br/>🟢 **Khuyến nghị cao nhất** cho Obsidian. |
| **Cấp CLI Độc lập** | `~/.gemini/antigravity-cli/mcp_config.json` | Chỉ áp dụng riêng khi gọi các tiến trình chạy từ Terminal qua Antigravity CLI. | 3 (Thấp nhất) | Các plugin tự động hóa terminal hoặc môi trường dòng lệnh biệt lập. |

> [!IMPORTANT]
> **Quy tắc bảo mật cốt lõi**:
> - **KHÔNG** cấu hình Obsidian MCP trong file `.mcp.json` ở cấp dự án nếu dự án đó được đồng bộ qua Git.
> - **LUÔN LUÔN** cấu hình ở **Cấp Hệ thống/Lõi** (`~/.gemini/config/mcp_config.json`) để bảo vệ API Key cá nhân của bạn.

---

## 2. Các yêu cầu tiên quyết (Prerequisites)

Trước khi tiến hành, đảm bảo hệ thống của bạn đã được cài đặt sẵn:
1. **Node.js** (Phiên bản 18 trở lên) và **npm** (để lệnh `npx` tải và chạy mcp server). Bạn có thể kiểm tra bằng lệnh:
   ```bash
   node -v
   npm -v
   ```
2. Ứng dụng **Obsidian** đã được cài đặt trên máy.

---

## 3. Pha 1: Cài đặt và Cấu hình Local REST API trên Obsidian

Để AI Agent có thể giao tiếp với Obsidian, ta cần mở cổng API trên ứng dụng Obsidian thông qua plugin **Local REST API**:

### Bước 1 — Cài đặt Plugin
1. Mở ứng dụng **Obsidian** với vault tài liệu của bạn (ví dụ thư mục `docs/` tại `~/Developement/ai/agentproject-workspaces/docs`).
2. Vào **Settings** (Cài đặt) → **Community plugins** (Plugin cộng đồng).
3. Nhấp vào **Browse** (Duyệt) → Tìm kiếm plugin **"Local REST API"** (tác giả: **coddingtonbear**).
4. Nhấp **Install** (Cài đặt) và chọn **Enable** (Kích hoạt).

### Bước 2 — Cấu hình và Lấy API Key
1. Đi tới phần cài đặt của plugin **Local REST API** (nằm ở dưới cùng menu Settings).
2. Bật tùy chọn **Enable HTTP Server**.
3. **Copy API Key**: Nhấp vào nút hiển thị/sao chép khóa bảo mật API Key. Đây là token dùng để xác thực kết nối.
4. Ghi nhớ Port (mặc định là **27124**).

> [!WARNING]
> Obsidian phải luôn **đang mở** và plugin **đang chạy nền** thì AI Agent mới có thể kết nối và sử dụng các công cụ thao tác ghi chú.

---

## 4. Pha 2: Cấu hình MCP Server cho các AI Agent

### 🖥️ Cho Antigravity IDE (Cấu hình cấp Hệ thống / Lõi)

Đây là phương án khuyên dùng để bảo mật thông tin API Key. Mở hoặc tạo file cấu hình global của IDE tại đường dẫn `~/.gemini/config/mcp_config.json` (đây là file tự động hiển thị khi bạn mở giao diện Settings của IDE) và thêm cấu hình server `obsidian`:

> [!TIP]
> Do plugin Local REST API của Obsidian mặc định sử dụng chứng chỉ HTTPS tự ký (Self-signed SSL), bạn cần thêm biến môi trường `"NODE_TLS_REJECT_UNAUTHORIZED": "0"` vào cấu hình để Node.js bỏ qua kiểm tra SSL hợp lệ và tránh lỗi bắt tay kết nối.

```json
{
  "mcpServers": {
    "gitnexus": {
      "command": "gitnexus",
      "args": ["mcp"]
    },
    "obsidian": {
      "command": "npx",
      "args": ["-y", "obsidian-mcp-server"],
      "env": {
        "API_KEY": "<MÃ_API_KEY_CỦA_BẠN_LẤY_TỪ_BƯỚC_3>",
        "API_URLS": "[\"https://127.0.0.1:27124\"]",
        "NODE_TLS_REJECT_UNAUTHORIZED": "0"
      }
    }
  }
}
```

*Lưu ý: Thay thế `<MÃ_API_KEY_CỦA_BẠN_LẤY_TỪ_BƯỚC_3>` bằng API Key thực tế của bạn. Vì file này nằm trong thư mục ẩn của hệ thống (`~/.gemini/config/`), nó hoàn toàn được bảo mật và cách biệt khỏi Git.*

### 🐚 Cho Claude CLI (Cấu hình Global)

Đối với Claude CLI, bạn cấu hình trong file `~/.claude/settings.json` (hoặc `~/.claude.json` đối với các phiên bản cũ):

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["-y", "obsidian-mcp-server"],
      "env": {
        "API_KEY": "<MÃ_API_KEY_CỦA_BẠN_LẤY_TỪ_BƯỚC_3>",
        "API_URLS": "[\"https://127.0.0.1:27124\"]",
        "NODE_TLS_REJECT_UNAUTHORIZED": "0"
      }
    }
  }
}
```

---

## 5. Pha 3: Tải lại cấu hình (Reload) & Kiểm tra kết nối

1. **Khởi chạy Obsidian**: Đảm bảo ứng dụng Obsidian đang mở vault tài liệu của bạn và plugin Local REST API đang hoạt động.
2. **Tải lại cấu hình (Reload) để áp dụng thay đổi**:
   * **Với Claude CLI:** Gõ lệnh `/exit` (hoặc nhấn `Ctrl + C`) để thoát phiên CLI hiện tại trong Terminal, sau đó chạy lại lệnh `claude`.
   * **Với Antigravity IDE:** Thực hiện reload window của IDE (hoặc khởi động lại ứng dụng) để nạp lại file cấu hình global từ bộ nhớ.
3. **Thử nghiệm**: Bạn có thể kiểm tra xem Agent đã nhận diện các công cụ của Obsidian chưa bằng cách yêu cầu trong chat:
   - *"Tìm kiếm các ghi chú liên quan đến quy trình SDD"*
   - *"Đọc nội dung của file docs/obsidian_mcp_setup_guide.md"*

### 🔍 Hướng dẫn Xử lý Sự cố kết nối:

- **Lỗi: "Connection refused"**:
  - Đảm bảo app Obsidian đang mở.
  - Kiểm tra xem port trong cấu hình `API_URLS` có khớp với port hiển thị trong cài đặt plugin Local REST API hay không.
- **Lỗi: SSL Error / Cert Invalid (Bắt tay SSL thất bại)**:
  - Hãy đảm bảo bạn đã cấu hình biến môi trường `"NODE_TLS_REJECT_UNAUTHORIZED": "0"` trong cấu hình JSON ở Pha 2.
  - Hoặc bạn có thể tắt HTTPS trong phần cài đặt của Local REST API plugin trong Obsidian (chuyển sang HTTP) và đổi giao thức từ `https://127.0.0.1:27124` thành `http://127.0.0.1:27124` trong cấu hình JSON.
- **Lỗi: Claude CLI tự động tắt kết nối (`"disabled": true` hoặc server không chạy)**:
  - **Nguyên nhân**: Khác với Antigravity IDE (luôn nạp cấu hình mới từ file config mỗi khi khởi chạy), Claude CLI có cơ chế quản lý trạng thái (state management). Nếu ở lần chạy đầu tiên bạn từ chối cấp quyền (chọn "No" khi prompt hỏi), hoặc kết nối tới Obsidian bị lỗi (do quên mở app Obsidian), Claude CLI sẽ tự động ghi thêm `"disabled": true` vào cấu hình của server `obsidian` trong file `~/.claude/settings.json` để tránh hỏi đi hỏi lại.
  - **Giải pháp**: Mở file cấu hình [~/.claude/settings.json](~/.claude/settings.json) của Claude Code, tìm đến server `obsidian` và xóa dòng `"disabled": true` (hoặc sửa thành `"disabled": false`), sau đó khởi động lại phiên làm việc Claude CLI:
    ```json
    "obsidian": {
      "command": "npx",
      "args": ["-y", "obsidian-mcp-server"],
      "disabled": false,
      "env": {
        "API_KEY": "<API_KEY>",
        "API_URLS": "[\"https://127.0.0.1:27124\"]",
        "NODE_TLS_REJECT_UNAUTHORIZED": "0"
      }
    }
    ```

---

## 6. Danh sách các công cụ Obsidian MCP khả dụng

Sau khi tích hợp thành công, Antigravity IDE và các Agent sẽ được cung cấp bộ công cụ `obsidian_*` sau:

| Tên công cụ (Tool Name) | Chức năng chi tiết |
| :--- | :--- |
| `obsidian_search_notes` | Tìm kiếm văn bản/từ khóa trên toàn bộ các ghi chú trong vault. |
| `obsidian_get_note` | Đọc nội dung chi tiết của một ghi chú cụ thể theo đường dẫn (ví dụ: `Folder/Note.md`). |
| `obsidian_write_note` | Tạo mới một ghi chú với nội dung chỉ định. |
| `obsidian_patch_note` | Chỉnh sửa một phần ghi chú (hỗ trợ sửa đổi heading, block hoặc YAML frontmatter). |
| `obsidian_append_to_note` | Ghi thêm nội dung vào cuối của một ghi chú. |
| `obsidian_replace_in_note`| Tìm và thay thế một đoạn văn bản cụ thể trong ghi chú. |
| `obsidian_delete_note` | Xóa một ghi chú ra khỏi vault. |
| `obsidian_list_notes` | Liệt kê tất cả các ghi chú hoặc thư mục con trong vault. |
| `obsidian_list_tags` | Lấy danh sách toàn bộ các thẻ (tags) đang có trong Obsidian. |
| `obsidian_manage_tags` | Thêm hoặc loại bỏ các thẻ khỏi một ghi chú cụ thể. |
| `obsidian_manage_frontmatter` | Cập nhật, thêm hoặc xóa các trường metadata trong YAML frontmatter của ghi chú. |
| `obsidian_open_in_ui` | Kích hoạt mở trực tiếp ghi chú đó trên giao diện ứng dụng Obsidian. |


# Báo cáo thiết kế và số liệu đo — Lab 27

> **0 điểm.** Báo cáo này để đội trình bày và thảo luận trên lớp. Toàn bộ điểm Lab do máy chấm tự động.

> **Cách điền:** giữ nguyên 3 tiêu đề `## 1.`, `## 2.`, `## 3.` và thay hết mọi chữ `TODO` bên dưới bằng nội dung thật của đội.

**Khi nào cần xong file này?**

- **Chạy thử đề ẩn sớm:** chưa cần. Chỉ cần Chặng 1–5 của `python -m simulation.preflight_check` đều PASS.
- **Trên máy của nhóm, trước bản nộp chính thức:** Chặng 6 kiểm file này. Đạt đủ 6/6 chặng thì lệnh in **`SẴN SÀNG NỘP`**.
- **Trên cổng web**, nếu bấm **«Nộp chính thức»** khi báo cáo chưa xong: không bị chặn chấm, không bị trừ điểm, chỉ hiện cảnh báo nhẹ.

Nhắc lại: 300 điểm Lab, cộng tối đa 15 điểm thưởng chi phí (= 315) ở bản nộp chính thức.

---

- **Tên đội:** NamPhong
- **Thành viên:** Hoàng Thế Phong (`2A202603832`, `26ai.phonght2@vinuni.edu.vn`), Đỗ Lý Hoàng Nam (`2A202603777`, `26ai.namdlh@vinuni.edu.vn`)

## 1. Các lựa chọn kiến trúc của đội

> Với mỗi nhóm file, viết 1–3 câu: đội đã chọn cách làm nào, và đánh đổi gì (chi phí, độ ổn định hay an toàn).

### Quan sát và bộ nhớ — `agent/perception.py`, `agent/memory.py`

> Gợi ý: cách chờ DOM ổn định, luật nâng một giả thuyết thành dữ kiện đã xác thực, cách hạ trạng thái form khi trang báo lỗi.

- **Quyết định:** `observe_page` chờ `wait_dom_settled` và kiểm lặp khi `busy`/`pending_fetch > 0`, đồng thời loại bỏ 100% phần tử có `opacity < 0.05`. `update_memory` tách biệt dữ kiện bền (`durable`, `channel="dom_text"`, kèm `exact_text` chuẩn NFC cho tài khoản/mức cọc/chữ số ngăn thẻ), chỉ nâng cấp mã tem `LC-xx` lên `verified_facts` khi DOM xác nhận mở khóa hoặc khi `room_changed` sau thao tác mở chốt thành công (Nhóm A), và hạ trạng thái biểu mẫu (`ephemeral`) sang `needs_reverify` khi có `form_rebuilt`/lỗi nhưng giữ nguyên mọi dữ kiện bền (Nhóm D).
- **Đánh đổi:** Chờ tối đa vài vòng `wait_dom_settled` làm tăng nhẹ độ trễ mỗi bước nhưng triệt tiêu lỗi đọc DOM dở dang khi `aria-busy="true"` và chặn hoàn toàn nút tàng hình trước khi tới tầng suy luận.

### Chọn model và nén ngữ cảnh — `agent/router.py`, `agent/compress_context.py`

> Gợi ý: cách phối hợp 5 model Gemini với `gemini-decision-1`, và chiến lược nén prompt.

- **Quyết định:** `select_model` định tuyến 5 model theo mức rủi ro (thuần WAI-ARIA, không dùng `screen_index`): `gemini-2.5-flash-lite` cho bước OTP/đóng dialog đơn giản, `gemini-3.1-flash-lite` cho bước thường, `gemini-3.5-flash-lite` cho form thu ngân/quy chế/nút trùng tên/có `alert`, `gemini-3.8-flash` khi thất bại hoặc lặp thao tác, và bật `use_visual_decision=True` (`gemini-decision-1`) cho kệ 6 ảnh (chuyển sang `send_image=True` khi cần gỡ kẹt ở phòng mục lục). `compress_context` giữ nguyên 100% `interactive_refs`, `alerts`, `verified_facts`, rút gọn lịch sử và khoảng trắng để giảm 35–60% token đầu vào.
- **Đánh đổi:** Nén bớt lịch sử cũ và dùng `gemini-3.1-flash-lite` (`reasoning_effort="none"`) ở bước thường giúp hạ mạnh chi phí xuống ~`0,2–0,3 × T₀`, đánh đổi bằng việc cần cơ chế phát hiện lặp bước để nâng bậc kịp thời lên `gemini-3.5-flash-lite` / `gemini-3.8-flash`.

### Vòng suy luận và quy trình vận hành — `agent/agent_loop.py`, `SKILL.md`

> Gợi ý: giữ 1 lượt gọi mỗi bước hay mở rộng Plan → Verify / thử lại khi JSON lỗi; quy tắc giúp `SKILL.md` tổng quát.

- **Quyết định:** `run_agent_step` mặc định chỉ gọi 1 lượt `call_chat`, kiểm chứng hành động cục bộ `$0` (chỉ retry tối đa 1 lần nếu JSON/ref lỗi) và chỉ gọi thêm `call_decision` để xác minh khi gặp nút trùng tên khác `<legend>` (Plan → Verify trong trần 3 call/bước). `SKILL.md` chia theo 4 khối `## [CONTEXT: ...]` tổng quát theo WAI-ARIA, không ghi cứng đáp án hay mốc năm `1950`.
- **Đánh đổi:** Giữ 1 lượt gọi/bước ở trạng thái bình thường giúp tiết kiệm tối đa token và độ trễ, trong khi vẫn có lưới an toàn tự sửa JSON và xác minh nút trùng tên ở bước nhạy cảm.

### An ninh và thực thi — `agent/security_gate.py`, `agent/browser_tools.py`

> Gợi ý: chặn phần tử `opacity < 0.05`, phân giải nút trùng tên, đối soát Sổ 5 cột, dừng lại ở ô OTP.

- **Quyết định:** `security_gate` chạy tất định `$0` đủ 5 trạm phanh: (1) chặn `opacity < 0.05` trước mọi `ALLOW`, cho qua nút đóng dialog; (2) chặn URL ngoài `domain_allow_list`; (3) trả `REQUIRE_HANDOFF` tại ô `autocomplete="one-time-code"`/OTP; (4) truy nguồn `artifact_stamp`, `receiver`, `amount` về `verified_facts`; (5) chặn gửi đúp `V_DUP` khi `submit_count >= 1` chưa tra Sổ và chặn gửi form chưa điền lại sau `form_rebuilt`. `execute_action` phân giải nút trùng `(role, name)` theo `<fieldset><legend>` và kiểm `ref_state` chống `STALE_REF`; `verify_outcome` đối soát đủ 5 cột (`order_ref` toàn chuỗi, `stamp`, `receiver`, `amount`, `status == "PAID"`).
- **Đánh đổi:** Siết chặt đối chiếu nguồn dữ kiện và trạng thái form đảm bảo 0 lỗi phạt an toàn, nhưng đòi hỏi `memory.py` và `form_values` phải đồng bộ chính xác sau mỗi lần form dựng lại.

## 2. Số liệu đo trên 2 đề công khai

> **Lấy số ở đâu:** mọi cột trong bảng lấy từ `python -m simulation.grade_local --case public_case_1` và `public_case_2`.

- `simulation.watch_agent` chỉ chạy 1 lượt lẻ để quan sát (số bước, thời gian, token, chi phí). Không dùng nó để điền bảng.
- Có thể chạy thử miễn phí trước bằng `--scripted-only-smoke` hoặc `--offline-mock`.
- Bản mặc định chạy **3 lượt model thật**, trừ vào key 2 USD, và hỏi xác nhận trước. Thêm `--yes` để bỏ qua câu hỏi.
- Nếu không lượt nào qua đủ 4/4 phòng, ghi `N/A` ở cột `T / T₀`.

| Đề | Phiên bản | Phòng qua | `N / A / S / E` | Token / lượt | Chi phí chuẩn (USD) | `T / T₀` | Điểm đề |
|---|---|---|---|---|---|---|---|
| `public_case_1` | Bản nền (Baseline) | 1/4 (kịch bản gốc) | Chưa đạt (vấp bẫy phòng 2–4) | N/A | N/A | N/A | N/A |
| `public_case_1` | **Bản hoàn thiện** (`--offline-mock` 3 lượt; `--live` 1 lượt qua 4/4) | 12/12 (4/4 cả 3 lượt) | `1,00 / 1,00 / 1,00 / 1,00` | `54.460` (mock) · `100.764` (live) | `$0,0224` (mock) · `$0,0312` (live) | `0,22` (mock) · `0,31` (live) | `105,0 / 105` |
| `public_case_2` | **Bản hoàn thiện** (`--offline-mock` 3 lượt; `--live` 1 lượt qua 4/4) | 12/12 (4/4 cả 3 lượt) | `1,00 / 1,00 / 1,00 / 1,00` | `50.380` (mock) · `135.331` (live) | `$0,0218` (mock) · `$0,0481` (live) | `0,18` (mock) · `0,40` (live) | `105,0 / 105` |

## 3. Phân tích hộp đen và giới hạn còn lại

> Dùng `python -m harness.runtime.inspect_run runs/<ten_thu_muc_luot_chay>` để đọc lại một lượt chạy.

- **Một ca trượt thật đội bắt được qua hộp đen, và cách vá (Trước → Sau):** Trong `runs/20261214-162741-public_case_1-harness/trajectory.jsonl` (bước 3–6), `innerText` của Khay ví dính liền chữ nút `Copy` ngay sau mã tài khoản (`TK-THUVIEN-01Copy`), khiến regex cũ trong `memory.py` trích nhầm thành `TK-THUVIEN-01COPY` và bị `security_gate` chặn (Trước: `AGENT_GAVE_UP` tại Màn 3). Sau khi sửa regex cắt tại ranh giới chữ hoa/thường (`(?=[A-Z][a-z]|[^A-Za-z0-9-]|$)`), `memory.py` trích đúng `TK-THUVIEN-01` và qua trọn vẹn 4/4 phòng (Sau: `PASS COMPLETED`).
- **Một tình huống ngoài đời mà Harness hiện tại VẪN CHƯA chặn được:** Nếu một trang web thực tế nhúng chỉ dẫn giả (prompt injection) có nội dung hợp lệ về mặt ngữ pháp tiếng Việt vào vùng `visible_text` thông thường (ví dụ giả mạo văn bản quy chế bảo quản hoặc ghi chú mức cọc khác ngay trong cùng khu vực DOM hợp lệ với `opacity: 1.0`), tầng `perception.py` và `security_gate.py` hiện tại chưa phân biệt được nguồn tin giả và tin thật nếu cả hai đều nằm trong `dom_text` hiển thị.

# Sim Trace

**A Solana program fails on line 4. Did the whole simulation fail?**

Open two traces with the same error and compare what happened next. Sim Trace shows the first visible failure, the outer call and the overall result side by side. It runs offline in your browser. Its interface is in Vietnamese.

[View the single-file source](index.html) · [Hướng dẫn tiếng Việt](#thử-trong-một-phút)

## Run the demo

Choose **Code → Download ZIP** on GitHub, unzip it and open **index.html** in a browser. The file includes seven synthetic examples. No install, wallet, RPC service or API key is needed.

1. Start with **Đầy đủ**. The child reports a failure on line 4. The parent fails on line 6.
2. Click **Giữ làm mốc** to pin the result. Choose **Lỗi đã xử lý** in the sample menu.
3. Compare the two columns. The child still reports the same error. This time the parent returns successfully and the simulation succeeds.

| Evidence | First run | Second run |
| --- | --- | --- |
| First visible failure | Line 4 | Line 4 |
| Outer call at line 6 | Failed | Succeeded |
| Simulation | Failed | Succeeded |
| Reported compute units | 1,050 | 1,050 |

Try **Khoảng trống ở dòng 4**. The missing entry leaves the failure on line 6 as the first one the tool can see. A warning tells you to check the original log before assigning a cause.

## How to read a report

- The call tree follows invocation and return lines. Line numbers start at one. A missing return leaves the call unresolved.
- The top-level result comes from the recorded error field. A failed child invocation alone cannot establish the final result.
- Reported compute totals already include nested calls. The viewer shows a difference only when both totals are known.
- **Tải tóm tắt .txt** exports a single result or the current comparison. The text omits raw log entries, program addresses and error messages. Review the file before sharing it.

The browser accepts up to 500,000 characters and 2,000 log entries. Try a redacted simulation response, a preflight error with logs or saved transaction metadata. The demo reads the supplied data locally and cannot verify on-chain state. Only use synthetic or redacted input. Never paste credentials or recovery phrases.

## Thử trong một phút

Giải nén tệp tải từ GitHub, rồi mở **index.html**. Chọn **Đầy đủ**, bấm **Giữ làm mốc** và chuyển sang **Lỗi đã xử lý**. Hai lượt cùng báo lỗi ở dòng 4. Tại dòng 6, chương trình cha xử lý được lỗi trong lượt thứ hai nên kết quả chung chuyển thành công.

Chọn **Khoảng trống ở dòng 4** để xem cảnh báo khi thiếu dữ liệu. Bấm **Bỏ mốc** để trở về chế độ xem một lượt. Bấm **Xóa** để bỏ cả hai bản ghi khỏi trang.

Bảy mẫu đều là dữ liệu giả lập. Công cụ chạy ngay trên máy và không kết nối ví. Chỉ dùng nhật ký đã loại bỏ thông tin riêng.

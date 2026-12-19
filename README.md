# Sim Trace

**A child program failed. Did the entire transaction fail?** Sim Trace shows the first visible error, how each top-level call ended, and the recorded outcome. Pin one result, inspect a second, then export a compact text comparison. The viewer runs offline in Vietnamese.

[View the single-file source](index.html) · [Hướng dẫn tiếng Việt](#thử-trong-một-phút)

## Try it in a minute

Download the repository ZIP, extract it, and open **index.html** in your browser. Click **Thử so sánh**. All ten built-in examples are synthetic, including the three examples in Solscan v2 format.

| Evidence | Simulation | Solscan-format example |
| --- | --- | --- |
| First visible error | Line 4 | Line 4 |
| Parent at line 6 | Failed | Succeeded |
| Overall result | Failed | Succeeded |
| Reported compute units | 1,050 | 1,080 |

The same child error appears on line 4. In the second example the caller handles the error and returns successfully. The reported total is 30 CU higher. The difference is descriptive. These are two examples with different outcomes.

Choose **Giữ làm mốc** to pin any report. Load a different sample, choose **Mở tệp JSON** for a redacted JSON file, or paste a saved response. **Tải tóm tắt .txt** exports one report or the comparison. **Xóa** clears both reports. Only open inputs you are allowed to inspect. The input area displays the source data.

## Supported records

- Solana RPC simulation responses, preflight errors with logs, and [saved transaction metadata](https://solana.com/docs/rpc/http/gettransaction).
- Experimental import of a saved [Solscan v2 transaction detail](https://pro-api.solscan.io/pro-api-docs/v2.0/reference/v2-transaction-detail) response. The importer requires a successful API response and a numeric transaction status in data.status. A value of 1 means success and 0 means failure. The importer reads data.log_message and data.compute_units_consumed.
- The page reads one record at a time. File uploads are limited to 500 KB. Pasted text is limited to 500,000 characters. Both paths accept at most 2,000 log entries.

The viewer counts log entries from one. A missing entry can hide an earlier failure. An unfinished call stays unresolved. With multiple top-level calls, the report counts successes, failures and unresolved calls separately. Nested CU counters may overlap. Only recorded transaction or simulation totals are compared.

## What was checked

Local checks covered 30 parser tests and 70 browser cases including four viewport widths, malformed input, missing logs, multiple top-level calls and file import. Extra checks covered text export and keeping source messages out of summaries.

A separate read-only check compared 12 finalized transaction responses from the public Solana mainnet RPC with the same metadata converted locally to the documented Solscan fields. Three succeeded and nine failed. The recorded outcomes, first visible failures, nested call returns and total CU agreed. These records included 81 nested calls, all successful. The handled-child-error case is covered by synthetic examples.

The converted records are not live Solscan responses. Direct Solscan API verification is pending. No raw transactions are bundled. The offline viewer makes no network requests, connects to no wallet and cannot independently confirm on-chain state. Never enter API keys, private keys or recovery phrases.

## Thử trong một phút

Giải nén tệp tải từ GitHub rồi mở **index.html**. Chọn **Thử so sánh** để xem hai mẫu cùng báo lỗi ở dòng 4. Ở dòng 6, chương trình cha của mẫu thứ hai xử lý được lỗi nên giao dịch thành công. Chọn **Solscan · thiếu nhật ký** để xem trường hợp có kết quả chung nhưng chưa biết dòng lỗi.

Bấm **Giữ làm mốc**, sau đó chọn mẫu khác hoặc **Mở tệp JSON** đã ẩn thông tin riêng. Khi có nhiều lệnh ngoài, trang hiển thị số lệnh thành công, báo lỗi và chưa rõ kết quả. Nút **Tải tóm tắt .txt** lưu kết quả mà không kèm nhật ký gốc, địa chỉ chương trình hoặc thông báo lỗi chi tiết.

Các mẫu trong trang đều giả lập. Đã thử riêng 12 phản hồi thật từ Solana RPC và chuyển đổi định dạng trên máy. Chưa xác minh trực tiếp với API Solscan. Trang chạy ngoại tuyến và không cần ví.



### PHẦN 1: CÀI ĐẶT VÀO REPO MỚI (CHỈ LÀM 1 LẦN DUY NHẤT)

1. Mở repo GitHub cần cài ➔ bật **Codespaces**.
2. Dán toàn bộ **khối lệnh cài đặt** (đã tạo ở bước trước) vào Terminal ➔ nhấn **Enter**.
   - **Điểm khác biệt so với trước:** Khối lệnh mới **đã làm sẵn** việc tạo `apply_patch.py`, cấp quyền chạy, và tự thêm đủ `patch.txt`, `failed_patches.txt`, `.patch_backups/` vào `.gitignore` (an toàn không dính dòng).
   - **Bỏ được bước cũ:** Bạn **KHÔNG cần** gõ thêm lệnh `echo "patch.txt" >> .gitignore && rm -f patch.txt` như trước nữa.
3. Bấm **Commit & Push** (gộp `apply_patch.py` và `.gitignore` vào repo). Xong!

---

### PHẦN 2: QUY TRÌNH VÁ HẰNG NGÀY (MẶC ĐỊNH)

Mỗi lần cần vá code từ AI, bạn làm đúng 4 bước y như thói quen cũ:

1. Mở Terminal Codespace, gõ lệnh mở file nháp ➔ **Enter**:
   ```bash
   cat << 'EOF' > patch.txt
   ```
2. Dán toàn bộ đoạn code vá AI trả về ➔ **Enter**.
3. Gõ chữ đóng file ➔ **Enter**:
   ```bash
   EOF
   ```
   *(Lưu ý nhỏ: Nếu đoạn code bạn dán tình cờ chứa sẵn dòng `EOF` đứng một mình — ví dụ khi sửa file `.sh` — thì dùng `cat << 'END_PATCH' > patch.txt` và kết bằng `END_PATCH`).*
4. Gõ lệnh kích hoạt và dọn file nháp ➔ **Enter**:
   ```bash
   python3 apply_patch.py && rm -f patch.txt
   ```

**Điểm mới rất lợi hại ở Bước 4:**
- **Nếu vá thành công 100% (0 lỗi):** `patch.txt` tự bị xóa, `failed_patches.txt` (nếu có từ trước) cũng tự xóa ➔ Bạn kiểm tra lại rồi Commit/Push.
- **Nếu có khối bị lỗi:** Công cụ tự dừng ghi file bị lỗi đó để bảo toàn file, trả mã thoát lỗi nên lệnh `&& rm -f patch.txt` **tạm giữ lại `patch.txt`** (không xóa mất công sức của bạn), đồng thời xuất chi tiết lỗi + gợi ý số dòng vào `failed_patches.txt`.

---

### PHẦN 3: CÁC TÌNH HUỐNG & CHẾ ĐỘ CHẠY KHÁC NHAU

#### Tình huống A — Lần chạy chính báo lỗi (xuất hiện `failed_patches.txt`)
1. Mở `failed_patches.txt` (ở cột bên trái Codespace), copy gửi AI sửa lại khối `[FAIL]` (nhớ **giữ nguyên** các khối `[ROLLBACK]` anh em đi kèm trong đó nếu có).
2. Nạp phần AI vừa sửa vào lại `failed_patches.txt`:
   ```bash
   cat << 'EOF' > failed_patches.txt
   ```
   *(Dán nội dung đã sửa vào ➔ **Enter** ➔ gõ `EOF` ➔ **Enter**)*
3. Chạy vá nốt phần còn thiếu và dọn luôn `patch.txt` cũ:
   ```bash
   python3 apply_patch.py failed_patches.txt && rm -f patch.txt
   ```
   ➔ Khi xanh 100%, cả `failed_patches.txt` lẫn `patch.txt` đều tự động sạch bóng.

#### Tình huống B — Vá `PID.md` hoặc Wave lớn, muốn "chạy thử cho chắc" trước khi ghi thật
- Sau bước nhập xong `patch.txt` (Bước 3), **chưa chạy thật vội**, gõ lệnh test trên RAM:
  ```bash
  python3 apply_patch.py --dry-run
  ```
- Nhìn báo cáo trên màn hình thấy xanh sạch hết rồi mới gõ lệnh chạy thật:
  ```bash
  python3 apply_patch.py && rm -f patch.txt
  ```

#### Tình huống C — Đổi tên/sửa đồng loạt nhiều file phụ thuộc sống còn (chế độ nghiêm ngặt)
- Khi muốn *"hoặc tất cả cùng thành công, hoặc không sửa file nào hết"*:
  ```bash
  python3 apply_patch.py --strict && rm -f patch.txt
  ```

#### Tình huống D — Lỡ chạy vá xong nhưng muốn hủy hết quay về trước đó (trước khi Commit)
- Gõ lệnh Git quay xe ngay lập tức:
  ```bash
  git checkout -- .
  ```
- *(Hoặc lấy lại bản gốc của từng file trong thư mục `.patch_backups/<ngày_giờ>/` nếu muốn khôi phục riêng lẻ).*

---

**Tóm tắt gọn 1 dòng để nhớ:** Cài đặt chỉ dán 1 lần rồi Commit; hằng ngày vẫn `cat << 'EOF' > patch.txt` ➔ dán ➔ `EOF` ➔ `python3 apply_patch.py && rm -f patch.txt`; thấy ca khó dùng `--dry-run` trước, có lỗi thì sửa và chạy `python3 apply_patch.py failed_patches.txt && rm -f patch.txt`.
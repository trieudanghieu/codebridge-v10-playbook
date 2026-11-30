chạy toàn bộ test khi cập nhật code mới ( sử dụng cho app CodeBridge )

Cách 1: Chạy 1 câu lệnh tổng hợp (Chủ động ngay trong Terminal)
Đẻ kích hoạt các file test đã đặt trong thư mục /test/ trên repo github 

Mỗi lần Sếp vừa cập nhật code xong ở một đợt CR mới, chỉ cần chạy đúng 1 dòng lệnh tương ứng cho repo đó:

Kiểm tra toàn bộ Backend (tsc + toàn bộ file test trong tests/):

Bash
npx prisma generate && npm run build && node --test tests/*.test.cjs

(Lưu ý nhỏ: trong Backend có 1 file tests/execution-ledger.test.cjs cần kết nối Redis thật; khi chạy ngay trên container Coolify đang có Redis thì chạy được trọn bộ, còn nếu chạy ở môi trường không có Redis thì bài đó sẽ báo lỗi kết nối Redis).

Kiểm tra toàn bộ Frontend (tsc + toàn bộ file test trong tests/):

Bash
./node_modules/.bin/tsc --noEmit && node --test tests/*.test.cjs

# GIPHY Search cho Premiere Pro

**[Tải bản 1.1.0 (zip, có hướng dẫn)](https://github.com/nhattuan431018/giphy-premiere-panel/releases/latest/download/GiphySearch.zip)**

<p>Tìm GIF và sticker trên GIPHY ngay trong Premiere Pro, bấm hoặc kéo là vào timeline. Đây là extension riêng, không cần cài app nào khác.</p>
<img alt="Bảng GIPHY Search với ô tìm, lưới GIF, nút chỉnh cỡ và số lần lặp" src="anh.png" width="380">
<h2>Cài đặt</h2>
<p>Cần Windows và Premiere Pro 2020 trở lên.</p>
<ol>
<li>Giải nén file zip, chạy <b>2. Cài đặt GIPHY Search.exe</b> rồi bấm <b>OK</b>. Windows hiện bảng cảnh báo thì bấm <b>More info</b>, rồi <b>Run anyway</b>.</li>
<li>Lưu project, tắt hẳn Premiere rồi mở lại.</li>
<li>Trong Premiere, mở <b>Window &gt; Extensions &gt; GIPHY Search</b>.</li>
</ol>
<p>Extension chưa mua chữ ký của Adobe, nên bộ cài bật chế độ cho phép Premiere chạy extension chưa ký (PlayerDebugMode) cho tài khoản Windows đang dùng.</p>
<h2>Lấy API key, chỉ làm một lần</h2>
<ol>
<li>Mở bảng lần đầu, bấm <b>Mở trang lấy key</b>. Trình duyệt mở trang GIPHY Developers.</li>
<li>Đăng ký hoặc đăng nhập tài khoản GIPHY, tạo một key mới, chọn loại <b>API</b> (không phải SDK).</li>
<li>Copy key, dán vào ô trong bảng rồi bấm <b>Lưu và bắt đầu</b>.</li>
</ol>
<p>Mỗi người nên dùng key của mình. Dùng chung thì nhanh hết lượt tìm. Muốn đổi key thì bấm biểu tượng thanh trượt ở góc phải, ngang hàng với GIF và Sticker.</p>
<h2>Cách dùng</h2>
<table>
<tr><th>Muốn</th><th>Làm</th></tr>
<tr><td>Tìm GIF</td><td>Gõ từ khóa, nên gõ tiếng Anh, rồi Enter. Để trống thì hiện GIF đang nổi.</td></tr>
<tr><td>Thêm tại playhead</td><td>Bấm vào GIF. Nó được đặt lên track trống phía trên, không đè clip đang có.</td></tr>
<tr><td>Thả đúng chỗ mình muốn</td><td>Rê chuột lên GIF, chờ hiện viền xanh lá rồi kéo vào timeline. Thả trúng clip có sẵn thì Premiere ghi đè như kéo file bình thường.</td></tr>
<tr><td>Ảnh nền trong</td><td>Bấm <b>Sticker</b> cạnh chữ GIF.</td></tr>
<tr><td>Chỉnh cỡ</td><td>Chọn <b>Vừa khung</b>, <b>1/2</b>, <b>30%</b> hoặc <b>Gốc</b> ở dưới đáy trước khi thêm.</td></tr>
<tr><td>Lặp nhiều lần</td><td>Bấm − và + ở dưới đáy, từ 1 tới 5 lần. Dùng được cả khi bấm lẫn khi kéo. Khi kéo, gặp clip phía sau thì dừng lặp để không đè.</td></tr>
</table>
<p>File tải về nằm trong thư mục <b>GIPHY</b> cạnh file project. Project chưa lưu thì nằm trong <b>Documents\GIPHY</b>. Chuyển project sang máy khác nhớ chép cả thư mục này.</p>
<h2>Lỗi hay gặp</h2>
<table>
<tr><th>Hiện tượng</th><th>Cách xử lý</th></tr>
<tr><td>Không thấy GIPHY Search trong menu</td><td>Tắt hẳn Premiere rồi mở lại. Vẫn không thấy thì chạy lại bộ cài, chọn <b>Yes</b>.</td></tr>
<tr><td>API key không đúng</td><td>Dán lại key, hoặc tạo key mới.</td></tr>
<tr><td>Hết lượt tìm của key</td><td>Đợi một lúc rồi tìm lại.</td></tr>
<tr><td>Đang tải, chờ hiện viền xanh lá rồi kéo lại</td><td>GIF chưa tải xong. Giữ chuột trên GIF tới khi có viền xanh lá.</td></tr>
<tr><td>Đã import nhưng chưa mở sequence nào</td><td>Mở sequence cần dùng rồi bấm lại.</td></tr>
</table>
<h2>Cập nhật và gỡ</h2>
<p>Từ bản 1.1.0, có bản mới thì bảng tự hiện thông báo, bấm <b>Cập nhật</b> là xong. Đang dùng bản 1.0.0 thì tải zip về, chạy lại bộ cài và chọn <b>Yes</b> một lần. Muốn gỡ thì chạy bộ cài, chọn <b>No</b>. GIF đã tải vẫn được giữ lại.</p>
<p>GIF do GIPHY cung cấp và thuộc về người tạo ra nó. Kiểm tra quyền sử dụng trước khi đưa vào video kiếm tiền.</p>

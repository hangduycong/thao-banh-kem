# Hướng dẫn: Thảo Bánh Kem – sửa thông tin, ảnh, mẫu bánh và đưa web lên mạng

Website gồm **file `index.html`** và **thư mục `images/`** (luôn để chung một thư mục). Không cần cài đặt gì.

---

## 1. Sửa thông tin, giá, sản phẩm

1. Mở `index.html` bằng **VS Code** (miễn phí) hoặc Notepad.
2. Tìm dòng `window.CONFIG = {`. **Chỉ sửa trong phần này.**
3. Sửa nội dung **giữa hai dấu nháy đơn** `'...'`, giữ nguyên dấu nháy và dấu phẩy cuối dòng. Giá chỉ ghi số: `250000`.

| Muốn sửa | Tìm và sửa |
| --- | --- |
| Tên tiệm, SĐT, Zalo, nơi nhận hàng | `shop: { name, phone, zalo, pickup: [...] }`. Địa chỉ chi nhánh ở chân trang nằm trong phần HTML `<footer>` |
| Mứt, kẹo bán theo gram | `per100g` = giá 100g, `step` = mỗi lần bấm +/−, `minGram` = mua ít nhất |
| Hộp quà | `boxes: [{ n: 6, maxGram: 900, price: 60000 }]`: số ngăn, sức chứa, giá vỏ hộp |
| Size bánh kem | `sizes: [{ cm: 20, label: '20 cm', guests: '8–12 khách', price: 390000 }]`. **Bắt buộc có `cm`**: bản phác thảo vẽ theo số này |
| Phụ thu theo số tầng | `tierExtra: { 1: 0, 2: 280000, 3: 580000 }` |
| Hình dáng | `shapes`: tròn, vuông, chữ nhật, trái tim, oval, chữ số, vòm, 3D chủ đề. `extra: null` = tiệm báo giá |
| Cốt bánh | `sponges`: bông lan, phô mai/tiramisu, butter cake, red velvet, socola. `color` = màu cốt khi cắt ra |
| Vị nhân | `flavors: [{ name, color }]` |
| Lớp kem phủ | `coats`: kem tươi, kem bơ, fondant, bánh trần, bán trần |
| Hiệu ứng thành bánh | `effects`: trơn, chải lược, vân đá, ombre, quét bay |
| Viền | `borders`: sò, dây thừng, hạt ngọc, sao, bèo, Lambeth, drip, không viền |
| Hoa, trái cây, phụ kiện | `flowerTypes`, `flowerColors`, `fruits`, `accessories` |
| Phong cách chọn nhanh | `styles` (mỗi phong cách có sẵn một bộ viền, hoa, trái cây) |
| Mẫu gợi ý | `presets` |
| Màu kem, màu chữ | `colors`, `textColors`: `hex` là mã màu (lấy ở htmlcolorcodes.com) |

**Quan trọng:** các mục mới có `extra: 0` là **chưa có giá**. Bạn điền phụ thu thật của tiệm (VD fondant, hoa tươi, bảng mica, ảnh in giấy gạo). **Không đổi `id`**, vì `id` quyết định cách vẽ trên bản phác thảo; chỉ sửa `name` và `extra`.
| Trang giới thiệu | `about: { label, title, story, img, points: [...] }`. Chỉ ghi điều đúng với tiệm. Có ảnh gia đình hoặc gian bếp thì đặt tên `images/gioi-thieu.jpg` và ghi vào `img` |
| **Mẫu có sẵn** | `readyCakes: [{ id, name, img, tiers, extra }]`. Xem mục 3 |

> Trang trắng sau khi sửa: thường do thiếu dấu `'` hoặc `,`. Kiểm tra dòng vừa sửa.

---

## 2. Ảnh

- Tên file: **chữ thường, không dấu, không dấu cách**, đuôi `.jpg`. Ví dụ `mau-banh-trai-tim.jpg`, không dùng `banh kem dam cuoi 1.jpg`.
- Mỗi ảnh **dưới 300 KB**, cạnh dài khoảng 900–1200 px. Nén ở **squoosh.app**. Ảnh PNG 8 MB làm web tải mất hàng chục giây trên 4G.
- **Không nhúng ảnh vào code** (dạng `data:image/...;base64`). Nhúng làm file html nặng, không lưu được bộ nhớ đệm, mỗi lần mở trang khách phải tải lại toàn bộ.

| File | Dùng cho |
| --- | --- |
| `hero-banh-cuoi.jpg` | Ảnh lớn đầu trang |
| `banh-cuoi.jpg` | Mục Cưới hỏi |
| `mut-dua-deo.jpg`, `mut-mang-cau.jpg`, `mut-me.jpg`, `mut-chum-ruot.jpg`, `mut-chuoi-xao.jpg`, `keo-khom.jpg`, `keo-me-xung.jpg` | Mứt, kẹo |
| `banh-trung-thu.jpg` | Trung thu |
| `mau-banh-*.jpg` | Mẫu bánh có sẵn |

---

## 3. Đặt bánh kem: hai cách cho khách

**Chọn mẫu có sẵn.** Khách chọn ảnh bánh, tiệm làm **đúng như ảnh**.
- Chỉ dùng **ảnh bánh tiệm tự làm và tự chụp**. Không dùng ảnh lấy trên mạng, ảnh có logo hoặc watermark tiệm khác, ảnh chụp màn hình Facebook, hay ảnh AI tạo ra. Khách chốt theo ảnh đó mà nhận bánh khác là mất uy tín, và dùng ảnh của người khác có thể bị khiếu nại bản quyền.
- Mỗi lần làm xong một chiếc bánh đẹp: chụp nền trơn, ánh sáng tự nhiên, rồi thêm 1 dòng vào `readyCakes`. Sau vài tháng tiệm sẽ có kho mẫu thật.

**Tự thiết kế.** Khách chọn theo 4 bước:
1. **Dáng & cốt:** hình dáng, số tầng, size, cốt bánh, vị nhân.
2. **Kem & viền:** lớp kem phủ, màu từng tầng, hiệu ứng thành bánh, viền.
3. **Trang trí:** phong cách, hoa (kem bơ hoặc tươi, cách xếp, màu), trái cây, phụ kiện (mica, socola, ảnh in giấy gạo, lá vàng, nơ, cốm, tượng).
4. **Chữ & chốt:** chữ ở thân bánh, mặt bánh hoặc **mặt trên của đế bánh**.

Web vẽ bánh theo đúng từng lựa chọn, kèm **mặt cắt** (cốt và nhân) và **hình nhìn từ trên xuống** (chữ trên mặt bánh, mặt đế).
- Khi gửi đơn, khách bấm **"Gửi đơn + ảnh qua Zalo"**. Tiệm nhận ảnh phác thảo đủ 3 góc nhìn kèm thông số, cộng ảnh in giấy gạo và ảnh mẫu riêng nếu có.
- Tiệm nên **gọi xác nhận** trước khi làm.

**Dùng ảnh chụp đồ trang trí thật (khuyên làm).** Bản phác thảo đang vẽ dâu, việt quất, nho, xoài, hoa hồng, macaron, tượng bằng hình vẽ chi tiết. Để giống hệt đồ tiệm dùng:
1. Chụp từng món thật trên nền trơn, nhìn hơi chếch từ trên xuống, ánh sáng tự nhiên.
2. Xóa nền ở **remove.bg** hoặc Canva, lưu thành **PNG nền trong suốt**, khoảng 300×300 px.
3. Bỏ vào thư mục `images/deco/`, rồi ghi tên file vào `decorPhotos` trong CONFIG, ví dụ `strawberry: 'images/deco/dau-tay.png'`.

Món nào có ảnh, bản phác thảo sẽ dùng ảnh thật. Món nào chưa có thì vẫn dùng hình vẽ.

---

## 4. Đưa web lên mạng (miễn phí)

1. Vào **app.netlify.com/drop**, kéo **cả thư mục** (chứa `index.html` và `images/`) vào.
2. Đổi tên site: **Site configuration → Change site name**, ví dụ `thaobanhkem.netlify.app`.
3. Có tên miền riêng: **Domain management → Add a domain**.
4. Có tên miền rồi thì sửa thẻ `og:image` đầu file thành link đầy đủ, ví dụ `https://thaobanhkem.vn/images/hero-banh-cuoi.jpg`. Khi đó, gửi link qua Zalo hoặc Facebook sẽ hiện kèm ảnh bánh.

---

## 5. Nhận đơn tự động về Google Sheets (tùy chọn)

1. Tạo Google Sheet → **Tiện ích mở rộng → Apps Script**, dán:

```javascript
function doPost(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet(), sh = ss.getSheets()[0];
  var d = JSON.parse(e.postData.contents), c = d.customer || {};
  sh.appendRow([new Date(), d.code, c.name, "'" + c.phone, c.ship, c.date, d.total, d.text]);
  // Danh sách khách hàng: mỗi SĐT một dòng, tự cập nhật sau mỗi đơn
  var kh = ss.getSheetByName('Khách hàng') || ss.insertSheet('Khách hàng');
  if (kh.getLastRow() === 0) kh.appendRow(['SĐT', 'Tên', 'Địa chỉ', 'Số đơn', 'Tổng đã mua', 'Đơn gần nhất', 'Lần đặt gần nhất']);
  var phone = String(c.phone || '').replace(/\D/g, ''), rows = kh.getDataRange().getValues(), r = -1;
  for (var i = 1; i < rows.length; i++) if (String(rows[i][0]).replace(/\D/g, '') === phone) { r = i + 1; break; }
  if (r < 0) kh.appendRow(["'" + phone, c.name, c.addr || '', 1, d.total || 0, d.code, new Date()]);
  else { var o = rows[r - 1]; kh.getRange(r, 2, 1, 6).setValues([[c.name, c.addr || o[2], Number(o[3] || 0) + 1, Number(o[4] || 0) + (d.total || 0), d.code, new Date()]]); }
  MailApp.sendEmail('EMAIL-CUA-TIEM@gmail.com', 'Đơn mới ' + d.code + ' – ' + c.name + ' ' + c.phone, d.text);
  return ContentService.createTextOutput('ok');
}
```

2. **Triển khai → Ứng dụng web**, chọn "Thực thi dưới dạng: Tôi", "Người có quyền truy cập: Bất kỳ ai". Chép link kết thúc bằng `/exec`.
3. Dán link vào `orderWebhook: '...'` trong CONFIG.

> **Không dán API key** (Gemini, OpenAI...) vào file html. Ai mở web cũng xem được key và có thể dùng tiền của tiệm.

---

## 6. Trước khi chia sẻ link
- [ ] Bấm thử nút Gọi và nút Zalo trên điện thoại
- [ ] Đặt thử 1 bánh tự thiết kế, 1 bánh theo mẫu, 1 hộp mứt
- [ ] Ảnh mẫu có sẵn đều là bánh tiệm tự làm
- [ ] Giá size, phụ thu, trang trí đúng giá tiệm

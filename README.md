# AI Pose Coach

So sánh tư thế tập luyện của bạn với **tư thế mẫu** theo thời gian thực qua camera. App vẽ khung xương, chồng bóng mờ tư thế mẫu lên người tập, chấm điểm từng góc khớp và gợi ý cách sửa.

- **Dùng ngay:** https://vbosolution.github.io/ai-pose-coach/
- Chạy hoàn toàn trên trình duyệt (MediaPipe Pose). Hình ảnh camera **không gửi lên máy chủ nào**.
- Phiên bản hiện ở góc phải màn hình (ví dụ `v0.2.1`).

---

## Mục lục
1. [Bắt đầu nhanh](#1-bắt-đầu-nhanh)
2. [Đặt camera đúng cách](#2-đặt-camera-đúng-cách)
3. [Nguồn hình: camera hoặc video](#3-nguồn-hình-camera-hoặc-video)
4. [Chọn mẫu](#4-chọn-mẫu)
5. [Đọc màn hình tập](#5-đọc-màn-hình-tập)
6. [Bảng chỉ số](#6-bảng-chỉ-số)
7. [Điểm, thời gian giữ đúng và calo](#7-điểm-thời-gian-giữ-đúng-và-calo)
8. [Tạo mẫu mới](#8-tạo-mẫu-mới)
9. [Quản lý mẫu: xuất, nhập, xóa](#9-quản-lý-mẫu-xuất-nhập-xóa)
10. [Thư viện mẫu dùng chung](#10-thư-viện-mẫu-dùng-chung-templatesjson)
11. [Cấu trúc file mẫu (JSON)](#11-cấu-trúc-file-mẫu-json)
12. [Xử lý sự cố](#12-xử-lý-sự-cố)
13. [Giới hạn hiện tại](#13-giới-hạn-hiện-tại)
14. [Dành cho tester: báo lỗi](#14-dành-cho-tester-báo-lỗi)

---

## 1. Bắt đầu nhanh
1. Mở link ở trên bằng Chrome, Edge hoặc Safari (điện thoại hay máy tính đều được).
2. Bấm **Bật camera** và cho phép trình duyệt dùng camera.
3. Chọn mẫu, ví dụ **Plank cẳng tay**.
4. Đặt máy nghiêng so với người (xem mục 2) và vào tư thế.
5. Nhìn màu của khung xương và đọc gợi ý để chỉnh dần cho đến khi tất cả chuyển xanh.

> Lần đầu mở app cần tải mô hình (khoảng vài MB). Thông báo "Đang tải mô hình…" sẽ hiện trong vài giây.

Bấm nút **? Hướng dẫn** trong app bất cứ lúc nào để xem tóm tắt các bước này. Bản tóm tắt cũng tự hiện ở lần đầu bạn mở app.

## 2. Đặt camera đúng cách
App đo góc trên ảnh 2D, nên vị trí đặt máy quyết định độ chính xác.

| Nên | Không nên |
|---|---|
| Quay **nghiêng 90°** so với người tập | Quay chính diện hoặc chéo góc |
| Máy đặt **ngang hông**, cách **~2 m** | Máy đặt quá cao hoặc chĩa từ trên xuống |
| Thấy trọn **từ đầu tới chân** trong khung | Bị cắt mất bàn chân hoặc đầu |
| Đủ sáng, nền gọn | Ngược sáng, quần áo trùng màu nền |
| Chỉ một người trong khung | Nhiều người cùng lúc |

App tự chọn **bên người nhìn rõ hơn** (trái hoặc phải) và tự nhận **hướng quay mặt**, nên bạn quay sang bên nào cũng được.

## 3. Nguồn hình: camera hoặc video
- **Bật camera:** dùng camera trước, hình được **lật như gương** để bạn dễ tự chỉnh.
- **Mở video:** chọn một video quay sẵn từ máy. Video tự lặp lại và **không lật gương**. Cách này tiện để thử, so sánh trước/sau, hoặc để huấn luyện viên chấm bài của học viên.

Mỗi lần đổi nguồn hình, điểm và thời gian được đặt lại từ đầu.

## 4. Chọn mẫu
Chọn ở ô **Mẫu**. Danh sách gồm:
- **Mẫu có sẵn:** Plank cẳng tay, Ngồi tựa tường (wall sit).
- **Mẫu dùng chung** trong file `templates.json` của repo (xem mục 10).
- **Mẫu bạn tự tạo hoặc nhập:** có dấu **★** phía trước.

Đổi mẫu thì điểm và thời gian được đặt lại.

## 5. Đọc màn hình tập
Trên hình camera có hai lớp:

- **Bóng mờ trắng, nét dày:** tư thế mẫu được dựng theo **đúng chiều dài tay, thân, chân của bạn** và neo tại điểm chạm sàn (khuỷu tay với Plank, cổ chân với Wall sit). Phần thân bạn lệch khỏi bóng mờ là phần cần chỉnh.
- **Khung xương của bạn, nét mảnh:** mỗi đoạn xương có màu theo chỉ số liên quan:
  - 🟢 **Xanh:** trong dung sai.
  - 🟡 **Vàng:** lệch từ 1 đến 2 lần dung sai.
  - 🔴 **Đỏ:** lệch hơn 2 lần dung sai.
  - ⚪ **Trắng:** đoạn này không được chấm trong mẫu hiện tại, hoặc bạn chưa vào tư thế.

**Dòng thông báo** dưới hình cho biết trạng thái:

| Thông báo | Ý nghĩa |
|---|---|
| Không thấy người trong khung hình | Mô hình không tìm thấy ai |
| Chưa thấy đủ cơ thể… | Một khớp bị che hoặc ra ngoài khung → lùi máy ra, quay nghiêng |
| Vào tư thế "…" | Độ nghiêng thân lệch mẫu quá **35°**: bạn chưa vào tư thế nên app chưa chấm |
| *Gợi ý sửa (…°)* | Lỗi nặng nhất đang mắc, kèm số độ bị lệch |
| Tốt lắm, giữ nguyên! | Không còn chỉ số nào ở mức đỏ |

## 6. Bảng chỉ số
Mỗi dòng là một góc được chấm, gồm 4 cột:
- **Chỉ số:** tên góc.
- **Mẫu:** góc chuẩn ± dung sai.
- **Bạn:** góc hiện tại của bạn (tô màu theo mức lệch).
- **Gợi ý:** ✓ nếu đạt, hoặc cách sửa kèm số độ lệch.

App có thể đo 8 chỉ số. Mỗi mẫu chỉ chấm những chỉ số có trọng số lớn hơn 0:

| Mã | Chỉ số | Cách đo |
|---|---|---|
| `body` | Thẳng hàng vai–hông–gót | Góc tại hông giữa vai và cổ chân (180° = thẳng) |
| `hip` | Góc hông | Vai–hông–gối |
| `knee` | Gối | Hông–gối–cổ chân |
| `elbow` | Khuỷu tay | Vai–khuỷu–cổ tay |
| `arm` | Nách | Khuỷu–vai–hông |
| `neck` | Cổ | Tai–vai–hông |
| `torso` | Độ nghiêng thân | Đoạn vai→hông so với phương thẳng đứng |
| `uarm` | Cánh tay trên | Đoạn vai→khuỷu so với phương thẳng đứng |

Góc **có dấu**, nên app phân biệt được hai hướng sai. Ví dụ với Plank: vai–hông–gót đo được **lớn hơn 180°** là *hông võng*, **nhỏ hơn 180°** là *hông nhô cao*.

## 7. Điểm, thời gian giữ đúng và calo
- **Điểm /100:** trung bình có trọng số của các chỉ số. Một chỉ số được điểm tối đa khi lệch trong dung sai, điểm giảm dần và về 0 khi lệch từ 3 lần dung sai trở lên.
- **Giữ đúng X s / Y s:** Y là tổng thời gian bạn ở trong tư thế. X chỉ tính những giây có **điểm ≥ 75** và **không có chỉ số đỏ**.
- **≈ kcal:** ước tính theo công thức MET, **chỉ tính thời gian giữ đúng**:
  `kcal = MET × 3,5 × cân nặng (kg) / 200 × số phút giữ đúng`
  - Nhập **Cân nặng** cho đúng (mặc định 60 kg).
  - MET là hệ số cường độ của từng mẫu (Plank 3,8; Wall sit 3,5).
  - Đây là **ước tính**, không phải số đo thật. Camera không đo được năng lượng tiêu hao hay mức hoạt động của cơ.

## 8. Tạo mẫu mới
Có 2 cách:

**a) + Từ ảnh**
1. Bấm **+ Từ ảnh** và chọn ảnh, hoặc chụp mới trên điện thoại.
2. App nhận diện khung xương và hiện bản xem trước, kèm bảng các góc đo được.
3. Nhập **Tên mẫu** và **MET** (mặc định 3,8), rồi bấm **Lưu mẫu**.

**b) + Từ khung hình**
1. Bật camera hoặc mở video, rồi để người mẫu vào đúng tư thế chuẩn.
2. Bấm **+ Từ khung hình**: app lấy ngay tư thế đang thấy làm mẫu.
3. Đặt tên và lưu như cách a. Cách này tiện để **huấn luyện viên tạo mẫu ngay tại chỗ**.

**Mẹo để có mẫu tốt:**
- Ảnh chụp **nghiêng 90°**, thấy rõ từ đầu tới chân, người mẫu làm **chuẩn kỹ thuật**.
- Nếu thấy cảnh báo "⚠ Một số khớp bị che hoặc mờ", nên chụp lại.
- **Điểm neo** (chỗ bóng mờ bám vào người tập) được chọn tự động là **khớp thấp nhất** trong ảnh, thường là điểm chạm sàn.
- Mẫu mới dùng **dung sai và trọng số mặc định**. Để chấm chuẩn hơn, hãy xuất JSON và chỉnh lại (mục 11).
- Bỏ trống tên thì mẫu được đặt tên theo ngày giờ tạo.

## 9. Quản lý mẫu: xuất, nhập, xóa
- **Mẫu bạn tạo được lưu ở đâu:** trong bộ nhớ của trình duyệt trên máy đó (localStorage). Đổi máy, đổi trình duyệt, hoặc xóa dữ liệu trình duyệt thì mẫu sẽ mất. Vì vậy nên **xuất JSON** để sao lưu.
- **Xuất JSON:** tải mẫu đang chọn về thành file `.json`.
- **Nhập JSON:** nạp file `.json`. File có thể chứa một mẫu hoặc một mảng nhiều mẫu. Mẫu nhập vào có dấu ★.
  - Nếu đã có mẫu ★ **trùng tên**, mẫu nhập vào sẽ bị **bỏ qua**. Muốn thay thì xóa mẫu cũ trước, hoặc đổi `name` trong file.
- **Xóa:** chỉ xóa được mẫu ★. App hỏi xác nhận trước khi xóa.

## 10. Thư viện mẫu dùng chung (`templates.json`)
File `templates.json` ở thư mục gốc của repo là một **mảng** các mẫu (đúng định dạng file xuất ra). App tự nạp file này khi mở, nên mọi tester đều thấy cùng một bộ mẫu.

Cách thêm mẫu vào thư viện chung:
1. Tạo mẫu trong app, chỉnh xong thì **Xuất JSON**.
2. Dán nội dung đó vào mảng trong `templates.json` (các mẫu cách nhau bằng dấu phẩy), rồi commit lên nhánh `main`.
3. Khoảng 1 phút sau, GitHub Pages cập nhật. Tester chỉ cần tải lại trang.

> Nếu bạn mở trực tiếp file `index.html` trên máy (`file://`), `templates.json` không được nạp. Hãy chạy qua web server (ví dụ `npx serve`) hoặc dùng link GitHub Pages.

## 11. Cấu trúc file mẫu (JSON)
```json
{
 "name": "Plank cẳng tay",
 "met": 3.8,
 "anchor": "el",
 "pose": {
  "ear": [1.296, -0.38], "sh": [0.96, -0.281], "el": [0.96, 0.619], "wr": [1.76, 0.619],
  "hip": [0, 0], "kn": [-1.056, 0.309], "an": [-2.111, 0.619]
 },
 "tol": { "body": 8, "knee": 10, "elbow": 15, "uarm": 10, "neck": 15, "torso": 20 },
 "w":   { "body": 0.35, "knee": 0.1, "elbow": 0.1, "uarm": 0.15, "neck": 0.1, "torso": 0.2 }
}
```

| Trường | Ý nghĩa |
|---|---|
| `name` | Tên hiển thị |
| `met` | Hệ số MET để ước tính calo |
| `anchor` | Khớp neo của bóng mờ: `ear` tai, `sh` vai, `el` khuỷu, `wr` cổ tay, `hip` hông, `kn` gối, `an` cổ chân |
| `pose` | Tọa độ `[x, y]` của 7 khớp. Gốc tọa độ ở hông, đơn vị là chiều dài thân (vai–hông), người **quay mặt sang phải**, trục y hướng xuống |
| `tol` | Dung sai (độ) cho từng chỉ số. Thiếu thì app dùng mặc định |
| `w` | Trọng số từng chỉ số. **Chỉ số không có trong `w` (hoặc bằng 0) thì không được chấm** |

Góc chuẩn **không lưu trong file**: app tự tính từ `pose`.

**Gợi ý khi chỉnh:**
- Tăng `w` cho lỗi quan trọng nhất của bài, ví dụ `body` với Plank, `knee` và `hip` với Squat.
- Giảm `tol` để chấm khắt khe hơn, tăng `tol` cho người mới tập.
- `torso` còn dùng để nhận biết khi nào người tập đã vào tư thế (lệch không quá 35°), nên giữ `w.torso` lớn hơn 0.

## 12. Xử lý sự cố
| Hiện tượng | Cách xử lý |
|---|---|
| Không bật được camera | Cho phép quyền camera trong cài đặt trình duyệt. Camera chỉ chạy qua **https** (link GitHub Pages đã là https). Tắt các app khác đang dùng camera. |
| Kẹt ở "Đang tải mô hình…" | Kiểm tra mạng (cần truy cập cdn.jsdelivr.net và storage.googleapis.com), rồi tải lại trang. |
| Khung xương rung hoặc nhảy | Tăng ánh sáng, mặc đồ tương phản với nền, đứng xa hơn một chút. |
| Luôn báo "Vào tư thế…" | Sai mẫu, hoặc camera chưa đặt nghiêng. Kiểm tra lại mục 2. |
| Góc đo sai rõ rệt | Camera chéo góc hoặc đặt quá cao. Đặt lại ngang hông, nghiêng 90°. |
| Mẫu tự tạo biến mất | Bạn đã đổi trình duyệt hoặc xóa dữ liệu trình duyệt. Hãy nhập lại từ file JSON đã xuất. |
| Không thấy bản mới | Tải lại trang (Ctrl+F5 trên máy tính), rồi đối chiếu số phiên bản ở góc phải. |
| Chạy chậm trên máy yếu | Đóng bớt tab. App tự chuyển sang CPU nếu GPU không dùng được. |

## 13. Giới hạn hiện tại
- Đo trên ảnh **2D** từ một camera, nên phụ thuộc nhiều vào góc đặt máy.
- Chỉ theo dõi **một người** và **một bên cơ thể** (bên nhìn rõ hơn).
- Hiện hỗ trợ tốt **tư thế tĩnh** (giữ). Động tác có chuyển động (squat, hít đất…) chưa đếm số lần.
- Calo chỉ là **ước tính** theo MET.
- App không thay thế huấn luyện viên hoặc chuyên gia y tế. Nếu thấy đau, hãy dừng tập.

## 14. Dành cho tester: báo lỗi
Khi báo lỗi, vui lòng gửi kèm:
1. **Số phiên bản** (góc phải màn hình, ví dụ `v0.2.1`).
2. **Thiết bị và trình duyệt** (ví dụ: iPhone 13 / Safari, Samsung A54 / Chrome).
3. **Mẫu đang dùng** và mô tả bạn đã làm gì, app phản hồi thế nào.
4. **Ảnh chụp màn hình hoặc quay màn hình** nếu có thể.
5. Nếu lỗi liên quan tới mẫu tự tạo: gửi kèm **file JSON đã xuất**.

Gửi qua tab **Issues** của repo: https://github.com/vbosolution/ai-pose-coach/issues

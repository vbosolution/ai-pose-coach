# AI Pose Coach

So sánh tư thế tập luyện của bạn với **tư thế mẫu** theo thời gian thực qua camera. App vẽ khung xương toàn thân, chồng bóng mờ tư thế mẫu lên người tập, chấm điểm từng góc khớp (cả bên trái lẫn bên phải), đọc gợi ý bằng giọng nói, và cho phép **điều khiển từ xa bằng tư thế tay**.

- **Dùng ngay:** https://vbosolution.github.io/ai-pose-coach/
- Chạy hoàn toàn trên trình duyệt (MediaPipe Pose). Hình ảnh camera **không gửi lên máy chủ nào**.
- Phiên bản hiện ở góc phải màn hình (ví dụ `v0.5.0`).

---

## Mục lục
1. [Bắt đầu nhanh](#1-bắt-đầu-nhanh)
2. [Đặt camera đúng cách](#2-đặt-camera-đúng-cách)
3. [Nguồn hình: camera hoặc video](#3-nguồn-hình-camera-hoặc-video)
4. [Chọn mẫu](#4-chọn-mẫu)
5. [Đọc màn hình tập](#5-đọc-màn-hình-tập)
6. [Khu vực đo](#6-khu-vực-đo)
7. [Điểm, thời gian giữ đúng và calo](#7-điểm-thời-gian-giữ-đúng-và-calo)
8. [Điều khiển từ xa bằng tư thế tay](#8-điều-khiển-từ-xa-bằng-tư-thế-tay)
9. [Giọng nói và màn hình luôn sáng](#9-giọng-nói-và-màn-hình-luôn-sáng)
10. [Tạo mẫu mới](#10-tạo-mẫu-mới)
11. [Quản lý mẫu: xuất, nhập, xóa](#11-quản-lý-mẫu-xuất-nhập-xóa)
12. [Thư viện mẫu dùng chung](#12-thư-viện-mẫu-dùng-chung-templatesjson)
13. [Cấu trúc file mẫu (JSON)](#13-cấu-trúc-file-mẫu-json)
14. [Xử lý sự cố](#14-xử-lý-sự-cố)
15. [Giới hạn hiện tại](#15-giới-hạn-hiện-tại)
16. [Dành cho tester: báo lỗi](#16-dành-cho-tester-báo-lỗi)

---

## 1. Bắt đầu nhanh
1. Mở link ở trên bằng Chrome, Edge hoặc Safari (điện thoại hay máy tính đều được).
2. Bấm **Bật camera** và cho phép trình duyệt dùng camera.
3. Chọn mẫu, ví dụ **Plank cẳng tay**.
4. Đặt máy sao cho thấy trọn người (xem mục 2) và vào tư thế.
5. Nhìn màu của khung xương và nghe hoặc đọc gợi ý để chỉnh dần cho đến khi tất cả chuyển xanh.

> Lần đầu mở app cần tải mô hình (khoảng vài MB). Thông báo "Đang tải mô hình…" sẽ hiện trong vài giây.

Phần **Cách dùng** nằm ngay dưới khu vực tập, có 4 bước và hình minh họa 5 lệnh tay. Bấm nút **Cách dùng** ở góc trên để nhảy tới.

## 2. Đặt camera đúng cách
App đo góc khớp trong **không gian 3D**, nên bạn có thể quay **chính diện, nghiêng hoặc chéo góc**. Tuy vậy, góc đặt máy vẫn ảnh hưởng tới độ chính xác:

| Nên | Không nên |
|---|---|
| Thấy trọn **từ đầu tới chân** trong khung | Bị cắt mất bàn chân hoặc đầu |
| Máy đặt **ngang hông**, cách **~2 m** | Máy đặt quá cao hoặc chĩa từ trên xuống |
| Chọn góc **thấy rõ khớp cần chấm**: nghiêng cho Plank/Squat (thấy độ võng hông, góc gối), chính diện cho bài dang tay/chân | Góc làm khớp quan trọng bị thân người che |
| Đủ sáng, nền gọn | Ngược sáng, quần áo trùng màu nền |
| Chỉ một người trong khung | Nhiều người cùng lúc |

Khớp nào bị che (ví dụ tay phía xa khi quay nghiêng) sẽ được vẽ **mờ** và **không được chấm**. App chỉ chấm những bên nhìn thấy rõ.

## 3. Nguồn hình: camera hoặc video
- **Bật camera:** mặc định dùng camera trước, hình được **lật như gương** để bạn dễ tự chỉnh.
- **Đổi camera:** chuyển giữa camera trước và camera sau. Camera sau thường nét hơn và nhìn rộng hơn, hợp khi bạn đứng xa và nghe gợi ý bằng giọng nói. Hình từ camera sau không lật gương.
- **Mở video:** chọn một video quay sẵn từ máy. Video tự lặp lại và không lật gương. Cách này tiện để thử, so sánh trước/sau, hoặc để huấn luyện viên chấm bài của học viên.

Mỗi lần đổi nguồn hình, điểm và thời gian được đặt lại từ đầu.

## 4. Chọn mẫu
Chọn ở ô **Mẫu**, hoặc dùng tay ra lệnh (mục 8). Danh sách chia 3 nhóm:
- **Có sẵn:** 11 bài cơ bản (bảng dưới).
- **🌐 Cộng đồng:** mẫu do người dùng đề xuất và đã được duyệt, nằm trong file `templates.json` của repo (xem mục 12).
- **★ Của tôi:** mẫu bạn tự tạo, nhập từ file hoặc nhận qua link chia sẻ. Chỉ lưu trên máy bạn.

| Bài có sẵn | Nhóm | Chỉ số chấm chính | Góc đặt máy nên dùng |
|---|---|---|---|
| Plank cẳng tay | Core | Thẳng hàng vai–hông–gót, vai trên khuỷu | Nghiêng |
| Plank thẳng tay | Core | Thẳng hàng vai–hông–gót, tay duỗi thẳng | Nghiêng |
| Plank nghiêng (chống tay phải) | Core, cơ liên sườn | Thẳng hàng vai–hông–gót (hông không tụt) | Chính diện |
| Ngồi tựa tường (wall sit) | Chân | Hông và gối 90°, lưng thẳng đứng | Nghiêng |
| Squat giữ | Chân, mông | Gối, hông, độ đổ thân | Nghiêng |
| Lunge giữ (chân trái trước) | Chân | Gối trước 90°, thân thẳng | Nghiêng |
| Cầu mông (glute bridge) | Mông, lưng dưới | Hông mở thẳng hàng vai–gối, gối ~90° | Nghiêng |
| Tư thế thuyền (boat) | Core | Góc hông chữ V, chân duỗi | Nghiêng |
| Chiến binh II (warrior II) | Yoga, chân | Gối trước 90°, tay dang ngang | Chính diện |
| Tư thế cây (tree) | Yoga, thăng bằng | Chân trụ thẳng, gối co mở sang bên, tay trên đầu | Chính diện |
| Chó úp mặt (downward dog) | Yoga | Góc hông chữ V ngược, tay và chân duỗi | Nghiêng |

Các mẫu có sẵn được dựng bằng mô hình 3D theo kỹ thuật chuẩn của từng bài. Huấn luyện viên có thể tạo mẫu riêng sát với học viên hơn (mục 10).

Đổi mẫu thì điểm và thời gian được đặt lại.

**Bài tập lệch hai bên** (ví dụ lunge chân trái trước): app tự nhận khi bạn làm **đối xứng** (chân phải trước) và chấm theo mẫu đã lật trái–phải, không cần tạo thêm mẫu.

## 5. Đọc màn hình tập
Trên hình camera có hai lớp:

- **Bóng mờ trắng, nét dày:** tư thế mẫu được dựng theo **đúng chiều dài tay, thân, chân của bạn**, **tự xoay theo hướng bạn đứng**, và neo tại điểm chạm sàn (khuỷu tay với Plank, cổ chân với Wall sit). Phần thân bạn lệch khỏi bóng mờ là phần cần chỉnh.
- **Khung xương toàn thân của bạn, nét mảnh:** mỗi đoạn xương có màu theo chỉ số liên quan:
  - 🟢 **Xanh:** trong dung sai.
  - 🟡 **Vàng:** lệch từ 1 đến 2 lần dung sai.
  - 🔴 **Đỏ:** lệch hơn 2 lần dung sai.
  - ⚪ **Trắng:** đoạn này không được chấm trong mẫu hiện tại, hoặc bạn chưa vào tư thế.
  - **Mờ:** khớp bị che hoặc nhìn không rõ.

**Dòng thông báo** dưới hình cho biết trạng thái:

| Thông báo | Ý nghĩa |
|---|---|
| Không thấy người trong khung hình | Mô hình không tìm thấy ai |
| Chưa thấy đủ cơ thể… | Không thấy rõ vai–hông–gối–cổ chân của ít nhất một bên → lùi máy ra |
| Vào tư thế "…" | Độ nghiêng thân lệch mẫu quá **35°**: bạn chưa vào tư thế nên app chưa chấm |
| *Gợi ý sửa (…°)* | Lỗi nặng nhất đang mắc, kèm bên (trái/phải) và số độ bị lệch |
| Tốt lắm, giữ nguyên! | Không còn chỉ số nào ở mức đỏ |

**Dòng chữ lớn trên hình** hiện lệnh tay đang được nhận, kèm thanh tiến trình, và lúc đếm ngược khi chụp mẫu.

## 6. Khu vực đo
**Trên hình camera** (đọc được khi đứng xa): điểm tư thế ở góc trái, số giây giữ đúng ở góc phải, và lỗi cần sửa nhất ở dải chữ lớn phía dưới.

**Bảng bên cạnh** (hoặc bên dưới trên điện thoại):
- **Điểm tư thế** cỡ lớn: xanh khi từ 75 điểm và không có chỉ số đỏ, vàng khi 50–74 hoặc còn chỉ số đỏ, đỏ khi dưới 50.
- **Thanh giữ đúng**: phần trăm thời gian giữ đúng trên tổng thời gian ở trong tư thế, kèm calo ước tính.
- **Mỗi chỉ số là một thanh độ lệch.** Vạch giữa thanh là góc mẫu. Vùng xanh ở giữa là trong dung sai, hai bên là vàng (lệch tới 2 lần dung sai) rồi đỏ. Chấm tròn cho biết bạn đang ở đâu: lệch sang trái là góc nhỏ hơn mẫu, sang phải là lớn hơn. Bên phải tên chỉ số là cách sửa (hoặc "Đạt"); dòng nhỏ bên dưới ghi góc mẫu, góc của bạn và số độ lệch.

App đo 8 loại chỉ số trong 3D. Mỗi mẫu chỉ chấm những chỉ số có trọng số lớn hơn 0:

| Mã | Chỉ số | Cách đo | Hai bên |
|---|---|---|---|
| `body` | Thẳng hàng vai–hông–gót | Góc tại hông giữa vai và cổ chân. **>180°** = hông võng về phía ngực, **<180°** = hông nhô về phía lưng | — |
| `hip` | Hông | Vai–hông–gối | ✓ |
| `knee` | Gối | Hông–gối–cổ chân (180° = duỗi thẳng) | ✓ |
| `elbow` | Khuỷu tay | Vai–khuỷu–cổ tay | ✓ |
| `arm` | Nách | Khuỷu–vai–hông (độ mở tay so với thân) | ✓ |
| `uarm` | Cánh tay trên | Vai→khuỷu so với phương thẳng đứng (0° = chỉ xuống đất) | ✓ |
| `neck` | Cổ | Đầu so với trục thân. **<180°** = cúi về phía ngực, **>180°** = ngửa ra sau | — |
| `torso` | Độ nghiêng thân | Trục hông→vai so với phương thẳng đứng (0° = đứng thẳng, 90° = nằm ngang) | — |

Với khớp có hai bên, khi chỉ thấy rõ một bên thì app chỉ chấm bên đó.

## 7. Điểm, thời gian giữ đúng và calo
- **Điểm /100:** trung bình có trọng số của các chỉ số. Một chỉ số được điểm tối đa khi lệch trong dung sai, điểm giảm dần và về 0 khi lệch từ 3 lần dung sai trở lên. Với khớp hai bên, trọng số được chia đều cho các bên nhìn thấy.
- **Giữ đúng X s / Y s:** Y là tổng thời gian bạn ở trong tư thế. X chỉ tính những giây có **điểm ≥ 75** và **không có chỉ số đỏ**.
- **≈ kcal:** ước tính theo công thức MET, **chỉ tính thời gian giữ đúng**:
  `kcal = MET × 3,5 × cân nặng (kg) / 200 × số phút giữ đúng`
  - Nhập **Cân nặng** cho đúng (mặc định 60 kg).
  - MET là hệ số cường độ của từng mẫu (plank và tư thế thuyền 2,8 — mã 02024; squat, lunge, wall sit, cầu mông 3,0 — mã 02056; yoga 2,3 — mã 02150), lấy theo bảng tra [Compendium of Physical Activities 2024](https://pacompendium.com/conditioning-exercise).
  - Đây là **ước tính**, không phải số đo thật. Camera không đo được năng lượng tiêu hao hay mức hoạt động của cơ.

## 8. Điều khiển từ xa bằng tư thế tay
Khi điện thoại đặt xa, bạn ra lệnh bằng cách **đứng thẳng** và **giữ tư thế tay khoảng 1 giây**. Trong lúc giữ, trên hình hiện tên lệnh và thanh tiến trình. Khi lệnh được thực hiện, app báo ✓ và đọc thành tiếng.

| Tư thế tay | Lệnh |
|---|---|
| 🙌 **Hai tay giơ cao quá đầu** | **Bắt đầu hiệp mới:** đọc kết quả hiệp vừa rồi (giữ đúng bao nhiêu giây), rồi đặt lại thời gian |
| 👉 **Chỉ tay phải giơ cao** (tay trái để thấp) | **Mẫu tiếp theo** trong danh sách |
| 👈 **Chỉ tay trái giơ cao** (tay phải để thấp) | **Mẫu trước** |
| 🤸 **Dang thẳng hai tay ngang vai (chữ T)** | **Chụp mẫu:** đếm ngược 3 giây (bạn vào tư thế chuẩn), rồi lưu thành mẫu mới tên "Mẫu giờ:phút:giây" và chọn luôn mẫu đó |
| ❌ **Chéo hai tay chữ X trước ngực** (giữ **2 giây**) | **Tắt camera:** đọc kết quả hiệp, tắt camera và chế độ giữ màn hình sáng. Muốn tập tiếp thì bấm **Bật camera** |

"Trái/phải" là **tay trái/phải của bạn**, không phải bên trái/phải của màn hình.

**Lệnh tay không trùng với động tác tập.** App dùng 5 lớp chặn:
1. **Đứng thẳng, hai chân duỗi, bàn chân gần nhau.** Hầu hết bài tập có tư thế chân khác hẳn (gối co, chân dang rộng, nằm, chống tay), nên giơ tay trong lúc tập không bị coi là lệnh. Ví dụ: Chiến binh II có tay dang ngang như chữ T nhưng chân dang rộng và gối co; tư thế Cây có tay giơ quá đầu nhưng một chân co.
2. **Tay phải đứng yên khi giữ lệnh.** Nếu cổ tay di chuyển nhanh hơn 0,8 m/giây, app đếm lại từ đầu. Động tác có nhịp như jumping jack hay đẩy tạ qua đầu chỉ lướt qua tư thế lệnh, nên không kích hoạt.
3. **Không phải đang tập một bài trong thư viện.** Nếu tư thế khớp với bất kỳ mẫu nào (từ 85 điểm), app không coi đó là lệnh. Khi bạn đang tập đúng mẫu đang chọn (từ 60 điểm), lệnh tay tạm tắt hẳn.
4. **Giữ đủ thời gian:** 1,2 giây cho lệnh thường, 2 giây cho lệnh tắt camera.
5. **Khóa sau mỗi lệnh:** phải hạ tay xuống thì mới ra lệnh tiếp được, tránh lặp lệnh.
- App dùng tư thế cả cánh tay (cổ tay so với đầu và vai) chứ không dùng cử chỉ ngón tay, vì đứng xa 2–3 m thì bàn tay trong khung hình quá nhỏ để nhận dạng chính xác.

## 9. Giọng nói và màn hình luôn sáng
- **🔊 Giọng nói (bật/tắt):** khi bật, app đọc lỗi nặng nhất (ví dụ "Gối gập quá, duỗi bớt, bên trái") khoảng 4–8 giây một lần, và khen "Tốt lắm, giữ nguyên" khi bạn làm đúng. App cũng đọc thông báo khi nhận lệnh tay. Lựa chọn bật/tắt được ghi nhớ cho lần sau.
  - Cần giọng đọc tiếng Việt có sẵn trên máy. Android (Google) và iOS (giọng Linh) thường đã có sẵn.
- **Màn hình luôn sáng:** khi camera đang chạy, app giữ cho màn hình không tự tắt (trên trình duyệt có hỗ trợ). Nếu bạn chuyển sang app khác rồi quay lại, chế độ này tự bật lại.

## 10. Tạo mẫu mới
Có 3 cách:

**a) Từ ảnh chụp**
1. Bấm **Từ ảnh chụp** và chọn ảnh, hoặc chụp mới trên điện thoại.
2. App nhận diện khung xương và hiện bản xem trước, kèm bảng các góc đo được cho từng bên.
3. Nhập **Tên mẫu** và **MET** (mặc định 3,5, tra giá trị đúng cho bài tập ở [Compendium](https://pacompendium.com/conditioning-exercise)), rồi bấm **Lưu mẫu**.

**b) Từ camera đang chạy**
1. Bật camera hoặc mở video, rồi để người mẫu vào đúng tư thế chuẩn.
2. Bấm **Từ camera đang chạy**: app lấy ngay tư thế đang thấy làm mẫu.
3. Đặt tên và lưu như cách a.

**c) Bằng tư thế tay (khi đứng xa máy)**
Dang tay chữ T và giữ 1 giây → app đếm ngược 3 giây → bạn vào tư thế chuẩn → mẫu được lưu tự động (xem mục 8).

**Mẹo để có mẫu tốt:**
- Ảnh hoặc khung hình thấy rõ từ đầu tới chân, người mẫu làm **chuẩn kỹ thuật**.
- Nếu thấy cảnh báo "⚠ Nhiều khớp bị che hoặc mờ", nên chụp lại ở góc khác. Ảnh không thấy đủ vai, hông, gối và cổ chân của ít nhất một bên (ví dụ ảnh chân dung) sẽ không được dùng làm mẫu.
- Mẫu lưu ở dạng 3D, nên một mẫu chụp nghiêng vẫn dùng được khi người tập quay chính diện, và ngược lại.
- **Điểm neo** (chỗ bóng mờ bám vào người tập) được chọn tự động là **khớp thấp nhất**, thường là điểm chạm sàn.
- Mẫu mới dùng **dung sai và trọng số mặc định**. Để chấm chuẩn hơn, hãy xuất JSON và chỉnh lại (mục 13).
- Bỏ trống tên thì mẫu được đặt tên theo ngày giờ tạo.

## 11. Quản lý và chia sẻ mẫu
- **Mẫu bạn tạo được lưu ở đâu:** trong bộ nhớ của trình duyệt trên máy đó (localStorage). Đổi máy, đổi trình duyệt, hoặc xóa dữ liệu trình duyệt thì mẫu sẽ mất. Vì vậy nên **xuất JSON** để sao lưu.
- **Xuất file JSON:** tải mẫu đang chọn về thành file `.json`.
- **Nhập file JSON:** nạp file `.json`. File có thể chứa một mẫu hoặc một mảng nhiều mẫu. Mẫu nhập vào có dấu ★. File mẫu cũ của v0.2 (dạng 2D) vẫn nhập được, app tự chuyển sang 3D.
  - Nếu đã có mẫu ★ **trùng tên**, mẫu nhập vào sẽ bị **bỏ qua**. Muốn thay thì xóa mẫu cũ trước, hoặc đổi `name` trong file.
- **Xóa:** chỉ xóa được mẫu ★. App hỏi xác nhận trước khi xóa.
- **Chia sẻ link:** tạo một đường link chứa **toàn bộ mẫu đang chọn** (khoảng 700 ký tự, chỉ gồm tọa độ khớp, không có ảnh). Trên điện thoại, app mở bảng chia sẻ để gửi thẳng qua Zalo, Messenger…; trên máy tính, link được sao chép vào bộ nhớ tạm. Người nhận mở link là mẫu được thêm vào nhóm **★ Của tôi** trên máy họ, không cần tài khoản hay máy chủ.
- **Gửi lên cộng đồng:** đề xuất một mẫu ★ vào thư viện **🌐 Cộng đồng** cho mọi người dùng. App mở sẵn trang tạo *issue* trên GitHub, có kèm mẫu dạng JSON; bạn chỉ cần ghi chú thêm rồi bấm gửi (cần tài khoản GitHub). Người quản lý repo duyệt rồi đưa vào `templates.json` (mục 12).
- **An toàn dữ liệu:** mọi mẫu nhận từ file, link hay thư viện đều được kiểm tra lại: chỉ giữ các trường hợp lệ, tọa độ phải là số, dung sai và trọng số bị giới hạn trong khoảng hợp lý, tên mẫu không thể chèn mã vào trang.

## 12. Thư viện cộng đồng (`templates.json`)
File `templates.json` ở thư mục gốc của repo là một **mảng** các mẫu (đúng định dạng file xuất ra). App tự nạp file này khi mở và hiện trong nhóm **🌐 Cộng đồng**, nên mọi người dùng đều thấy cùng một bộ mẫu.

Quy trình duyệt mẫu (dành cho người quản lý repo):
1. Mở tab **Issues**, xem các issue "Mẫu cộng đồng: …" do người dùng gửi bằng nút **Gửi lên cộng đồng**.
2. Kiểm tra mẫu: dán link chia sẻ hoặc nhập JSON vào app, tự tập thử, xem ghi chú kỹ thuật có hợp lý không.
3. Nếu đạt: dán đoạn JSON vào mảng trong `templates.json` (các mẫu cách nhau bằng dấu phẩy), commit lên nhánh `main`, rồi đóng issue. Không đạt: trả lời trong issue lý do.
4. Khoảng 1 phút sau, GitHub Pages cập nhật. Người dùng chỉ cần tải lại trang.

Có bước duyệt để thư viện chung chỉ chứa mẫu đúng kỹ thuật, không có nội dung rác.

> Nếu bạn mở trực tiếp file `index.html` trên máy (`file://`), `templates.json` không được nạp. Hãy chạy qua web server (ví dụ `npx serve`) hoặc dùng link GitHub Pages.

## 13. Cấu trúc file mẫu (JSON)
```json
{
 "name": "Squat giữ",
 "met": 5,
 "anchor": "an",
 "pose3": {
  "nose": [0.02, -1.55, -0.3], "lear": [0.15, -1.5, -0.05], "rear": [-0.15, -1.5, -0.05],
  "lsh": [0.38, -1, 0], "rsh": [-0.38, -1, 0], "lel": [0.42, -0.4, -0.3], "rel": [-0.42, -0.4, -0.3],
  "lwr": [0.4, -0.4, -0.9], "rwr": [-0.4, -0.4, -0.9], "lhip": [0.3, 0, 0], "rhip": [-0.3, 0, 0],
  "lkn": [0.32, 0.1, -1.05], "rkn": [-0.32, 0.1, -1.05], "lan": [0.25, 1.1, -0.9], "ran": [-0.25, 1.1, -0.9]
 },
 "tol": { "hip": 12, "knee": 10, "torso": 15 },
 "w":   { "hip": 0.3, "knee": 0.4, "torso": 0.3 }
}
```

| Trường | Ý nghĩa |
|---|---|
| `name` | Tên hiển thị |
| `met` | Hệ số MET để ước tính calo |
| `anchor` | Khớp neo của bóng mờ: `nose` mũi, `ear` tai, `sh` vai, `el` khuỷu, `wr` cổ tay, `hip` hông, `kn` gối, `an` cổ chân (lấy trung điểm hai bên) |
| `pose3` | Tọa độ `[x, y, z]` của 15 khớp (`l…` = trái, `r…` = phải). Gốc ở giữa hông, đơn vị là chiều dài thân (vai–hông), trục **y hướng xuống** |
| `tol` | Dung sai (độ) cho từng loại chỉ số. Thiếu thì app dùng mặc định |
| `w` | Trọng số từng loại chỉ số. **Chỉ số không có trong `w` (hoặc bằng 0) thì không được chấm** |

- Góc chuẩn **không lưu trong file**: app tự tính từ `pose3`.
- Hướng xoay và chiều trái–phải của `pose3` không quan trọng: app tự xoay mẫu cho khớp với người tập.
- File cũ của v0.2 dùng trường `pose` (2D, 7 khớp) vẫn được hỗ trợ.

**Gợi ý khi chỉnh:**
- Tăng `w` cho lỗi quan trọng nhất của bài, ví dụ `body` với Plank, `knee` và `hip` với Squat.
- Giảm `tol` để chấm khắt khe hơn, tăng `tol` cho người mới tập.
- `torso` còn dùng để nhận biết khi nào người tập đã vào tư thế (lệch không quá 35°), kể cả khi trọng số của nó bằng 0.

## 14. Xử lý sự cố
| Hiện tượng | Cách xử lý |
|---|---|
| Không bật được camera | Cho phép quyền camera trong cài đặt trình duyệt. Camera chỉ chạy qua **https** (link GitHub Pages đã là https). Tắt các app khác đang dùng camera. |
| Kẹt ở "Đang tải mô hình…" | Kiểm tra mạng (cần truy cập cdn.jsdelivr.net và storage.googleapis.com), rồi tải lại trang. |
| Khung xương rung hoặc nhảy | Tăng ánh sáng, mặc đồ tương phản với nền, đứng xa hơn một chút. |
| Luôn báo "Vào tư thế…" | Kiểm tra đã chọn đúng mẫu chưa, và thân người có thấy rõ trong khung không. |
| Một bên không được chấm | Bên đó bị che. Xoay máy cho thấy rõ bên cần chấm, hoặc quay chính diện. |
| Lệnh tay không ăn | Đứng thẳng, **hai chân duỗi, bàn chân gần nhau**, giữ tay **đứng yên** đủ 1 giây (lệnh tắt camera: 2 giây). Sau mỗi lệnh phải hạ tay xuống rồi mới ra lệnh tiếp. |
| Mở link chia sẻ nhưng không thấy mẫu mới | Mẫu cùng tên đã có trong nhóm ★ Của tôi. Đổi tên hoặc xóa mẫu cũ rồi mở lại link. |
| Không nghe giọng nói | Bật **🔊 Giọng nói**, tăng âm lượng, tắt chế độ im lặng. Bấm **Bật camera** một lần để trình duyệt cho phép phát âm thanh. |
| Mẫu tự tạo biến mất | Bạn đã đổi trình duyệt hoặc xóa dữ liệu trình duyệt. Hãy nhập lại từ file JSON đã xuất. |
| Không thấy bản mới | Tải lại trang (Ctrl+F5 trên máy tính), rồi đối chiếu số phiên bản ở góc phải. |
| Chạy chậm trên máy yếu | Đóng bớt tab. App tự chuyển sang CPU nếu GPU không dùng được. |

## 15. Giới hạn hiện tại
- Tọa độ 3D được **ước tính** từ một camera thường, nên khớp bị che hoặc động tác hướng thẳng vào camera kém chính xác hơn.
- Chỉ theo dõi **một người**.
- Hiện hỗ trợ tốt **tư thế tĩnh** (giữ). Động tác có chuyển động (squat, hít đất…) chưa đếm số lần.
- Calo chỉ là **ước tính** theo MET.
- Thư viện cộng đồng chưa có máy chủ riêng: gửi mẫu cần tài khoản GitHub và chờ người quản lý duyệt; chưa có đánh giá, bình luận hay tìm kiếm mẫu.
- App không thay thế huấn luyện viên hoặc chuyên gia y tế. Nếu thấy đau, hãy dừng tập.

## 16. Dành cho tester: báo lỗi
Khi báo lỗi, vui lòng gửi kèm:
1. **Số phiên bản** (góc phải màn hình, ví dụ `v0.5.0`).
2. **Thiết bị và trình duyệt** (ví dụ: iPhone 13 / Safari, Samsung A54 / Chrome).
3. **Mẫu đang dùng**, **góc đặt máy** (nghiêng/chính diện), và mô tả bạn đã làm gì, app phản hồi thế nào.
4. **Ảnh chụp màn hình hoặc quay màn hình** nếu có thể.
5. Nếu lỗi liên quan tới mẫu tự tạo: gửi kèm **file JSON đã xuất**.

Gửi qua tab **Issues** của repo: https://github.com/vbosolution/ai-pose-coach/issues

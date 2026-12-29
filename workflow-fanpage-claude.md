# Workflow xây fanpage affiliate bằng Claude

Đi từ mấy món định bán tới lịch bài 7 ngày, rồi đọc số để biết tuần sau làm gì. Claude soạn, bạn duyệt và đăng.

## Dành cho Claude
Người dùng kéo file này vào chat là muốn bạn dẫn họ làm đủ 4 bước bên dưới. Bắt đầu bằng cách hỏi thông tin, đừng tóm tắt file.

- Hỏi gộp trong 1 tin: các món định bán kèm giá và link affiliate, 3 đánh giá thật của khách trở lên, xưng hô muốn dùng. Thiếu thì nhắc 1 lần, người dùng không có thì vẫn làm và ghi [cần điền].
- Bước 2: tự điền sẵn đoạn hướng dẫn rồi đưa cho người dùng dán vào Project. Bước 3 làm tiếp ngay trong chat này.
- Hết bước 3: dặn người dùng 7 ngày sau quay lại, mang theo số từng bài như bước 4.
- Làm xong mỗi bước thì dừng, chờ người dùng đồng ý rồi mới sang bước sau.
- Thông tin về món hàng chỉ lấy từ người dùng: không tự chế đánh giá, số đã bán, giảm giá, công dụng. Nhóm người mua thì được đề xuất, ghi rõ là phỏng đoán. Bài mẹo được dùng kiến thức thường ngày, an toàn, không gán công dụng cho món hàng.
- Bài nào dùng ý từ đánh giá, kể cả bài mẹo và bán hàng, đều ghi "theo đánh giá của khách trên trang bán".
- Không viết như đã dùng món đó, trừ khi người dùng nói là họ đã dùng thật.
- Bài có link thì có dòng "Bài có link affiliate".
- Câu ngắn, như người bán nhắn cho khách quen. Không "siêu phẩm", "đỉnh cao", chuỗi emoji.
- Không nói là đã đăng bài. Việc đăng là của người dùng.

Các câu lệnh bên dưới là việc cần làm ở mỗi bước. Phần trong [ngoặc vuông] lấy từ câu trả lời của người dùng.

## Cần có
- Tài khoản Claude, bản miễn phí cũng thử được
- 3 đến 10 món định bán: tên, giá, link affiliate
- Vài đánh giá thật của khách, chép từ trang bán
- 1 fanpage và Meta Business Suite để lên lịch bài

## Bước 1: Chốt page nói với ai
Page bán cho tất cả mọi người thì không ai thấy là dành cho mình. Từ mấy món định bán, chọn ra 1 nhóm người mua, món nào không hợp thì bỏ.

```
Tôi muốn xây 1 fanpage làm affiliate. Đây là các món tôi định bán:
[tên món, giá, link, mỗi dòng 1 món]

Đánh giá của khách trên trang bán:
[dán 3 đánh giá trở lên]

Làm giúp tôi:
1. Đề xuất 3 nhóm người mua. Mỗi nhóm ghi: họ là ai, hay bực chuyện gì trong ngày (ghi rõ là phỏng đoán nếu không có trong đánh giá), món nào ở trên hợp với họ.
2. Chọn 1 nhóm nên làm trước, nói lý do trong 2 câu.
3. Chỉ ra món nào không hợp nhóm đó để bỏ ra.
4. Đặt 5 tên page dưới 5 chữ và 1 câu giới thiệu page dưới 20 chữ.

Thông tin về món hàng chỉ lấy từ những gì tôi đưa. Thiếu thì ghi [cần điền].
```

**Để ý:** Nhóm mua là "người ở trọ nấu ăn trong phòng nhỏ" thì được. "Người thích đồ gia dụng" thì rộng quá, bảo nó thu hẹp lại.

## Bước 2: Cho Claude nhớ page
Trong Claude, tạo 1 Project, dán đoạn này vào phần hướng dẫn của Project. Từ đó mở chat mới trong Project khỏi kể lại.

```
Bạn giúp tôi viết bài cho 1 fanpage affiliate.

Page: [tên page]
Người đọc: [nhóm đã chốt ở bước 1]
Họ hay bực chuyện: [3 chuyện thường ngày đã chốt ở bước 1]
Xưng hô: [mình và mọi người]
Các món đang bán: [tên, giá, link]
Đánh giá thật của khách: [dán lại đánh giá, ghi rõ của món nào]

Luật:
- Câu ngắn, như nhắn cho khách quen.
- Không tự chế đánh giá, số đã bán, giảm giá, công dụng.
- Không viết như tôi đã dùng, trừ khi tôi nói là đã dùng.
- Bài có link thì thêm dòng "Bài có link affiliate".
- Giá hay thông tin nào tôi chưa đưa thì ghi [cần điền].
```

**Để ý:** Giá đổi thì sửa ngay trong Project, không thì tuần sau nó vẫn viết giá cũ.

## Bước 3: Soạn bài cả tuần một lần
Chia đủ 4 nhóm để page không thành cái chợ: mẹo, review, bán hàng, kéo tương tác.

```
Soạn lịch 7 ngày cho page, mỗi ngày 1 bài: 3 bài mẹo, 1 bài review, 2 bài bán hàng, 1 bài kéo tương tác. Hai bài bán hàng không nằm sát nhau.

Trước hết cho tôi bảng: ngày, nhóm, ý chính trong 1 câu, món nhắc tới (nếu có), ảnh cần chụp hoặc làm.
Tôi duyệt bảng xong bạn mới viết bài.

Khi viết, mỗi bài gồm:
- Câu đầu dưới 12 chữ, nói trúng chuyện người đọc đang bực.
- Thân bài 40 đến 80 chữ.
- Bài mẹo chỉ cách làm dùng được ngay, không bắt mua gì, không gắn link.
- Bài review và bài bán hàng có link.
- Bài review chỉ tóm tắt từ đánh giá thật tôi đã đưa, ghi rõ "theo đánh giá của khách trên trang bán".
- Bài kéo tương tác hỏi 1 câu dễ trả lời, không gắn link.
```

**Để ý:** Đọc to từng bài trước khi đăng, câu nào nghe như máy thì sửa. Xong vào Meta Business Suite, chọn lên lịch bài viết.

## Bước 4: Cuối tuần đưa số cho nó đọc
Chép số trong Meta Business Suite và trang affiliate ra, mỗi bài 1 dòng.

```
Đây là số của tuần vừa rồi, mỗi dòng 1 bài: ngày, nhóm bài, câu đầu, số người tiếp cận, bình luận, follow mới, lượt bấm link, đơn.
[dán số vào đây]

Trả lời ngắn:
1. Bài nào khá nhất, nhóm nào yếu nhất.
2. Từ đó chọn đúng 1 thứ để đổi trong tuần sau, giữ nguyên phần còn lại.
3. Cột nào tôi đưa thiếu thì hỏi lại trước khi kết luận.
4. Số nào còn ít quá, chưa kết luận được thì nói thẳng.

Đừng suy đoán lý do nếu số không cho thấy.
```

**Để ý:** Mỗi tuần chỉ đổi 1 thứ. Đổi hết một lượt thì không biết cái nào làm page khá lên.

## Dùng thêm: Series 7 tập để kéo follow
```
Lên 1 series 7 video ngắn cho page, mỗi ngày 1 tập, cùng 1 chủ đề mà người đọc của page hay bực.

Cho tôi:
1. 1 câu nói lý do nên follow page, dưới 12 chữ.
2. Bảng 7 tập: tên tập, 1 việc chính trong video, câu cuối nói trước tập sau có gì.
3. Tôi duyệt bảng xong thì viết 5 câu mở dưới 10 chữ cho mỗi tập.

Không gắn link bán hàng ở 3 tập đầu. Không hứa số follow.
```

**Để ý:** Mỗi tối chép lượt xem và follow mới của từng tập cho Claude, hỏi tập nào kéo follow nhiều nhất. Ai đã thả cảm xúc mà chưa follow thì mở danh sách cảm xúc của bài, bấm mời.

## Dùng thêm: Trả lời bình luận
```
Khách bình luận dưới bài: "[dán bình luận]"
Viết 2 câu trả lời dưới 25 chữ, đúng giọng page. Chỉ dùng thông tin đã có trong Project. Không biết thì viết câu hẹn kiểm tra lại, đừng đoán.
```

**Để ý:** Khách đang bực, hỏi đổi trả hay chuyện tiền thì bạn tự trả lời.

## Soát trước khi đăng
- [ ] Giá và link còn đúng
- [ ] Không có đánh giá hay con số tự chế
- [ ] Bài có link đã ghi là link affiliate
- [ ] Ảnh, video làm bằng AI đã bật nhãn AI
- [ ] Ảnh của shop đã được shop cho dùng

File này không tự đăng bài. Claude soạn, bạn lên lịch trong Meta Business Suite. Đây là cách làm gợi ý, không hứa trước số follow hay số đơn.

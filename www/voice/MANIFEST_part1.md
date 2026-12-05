# MANIFEST — Giọng đọc nữ tiếng Việt, phần 1 (60 clip) — THU LẠI 04/12/2026

**05/12/2026: 20 clip số num_1–num_20 được thay bằng giọng nữ Anh tự thu** (file gốc `08.15_05-12-2026.m4a`, cắt theo timestamp từ của Whisper, chuẩn hóa đỉnh −1 dB, MP3 128k). Kiểm chứng: bản ghi đầy đủ nghe ra đúng thứ tự 1–20; kiểm tra theo cụm 1-2-3, 8-9-10, 12-13-14 đều đúng. Whisper nghe clip số đơn lẻ thường sai (từ ngắn, ảo giác) nên kết quả từng clip riêng không dùng làm căn cứ duy nhất.

**Chiều 05/12/2026: toàn bộ Phần A (45 dòng) được thay bằng giọng nữ Anh tự thu** (file gốc `Tom3_0_l55j.m4a`, cắt theo timestamp từ của Whisper, chuẩn hóa đỉnh −1 dB, MP3 128k): so.mp3 (lấy bản thu thứ 2 trong 3 lần đọc "Số"), num_1–num_20 (thu lại — Anh bảo một số số cũ chưa rõ), praise1–6, correct_have, obj_tao/sao/dau/ca/bong/cam/buom/hoa, wrong_count. Kiểm chứng: bản ghi đầy đủ nghe ra đúng thứ tự và nội dung 45 dòng; kiểm tra theo cụm (Số+hai, hai-ba-bốn, Đúng rồi Có quả táo, q3_hoa, wrong_count) đều đúng. Whisper nghe clip đơn lẻ thường sai dấu/giọng (vd "Giỏi quá" → "Rồi quá", "tuyệt vời" → "tuyết vời") nên kết quả từng clip riêng không dùng làm căn cứ duy nhất.


**Chiều 05/12/2026: toàn bộ Phần B/C/D/E (greet, sound_on, vol_test, not_quite, wrong_try, shape_*, mau, color_*) được thay bằng giọng nữ Anh tự thu** (file gốc `Tom3_0_l55j.m4a`, cắt theo timestamp từ của Whisper, chuẩn hóa đỉnh −1 dB, MP3 128k).
Giọng dùng: `avocado_v2:MAI_01` (Aria, nữ), duy nhất cho toàn bộ 60 clip — khớp với đợt thu song song (phần 2: speak_XX/cry_XX).
Lệnh: `/opt/hatch/bin/tts speak --language vi --speed 100 --voice avocado_v2:MAI_01 --text-stdin`.
**Thu lại ngày 04/12/2026 (tốc độ 100, thay cho tốc độ 90 lần trước) vì người dùng báo giọng đọc câu hỏi hơi chậm, chưa hay, chưa mượt.**
Xử lý mới: cắt khoảng lặng đầu/cuối mỗi clip bằng ffmpeg silenceremove (ngưỡng -40 dB) TRƯỚC khi chuẩn hóa — clip cũ còn lặng đầu/cuối nên ghép câu nghe rời rạc.
Chuẩn hóa: đo max_volume bằng ffmpeg volumedetect, tăng gain để đỉnh đạt -1 dB (tối đa +20 dB), xuất MP3 128k.

Kiểm chứng giọng: thu thử câu đầy đủ "Bé hãy chạm vào hình tròn màu đỏ nhé!" (tốc độ 100) rồi chuyển ngược thành chữ bằng faster-whisper model `small` (tiếng Việt) — khớp chính xác từng chữ.
Lưu ý: chuyển ngược từng mảnh đơn lẻ (vd "Giỏi quá!" nghe thành "Xoay qua!", "ba", "con bướm") cho kết quả nhiễu do thiếu ngữ cảnh — đây là giới hạn của
nhận dạng giọng nói với âm tiết ngắn, không phải lỗi thu âm (các câu đầy đủ đều khớp chính xác).

| File | Nội dung | Thời lượng (giây) | Dung lượng (byte) |
|---|---|---|---|
| greet.mp3 | Xin chào bé yêu! Cô là cô giáo của bé đây. Hôm nay cô và bé cùng chơi trò chơi và học thật vui nhé! | 7.80 | 125849 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| sound_on.mp3 | Đã bật tiếng! | 0.97 | 16762 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| vol_test.mp3 | Cô đọc to chừng này nè! | 1.65 | 27629 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| star.mp3 | Bé được một sao! | 1.84 | 30797 | (không dùng nữa từ 05/12/2026 — bỏ dòng chữ và giọng đọc "được thêm 1 sao" ở bảng khen)
| correct_have.mp3 | Đúng rồi! Có | 1.21 | 20524 | (giọng nữ Anh thu 05/12/2026, Phần A)
| wrong_try.mp3 | Chưa đúng. Bé thử lại nhé! Cần tìm | 2.87 | 47273 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| not_quite.mp3 | Chưa phải. | 0.86 | 14672 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| wrong_count.mp3 | Chưa đúng. Bé chạm vào từng hình để đếm lại nhé! | 3.34 | 54378 | (giọng nữ Anh thu 05/12/2026, Phần A)
| q1_open.mp3 | Bé hãy chạm vào | 1.52 | 25805 |
| mau.mp3 | màu | 0.58 | 10493 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| nhe.mp3 | nhé! | 0.52 | 9677 |
| q2_open.mp3 | Con gì kêu | 1.34 | 22733 |
| so.mp3 | Số | 0.91 | 15508 | (giọng nữ Anh thu 05/12/2026, Phần A)
| q3_open.mp3 | Có bao nhiêu | 1.11 | 19277 |
| praise1.mp3 | Giỏi quá! | 0.78 | 13418 | (giọng nữ Anh thu 05/12/2026, Phần A)
| praise2.mp3 | Đúng rồi! Tuyệt vời! | 1.40 | 23449 | (giọng nữ Anh thu 05/12/2026, Phần A)
| praise3.mp3 | Bé siêu quá! | 0.89 | 15090 | (giọng nữ Anh thu 05/12/2026, Phần A)
| praise4.mp3 | Hoan hô bé! | 0.92 | 15926 | (giọng nữ Anh thu 05/12/2026, Phần A)
| praise5.mp3 | Chính xác! Bé giỏi lắm! | 1.34 | 22613 | (giọng nữ Anh thu 05/12/2026, Phần A)
| praise6.mp3 | Ôi bé thông minh quá! | 1.48 | 24703 | (giọng nữ Anh thu 05/12/2026, Phần A)
| shape_circle.mp3 | hình tròn | 0.98 | 16762 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| shape_square.mp3 | hình vuông | 0.89 | 15508 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| shape_triangle.mp3 | hình tam giác | 1.20 | 20524 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| shape_star.mp3 | ngôi sao | 1.04 | 17598 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| shape_heart.mp3 | trái tim | 0.94 | 15926 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| shape_diamond.mp3 | hình thoi | 1.06 | 18016 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| color_do.mp3 | đỏ | 0.53 | 9657 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| color_xanhduong.mp3 | xanh dương | 1.01 | 17180 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| color_vang.mp3 | vàng | 0.66 | 11746 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| color_xanhla.mp3 | xanh lá | 1.06 | 18016 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| color_cam.mp3 | cam | 0.40 | 7567 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| color_tim.mp3 | tím | 0.65 | 11328 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| color_hong.mp3 | hồng | 0.68 | 12164 | (giọng nữ Anh thu 05/12/2026, Phần B/C/D/E)
| num_1.mp3 | một | 0.86 | 15090 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_2.mp3 | hai | 0.75 | 13000 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_3.mp3 | ba | 0.53 | 9657 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_4.mp3 | bốn | 0.60 | 10493 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_5.mp3 | năm | 0.45 | 8403 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_6.mp3 | sáu | 0.67 | 11746 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_7.mp3 | bảy | 0.60 | 10911 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_8.mp3 | tám | 0.43 | 7985 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_9.mp3 | chín | 0.56 | 10075 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_10.mp3 | mười | 0.57 | 10075 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_11.mp3 | mười một | 0.92 | 15926 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_12.mp3 | mười hai | 0.69 | 12164 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_13.mp3 | mười ba | 0.83 | 14254 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_14.mp3 | mười bốn | 1.02 | 17180 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_15.mp3 | mười lăm | 0.96 | 16344 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_16.mp3 | mười sáu | 1.16 | 19688 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_17.mp3 | mười bảy | 0.98 | 16762 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_18.mp3 | mười tám | 0.95 | 16344 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_19.mp3 | mười chín | 0.92 | 15926 | (giọng nữ Anh thu 05/12/2026, Phần A)
| num_20.mp3 | hai mươi | 0.89 | 15090 | (giọng nữ Anh thu 05/12/2026, Phần A)
| obj_tao.mp3 | quả táo | 1.04 | 17598 | (giọng nữ Anh thu 05/12/2026, Phần A)
| obj_sao.mp3 | ngôi sao | 1.07 | 18016 | (giọng nữ Anh thu 05/12/2026, Phần A)
| obj_dau.mp3 | quả dâu | 1.23 | 20942 | (giọng nữ Anh thu 05/12/2026, Phần A)
| obj_ca.mp3 | con cá | 0.90 | 15508 | (giọng nữ Anh thu 05/12/2026, Phần A)
| obj_bong.mp3 | quả bóng | 0.99 | 16762 | (giọng nữ Anh thu 05/12/2026, Phần A)
| obj_cam.mp3 | quả cam | 0.84 | 14672 | (giọng nữ Anh thu 05/12/2026, Phần A)
| obj_buom.mp3 | con bướm | 0.92 | 15926 | (giọng nữ Anh thu 05/12/2026, Phần A)
| obj_hoa.mp3 | bông hoa | 1.05 | 18016 | (giọng nữ Anh thu 05/12/2026, Phần A)
| color_trace.mp3 | Bé giữ màn hình để bút tô theo hình nhé! | 2.47 | 40781 |
| color_fill.mp3 | Bây giờ bé tô màu nhé! | 1.79 | 30029 |

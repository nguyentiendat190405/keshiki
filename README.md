# KESHIKI · 景色

**Một chuyến đi dạo 3D qua 15 khung cảnh lấy cảm hứng từ Nhật Bản.** Không cần tài khoản để chơi. Chọn một cảnh, đổi mùa và thời tiết, rồi đi bộ, hóa chim hoặc dừng lại ngắm phong cảnh.

[**Chơi KESHIKI v14 trên trình duyệt**](https://keshiki-15-test.kh-ng-gian-l-5430.chatgpt.site/)

## Ảnh trong game

*Ba ảnh do Đạt chụp trong KESHIKI.*

![Hoàng hôn rực hồng giữa hai hàng cây, nhìn qua cổng torii trắng](./keshiki-hoang-hon-cong-torii.png)

**Hoàng hôn qua cổng torii.** Ánh chiều xuyên qua tán cây, hai lồng đèn đá dẫn mắt về phía cổng.

| Đêm ở phố ven đường ray | Hóa chim qua cổng son mùa Đông |
| --- | --- |
| ![Nhà ven đường ray lên đèn dưới bầu trời đêm](./keshiki-dem-pho-truoc-duong-ray.png) | ![Hàng cổng torii đỏ trên triền núi phủ tuyết nhìn từ trên cao](./keshiki-bay-qua-cong-son-mua-dong.png) |

## Trong game có gì?

| Cảnh | Khung hình đáng thử |
| --- | --- |
| **01 · Kamakura** | Đứng bên đường ray để nhìn tàu đi qua giữa khu phố ven biển. |
| **03 · Shinjuku và 14 · Tokyo** | Thử cảnh đêm để thấy ánh sáng biển hiệu, các ô cửa và mặt kính của cao ốc. |
| **08 · Ruộng bậc thang** | Bay lên để thấy từng lớp ruộng chạy dọc sườn đồi, rồi hạ xuống sát bờ ruộng. |
| **11 · Itsukushima** | Đổi triều thấp và triều cao để nhìn bãi ven nước quanh cổng torii thay đổi. |
| **13 · Arakura / Phú Sĩ** | Mở ống nhòm tròn, lăn chuột để phóng to từ 1× tới 4×. |
| **15 · Rừng tre Arashiyama** | Thử mùa Hạ, bật âm thanh rồi đổi giữa trưa và đêm để nghe cảnh đổi nhịp. |

Bốn mùa Xuân, Hạ, Thu, Đông thay đổi diện mạo và âm thanh môi trường. Khi trời tối, có thể bật hoặc tắt **Hai luồng sáng** xanh ngọc và hồng trong mục **FX**. Ống nhòm dùng để **ngắm cảnh**, không có chế độ ngắm sao.

## Điều khiển

| Thao tác | Máy tính | Điện thoại |
| --- | --- | --- |
| Đi bộ và nhìn quanh | WASD/phím mũi tên hoặc nhấp mặt đất; kéo chuột để nhìn | Chạm mặt đất để đi, vuốt để nhìn |
| Hóa chim | **B** bật/tắt; **WASD** để bay, **R/F** đổi độ cao | Nút **Hóa chim**, dùng cụm nút bay trên màn hình |
| Ngồi ghế hoặc lên tàu | Dùng nút tương tác khi có, hoặc **E** tại vị trí phù hợp | Chạm **Ngồi ghế** / **Lên tàu** khi nút hiện |
| Ống nhòm | Kéo để ngắm, lăn chuột để zoom; **Esc** để rời | Vuốt để ngắm, **+ / −** để zoom, **Rời ống** để thoát |
| Âm thanh và ảnh | **M** bật/tắt tiếng, **H** ẩn/hiện UI, **P** chụp PNG | Dùng các nút trên giao diện |

Gợi ý: thử lên tàu ở **02 · Shimonada**, hoặc mở **Ống nhòm** ở **13 · Arakura**. Mục **FX** có **Ultra Full HD**; nếu máy yếu hoặc thấy giật, chọn **Tự động**. Game cần trình duyệt hỗ trợ WebGL 2.

## Chạy bản tải về

Giải nén và mở terminal trong thư mục chứa `index.html`, rồi chạy:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Mở [localhost:8000](http://127.0.0.1:8000). Không mở trực tiếp qua `file://`: bản này tải JavaScript dưới dạng module. Không cần npm hoặc bước build. Nếu dùng GitHub Pages, xuất bản từ thư mục gốc của nhánh chứa `index.html`.

## Ghi chú phát hành

Gói này chứa **bản web đã build của v14**, không phải bộ mã nguồn phát triển hay toàn bộ lịch sử dự án. Các giấy phép thư viện và phông chữ đi kèm nằm trong `THIRD_PARTY_LICENSES/`, `app.js.LEGAL.txt` và `fonts/`. Các cảnh là diễn giải nghệ thuật, không phải bản sao bản đồ hay dữ liệu thời tiết và lịch tàu trực tiếp.

## ⭐ Nếu bạn thích KESHIKI

Nếu bạn có một chuyến dạo vui, **cho repo một sao trên GitHub** nhé. Nếu muốn góp ý, cho mình biết **số cảnh, thời tiết và thiết bị** bạn đang dùng để mình dễ xem lại.

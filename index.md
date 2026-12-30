# Hướng dẫn sử dụng proxy dân cư ipvora

> **Công khai:** Tài liệu này do đội ngũ ipvora biên soạn. Các ví dụ code là code chung, dùng placeholder cho host/port/username/password và chạy được với bất kỳ proxy nào hỗ trợ HTTP/HTTPS/SOCKS5.

ipvora (<https://www.ipvora.com>) là dịch vụ proxy dân cư dành cho khách hàng Việt Nam, ra mắt tháng 10/2026, do SHIHUA TECHNOLOGY CO., LIMITED (Hồng Kông) vận hành. Dịch vụ gồm hai sản phẩm: **proxy dân cư xoay** (rotating) và **proxy dân cư tĩnh** (static), với IP tại Việt Nam, Mỹ, Nhật Bản và các thị trường châu Âu. Cả hai đều hỗ trợ HTTP, HTTPS và SOCKS5.

Bộ tài liệu này giúp bạn hiểu proxy dân cư là gì, chọn đúng loại proxy, cấu hình trong code và trình duyệt, áp dụng cho các tình huống thực tế và xử lý lỗi thường gặp.

## Proxy dân cư là gì?

Khi bạn truy cập một website, máy chủ của website nhìn thấy địa chỉ IP của bạn. Proxy là một máy trung gian: request của bạn đi tới proxy, proxy chuyển tiếp tới website, và website nhìn thấy IP của proxy thay vì IP của bạn.

Có ba nhóm proxy phổ biến:

- **Datacenter proxy:** IP thuộc trung tâm dữ liệu hoặc nhà cung cấp cloud. Nhanh và rẻ, nhưng nhiều website nhận ra đây là IP máy chủ, nên nội dung hiển thị hoặc cách xử lý có thể khác với người dùng thông thường.
- **Proxy dân cư (residential):** IP do nhà mạng cấp cho kết nối dân dụng. Lưu lượng đi qua các IP này giống với người dùng bình thường ở khu vực đó, nên phù hợp để xem nội dung theo vùng địa lý.
- **Proxy dân cư tĩnh (static residential / ISP):** IP dân dụng nhưng cố định trong suốt thời gian thuê. Phù hợp khi bạn cần một địa chỉ ổn định nhiều ngày hoặc nhiều tuần.

## Rotating hay sticky session?

Với proxy dân cư xoay, bạn có hai cách sử dụng chính:

- **Rotating (xoay IP):** mỗi request hoặc mỗi kết nối có thể đi ra từ một IP khác. Thích hợp khi bạn truy cập nhiều trang công khai độc lập nhau, ví dụ danh sách sản phẩm hoặc trang giá.
- **Sticky session (giữ phiên):** giữ cùng một IP trong một khoảng thời gian. Với ipvora, phiên có thể giữ từ **1 đến 120 phút**. Thích hợp cho các luồng nhiều bước như đăng nhập, giỏ hàng, form nhiều trang.

Nếu bạn cần cùng một IP trong nhiều ngày, hãy chọn **proxy dân cư tĩnh**.

| Tình huống | Nên dùng |
|---|---|
| Thu thập nhiều trang công khai độc lập | Rotating |
| Luồng nhiều bước cần giữ cùng IP vài phút đến 2 giờ | Sticky session (1–120 phút) |
| Cần IP cố định nhiều ngày/tuần, whitelist IP với đối tác | Proxy dân cư tĩnh |

## Tóm tắt hai sản phẩm

| | Proxy dân cư xoay | Proxy dân cư tĩnh |
|---|---|---|
| Cách tính phí | Theo dung lượng (GB) | Theo IP mỗi tháng |
| Gói | 10 gói từ 1 GB đến 5 TB | Thuê theo tháng |
| Giá tham khảo | 1 GB: $2.09 (thời hạn 30 ngày); gói 5 TB: $1.39/GB (tổng $6,950.00) | Từ $3.18/IP/tháng (Hà Lan: $4.88/IP/tháng) |
| Thời hạn dung lượng | Gói từ 100 GB: dung lượng còn lại không hết hạn | — |
| Băng thông / lưu lượng | — | 5 Mbps mỗi IP, không giới hạn lưu lượng trong kỳ thuê |
| Giữ phiên | 1–120 phút | IP cố định trong kỳ thuê |
| Giao thức | HTTP, HTTPS, SOCKS5 | HTTP, HTTPS, SOCKS5 |

Giá niêm yết bằng USD. Giá có thể thay đổi, hãy luôn kiểm tra trang giá trên website trước khi mua.

## Khi nào nên dùng proxy dân cư?

- Thu thập dữ liệu công khai (giá, danh mục sản phẩm) ở nhiều thị trường.
- Nghiên cứu thị trường: xem website, kết quả tìm kiếm, quảng cáo hiển thị thế nào với người dùng ở Việt Nam, Mỹ, Nhật Bản hoặc châu Âu.
- Quản lý các tài khoản mà bạn được phép quản lý, cần IP ổn định.
- Kiểm tra website theo khu vực (geo testing): nội dung, ngôn ngữ, giá, chuyển hướng theo quốc gia.

## Cấu trúc tài liệu

1. `01_bat_dau.md` — Bắt đầu
2. `02_dinh_dang_xac_thuc.md` — Định dạng proxy và xác thực
3. `03_vi_du_code.md` — Ví dụ code: curl, Python, Node.js, Playwright
4. `04_trinh_duyet.md` — Cấu hình trình duyệt và trình duyệt anti-detect
5. `05_truong_hop_su_dung.md` — Các trường hợp sử dụng và lưu ý pháp lý
6. `06_faq.md` — Câu hỏi thường gặp và xử lý sự cố

## Bài viết

- [Kiểm thử bản địa hoá và xác minh quảng cáo theo khu vực bằng Playwright + proxy dân cư](https://ipvora.substack.com/p/kiem-thu-ban-ia-hoa-va-xac-minh-quang)
- [Thu thập dữ liệu công khai có trách nhiệm: từ Nghị định 13/2023 đến Luật Bảo vệ dữ liệu cá nhân 2025](https://viblo.asia/p/thu-thap-du-lieu-cong-khai-co-trach-nhiem-tu-nghi-dinh-132023-den-luat-bao-ve-du-lieu-ca-nhan-2025-OXLA01GrJGr)
- [Kiểm tra rò rỉ DNS, WebRTC và IPv6 khi chạy Playwright qua proxy dân cư](https://viblo.asia/p/kiem-tra-ro-ri-dns-webrtc-va-ipv6-khi-chay-playwright-qua-proxy-dan-cu-gdJzvAqkJz5)
- [Kiểm tra sức khỏe proxy dân cư trước khi đưa vào CI: IP exit, quốc gia, mã lỗi 407/429/502 và timeout](https://ipvora.mataroa.blog/blog/kiem-tra-suc-khoe-proxy-dan-cu-truoc-khi-ua-vao-ci-ip-exit-quoc-gia-ma-loi-407429502-va-timeout/)
- [Đo và kiểm soát dung lượng khi dùng proxy dân cư tính phí theo GB](https://viblo.asia/p/do-va-kiem-soat-dung-luong-khi-dung-proxy-dan-cu-tinh-phi-theo-gb-18J2ew5E4YK)
- [Giữ cookie và phiên làm việc khi IP xoay: cookie jar, sticky session 1–120 phút, và khi nào cần IP tĩnh](https://dev.to/ipvora/giu-cookie-va-phien-lam-viec-khi-ip-xoay-cookie-jar-sticky-session-1-120-phut-va-khi-nao-can-ip-58lp)
- [Chọn quốc gia IP thoát khi nghiên cứu thị trường: Việt Nam, Mỹ, Nhật Bản và châu Âu](https://viblo.asia/p/chon-quoc-gia-ip-thoat-khi-nghien-cuu-thi-truong-viet-nam-my-nhat-ban-va-chau-au-K9Vy8rNXLQR)
- [Kiểm soát số kết nối song song khi dùng proxy dân cư: semaphore, một sticky session cho mỗi worker](https://dev.to/ipvora/kiem-soat-so-ket-noi-song-song-khi-dung-proxy-dan-cu-semaphore-mot-sticky-session-cho-moi-worker-2i98)
- [Cấu hình proxy bằng biến môi trường: vì sao `http_proxy` viết thường và `HTTP_PROXY` viết hoa không giống nhau giữa curl và Python](https://ipvora.substack.com/p/cau-hinh-proxy-bang-bien-moi-truong)
- [Đọc và chuẩn hóa danh sách proxy an toàn: từ `ip:port:user:pass` sang URL proxy, không làm lộ mật khẩu](https://dev.to/ipvora/doc-va-chuan-hoa-danh-sach-proxy-an-toan-tu-ipportuserpass-sang-url-proxy-khong-lam-lo-mat-be1)
- [Phân loại lỗi và retry có ngân sách khi đi qua proxy dân cư (httpx)](https://ipvora.substack.com/p/phan-loai-loi-va-retry-co-ngan-sach)
- [Tách timeout kết nối và timeout đọc khi đi qua proxy dân cư: connect, read, và deadline tổng](https://ipvora.hashnode.dev/t-ch-timeout-k-t-n-i-v-timeout-c-khi-i-qua-proxy-d-n-c-connect-read-v-deadline-t-ng)
- [Yêu cầu HTTP có điều kiện qua proxy dân cư: ETag, If-Modified-Since, 304 và cache cục bộ theo quốc gia IP thoát](https://ipvora.hashnode.dev/y-u-c-u-http-c-i-u-ki-n-qua-proxy-d-n-c-etag-if-modified-since-304-v-cache-c-c-b-theo-qu-c-gia-ip-tho-t)
- [Xử lý chuyển hướng HTTP (301/302/307/308) và geo-redirect qua proxy dân cư: theo dõi từng bước và chặn vòng lặp](https://ipvora.mataroa.blog/blog/xu-ly-chuyen-huong-http-301302307308-va-geo-redirect-qua-proxy-dan-cu-theo-doi-tung-buoc-va-chan-vong-lap/)
- [Định tuyến chọn lọc (split-routing) và quy tắc NO_PROXY khi dùng proxy dân cư trong curl và Python](https://ipvora.substack.com/p/inh-tuyen-chon-loc-split-routing)
- [Quản lý connection pool và HTTP keep-alive khi dùng proxy dân cư trong Python (requests và httpx)](https://ipvora.substack.com/p/quan-ly-connection-pool-va-http-keep)
- [Gỡ lỗi đường hầm HTTPS (HTTP CONNECT), lỗi TLS/SSL và chứng chỉ CA khi đi qua proxy dân cư trong Python và curl](https://ipvora.substack.com/p/go-loi-uong-ham-https-http-connect)
- [Tải tệp lớn, HTTP Range (206) và nối tiếp tải dở (resume) qua proxy dân cư trong Python và curl](https://ipvora.substack.com/p/tai-tep-lon-http-range-206-va-noi)

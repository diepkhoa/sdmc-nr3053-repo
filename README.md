# ImmortalWrt cho SDMC NR3053 / Viettel NR3053

Firmware **ImmortalWrt** (nhánh ổn định `25.12.x`) dành cho router **SDMC NR3053 / Viettel NR3053**.

> ⭐ **Theo dõi repository để cập nhật bản build mới!**
> Hãy bấm **Star** và **Watch** (chọn *Custom → Releases*) ở góc trên để nhận thông báo tự động mỗi khi có bản phát hành firmware mới nhất.

---

## Lưu ý quan trọng & dự án liên quan

> [!WARNING]
> **Rò rỉ bộ nhớ (memory leak) trên dịch vụ `bridger` (ImmortalWrt `25.12.x`)**
> Gói userspace **`bridger`** có thể bị **memory leak** khi chạy lâu ngày (đặc biệt trên router cấu hình nhiều VLAN/bridge), khiến RAM tăng dần và có nguy cơ cạn RAM (OOM).
> - **Ở bản build mới nhất:** `bridger` đã được **tắt sẵn mặc định** (vẫn giữ nguyên gói cài đặt). Nếu bạn thật sự cần dùng lại `bridger` (không khuyến nghị khi dùng VLAN chuyên biệt):
>   ```sh
>   /etc/init.d/bridger enable
>   /etc/init.d/bridger start
>   ```
> - **Nếu bạn đang dùng bản build cũ** (chưa nâng cấp): nên tắt và vô hiệu hóa tự khởi động `bridger`:
>   ```sh
>   /etc/init.d/bridger stop
>   /etc/init.d/bridger disable
>   ```
>   *(Khuyến nghị kiểm tra rule `tc` tồn dư trên `eth0 ingress` bằng `tc filter show dev eth0 ingress` hoặc **khởi động lại router** sau khi tắt để dọn sạch các rule offload cũ do `bridger` để lại. Nếu vẫn muốn giữ `bridger` trên bản cũ, có thể thêm cronjob `0 4 * * * /etc/init.d/bridger restart`.)*

> [!TIP]
> **Dự án liên quan — [diepkhoa/openwrt-cf-edge](https://github.com/diepkhoa/openwrt-cf-edge)**
> Go binary gọn nhẹ dành cho OpenWrt edge router. Nếu bạn cần **cập nhật Cloudflare DNS cực nhanh và ổn định ngay lập tức khi đổi IP** (cơ chế event-driven) mà **không cần polling định kỳ** như các dịch vụ DDNS truyền thống khác, hãy ghé xem repo này nhé!

---

## Điểm nổi bật

- **Gọn nhẹ, không cá nhân hóa**: Giữ nguyên bản trải nghiệm ImmortalWrt thuần khiết, không cài sẵn phần mềm bên thứ ba hay giao diện thừa — bạn toàn quyền tự cài những gì mình cần.
- **Cài gói thoải mái, không lo lỗi kernel**: Mỗi bản build đều đi kèm kho gói (`kmod` & packages) đồng bộ riêng theo đúng phiên bản firmware. Bạn có thể cài thêm mọi ứng dụng mở rộng (AdGuard Home, WireGuard, SQM, driver USB...) trực tiếp trên giao diện web LuCI hoặc qua lệnh `apk` mà không gặp lỗi xung đột.
- **Phần cứng & tối ưu mạng hoạt động chuẩn xác**:
  - Nhận đúng **1 cổng WAN + 3 cổng LAN** vật lý trên giao diện quản lý.
  - Wi-Fi 6 băng tần kép (2.4GHz & 5GHz) ổn định, giữ nguyên địa chỉ MAC và thông số gốc của thiết bị.
  - Tối ưu sẵn cho MT7981: bật `irqbalance`, `packet_steering`, hardware flow offloading, `WED`, `ubihealthd`, `urngd`, `BBR`; **tắt sẵn `bridger`** để tránh memory leak (vẫn giữ gói).
- **Tự động cập nhật hàng tuần**: Hệ thống tự động kiểm tra và biên dịch khi ImmortalWrt phát hành bản vá mới trên nhánh `25.12.x`.

---

## Hình ảnh thực tế

### Giao diện LuCI Overview (3 LAN + 1 WAN)
![LuCI Overview](docs/luci-overview.jpg)

### Giao diện SSH Banner
![SSH Banner](docs/ssh-banner.png)

---

## Hướng dẫn cài đặt & nâng cấp

### Cách 1: Cài lần đầu qua U-Boot Web Recovery
1. Rút nguồn router, dùng que chọc giữ nút **Reset** rồi cắm lại nguồn trong khoảng **5–8 giây** cho đến khi đèn nhấp nháy thì thả tay.
2. Nối dây mạng từ máy tính vào cổng LAN của router và đặt IP tĩnh:
   - IP: `192.168.1.2` | Subnet Mask: `255.255.255.0` | Gateway: `192.168.1.1`
3. Mở trình duyệt truy cập `http://192.168.1.1`, chọn file `*factory.bin` tải từ mục **Releases** và nhấn **Upload**.
4. Chờ 1–2 phút để router nạp firmware và tự khởi động lại.

### Cách 2: Nâng cấp trực tiếp từ LuCI
1. Truy cập `http://192.168.1.1` → **System → Backup / Flash Firmware**.
2. Tại mục **Flash new firmware image**, chọn file `*sysupgrade.bin` mới nhất và tiến hành nâng cấp.

---

## Lưu ý an toàn
- Luôn sao lưu cấu hình và giữ nguyên phân vùng `Factory` gốc của router (chứa địa chỉ MAC và thông số sóng Wi-Fi riêng của từng máy).
- Nếu bạn gặp lỗi hoặc muốn góp ý, hãy mở **Issue** trên repo này nhé!

---

*Kiểm tra cập nhật tự động gần nhất: 2026-12-28 16:36:56 (UTC+7) — ImmortalWrt 25.12.2*

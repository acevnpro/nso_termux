<div>
 <br>
phở bò : https://www.facebook.com/groups/nro.termux<br><br>

zalo : https://zalo.me/g/nran3u1pi3hgm9mq5mpc <br>
 
<br>
Hướng dẫn cài đặt<br><br>

lưu ý về bản mới ngrok phải có tài khoản đã ép thẻ visa để xác minh web tạo tk dùng cloudflare Free nên có thể bật thoải mái  <br><br>

tất cả những file cần thiết cho các dự án :https://drive.google.com/drive/folders/1m9yQjo7JuaKr8So16u8k2hkGrO-xVL9V?usp=sharing
  <br><br>
tải src về giải nén ở dowload link :<br><br> https://drive.google.com/file/d/1u4x9Fc4mbXsm2yAcC4Nop26pHzWaJOqg/view?usp=sharing

<br><br>
tải termux bản github tại đây    <br>https://github.com/termux/termux-app/releases/tag/v0.118.3
<br>
ai có rồi bỏ qua<br><br>
vào termux lần lượt viết lệnh :<br><br>
```
termux-wake-lock

```
 <br><br>
```
pkg update && pkg upgrade -y
```
<br><br>
<br>
```
termux-setup-storage
```
<br><br>
( cho phép dùng bộ nhớ cái này quan trọng lắm )<br>
<br><br>
```
pkg install python wget -y
```

<br><br>

```
 wget https://github.com/acevnpro/nso_termux/releases/download/v1/nso.py
```

<br><br>

hoặc<br>
```
curl -O https://github.com/acevnpro/nso_termux/releases/download/v1/nso.py
```
nếu wget lỗi !
<br><br><br>
viết mã<br><br><br>
```
python nso.py
```
<br><br>
<br>

khi vào được app rồi thì chọn theo các số thứ tự từ bé đến lớn<br>
lưu ý lần đầu và chưa có src nên phải chọn đúng NSO_v1.tar.gz trong thư mục dowload sau đó enter 2 lần cài đặt lần lượt theo số thứ tự
<br>
chạy apk trong zip là ok! ip chia sẻ máy khác cùng wifi là ip máy tìm ra và mình đã nhập vào (vài hôm máy nó đổi ip thì làm lại từ bước 4 sẽ không mất dữ liệu )
</div>trong file zip có 1 file đó khung chỉnh sửa ném cái này vào antigravity cùng với src và nro.py của bạn vào<br>
bảo nó theo khung này tạo một bản chỉnh sửa chạy cho termux <br>
fix lỗi là song nhớ chia sẻ cho mọi người khi có thành quả nhé!<br>


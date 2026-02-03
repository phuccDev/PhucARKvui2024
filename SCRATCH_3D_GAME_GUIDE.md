# Hướng dẫn tạo game 3D trên Scratch (giả lập 3D kiểu raycasting)

Tài liệu này mô tả **mã (blocks) cần tạo** để làm một game 3D kiểu “giả lập” trong Scratch 3.0 (giống phong cách *Wolfenstein*). Bạn sẽ dựng bản đồ 2D, sau đó dùng thuật toán **raycasting** để vẽ các cột tường tạo cảm giác 3D.

> Lưu ý: Scratch không có 3D thật sự, nên ta dùng kỹ thuật giả lập 3D.

---

## 1) Chuẩn bị

### Sprite cần có
- **Player** (nhân vật): chỉ cần 1 sprite để chứa code chính.
- **WallColumn**: 1 sprite làm “cột tường” (dùng **cloning** để vẽ nhiều cột).

### Biến (For all sprites)
- `px`, `py` (tọa độ người chơi)
- `dir` (góc nhìn, độ)
- `fov` (góc nhìn, đề xuất 60)
- `mapSize` (kích thước map, ví dụ 10)
- `cellSize` (kích thước 1 ô, ví dụ 40)
- `renderDist` (khoảng cách ray tối đa)
- `numRays` (số tia, ví dụ 120)
- `rayStep` (bước ray, ví dụ 5)

### Danh sách (For all sprites)
- `map` (lưu bản đồ dạng 1 chiều)

**Gợi ý map 10x10** (1 là tường, 0 là trống). Lưu vào `map` theo từng hàng:
```
1,1,1,1,1,1,1,1,1,1,
1,0,0,0,0,0,0,0,0,1,
1,0,1,0,1,1,0,1,0,1,
1,0,1,0,0,0,0,1,0,1,
1,0,1,1,1,1,0,1,0,1,
1,0,0,0,0,0,0,1,0,1,
1,0,1,1,1,1,0,1,0,1,
1,0,0,0,0,0,0,0,0,1,
1,0,0,1,1,1,0,0,0,1,
1,1,1,1,1,1,1,1,1,1
```

---

## 2) Code cho sprite **Player**

### Khi bấm cờ xanh
- `set px to 120`
- `set py to 120`
- `set dir to 0`
- `set fov to 60`
- `set numRays to 120`
- `set renderDist to 400`
- `set rayStep to 5`
- `set cellSize to 40`

- **Khởi tạo map**:
  - `delete all of [map v]`
  - `add (các số theo thứ tự) to [map v]`

- `forever`
  - `call [HandleInput]`
  - `call [Render3D]`

---

## 3) Tạo custom block: **HandleInput**

**Mục tiêu:** Di chuyển người chơi theo hướng nhìn.

```
if <key [W v] pressed?> then
  set px to (px + (cos(dir) * 4))
  set py to (py + (sin(dir) * 4))
end
if <key [S v] pressed?> then
  set px to (px - (cos(dir) * 4))
  set py to (py - (sin(dir) * 4))
end
if <key [A v] pressed?> then
  change dir by -4
end
if <key [D v] pressed?> then
  change dir by 4
end
```

> Có thể thêm kiểm tra va chạm (map) trước khi cập nhật `px`, `py`.

---

## 4) Tạo custom block: **Render3D**

**Mục tiêu:** Bắn nhiều tia, tính khoảng cách đến tường, rồi vẽ cột.

```
// Xóa clone cũ
broadcast [clear v]
wait (0) seconds

set localRay to 0
repeat (numRays)
  set rayAngle to (dir - (fov / 2) + (localRay * (fov / numRays)))
  set rayX to px
  set rayY to py
  set dist to 0

  // Ray marching
  repeat until <(dist) > (renderDist) or <touching wall?>>
    set rayX to (rayX + (cos(rayAngle) * rayStep))
    set rayY to (rayY + (sin(rayAngle) * rayStep))
    change dist by rayStep
  end

  // Giảm hiệu ứng méo
  set corrected to (dist * (cos(dir - rayAngle)))

  // Tính chiều cao cột
  set wallHeight to (3000 / corrected)

  // Gửi thông tin cột cho clone
  broadcast [drawColumn v]

  change localRay by 1
end
```

**Hàm “touching wall?”**
- Tính chỉ số ô:
  - `gridX = floor(rayX / cellSize)`
  - `gridY = floor(rayY / cellSize)`
  - `index = (gridY * mapSize) + gridX + 1`
- Nếu `item (index) of [map v] = 1` thì chạm tường.

---

## 5) Code cho sprite **WallColumn** (vẽ cột)

### Khi nhận `clear`
- `delete this clone`

### Khi nhận `drawColumn`
- `create clone of [myself v]`

### Khi bắt đầu như clone
```
set size to (wallHeight)
set x to (localRay - (numRays / 2))
set y to 0
set color effect to (dist / 4)
show
```

> Ở đây **localRay**, **wallHeight**, **dist** cần được chuyển bằng biến toàn cục hoặc danh sách. Một cách đơn giản: lưu mỗi ray vào danh sách, rồi clone đọc theo index.

---

## 6) Gợi ý hoàn thiện
- Thêm **sàn** và **trần** bằng cách vẽ sprite màu.
- Thêm **texture** bằng cách thay đổi màu cột theo khoảng cách.
- Thêm **kẻ địch** dạng sprite 2D billboarding.

---

Chúc bạn thành công với game 3D trên Scratch! 🚀

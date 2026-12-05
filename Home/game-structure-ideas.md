# Ý tưởng cấu trúc game — MMORPG World

Tài liệu bổ sung ý tưởng cấu trúc game dành cho trang chủ `home.html` và các hạng mục đang trạng thái **Soon** (NPC, Potions, Weapons, PETs,…).  
Nội dung tuân theo phong cách hiện tại: tiếng Việt, emoji biểu tượng nhất quán, 13 vùng đất chính và 105 khu vực.

---

## 1. Tổng quan thế giới

| Số | Vùng đất | Icon | Chủ đề | Cấp độ đề xuất | Số khu vực |
|:--:|---|---:|---|:--:|:--:|
| 01 | Thánh Quốc Valoria | 🏰 | Thành phố khởi đầu | 1–5 | 7 |
| 02 | Đồng Cỏ Zephyria | 🌿 | Thảo nguyên | 3–8 | 8 |
| 03 | Đại Ngàn Sylvanas | 🌲 | Rừng rậm | 6–12 | 9 |
| 04 | Sa Mạc Hỏa Diệm Solaria | 🏜️ | Sa mạc | 9–15 | 8 |
| 05 | Lãnh Nguyên Frostpeak | ❄️ | Tuyết/băng giá | 12–18 | 8 |
| 06 | Vịnh Lam Ngọc | 🏖️ | Bãi biển | 10–16 | 7 |
| 07 | Quần Đảo Archipel | 🏝️ | Đảo cồn | 13–19 | 6 |
| 08 | Thiên Không Aethelgard | ☁️ | Đảo bay | 16–22 | 8 |
| 09 | Tàn Tích Chronopolis | ⏳ | Thành cổ/vấn thời gian | 18–25 | 12 + 1 bí mật |
| 10 | Rừng Tinh Thể Lumina | 💎 | Rừng kim cương | 15–21 | 7 |
| 11 | Thung Lũng Hắc Vụ Mistveil | 🌫️ | Thung lũng sương | 14–20 | 7 |
| 12 | Thảo Nguyên Nebula | 🌀 | Thảo nguyên nấm | 17–23 | 7 |
| 13 | Khu Rừng Nấm Mycelia | 🍄 | Rừng nấm khổng lồ | 20–26 | 6 |

**Tổng cộng:** 13 vùng đất · 105 khu vực khám phá · 7 hạng mục trong menu chính.

---

## 2. Mô hình cấu trúc chi tiết mỗi vùng đất

Để duy trì tính nhất quán, mỗi vùng đất nên tuân theo cấu trúc dưới đây:

### A. Khu vực an toàn (Safe Zone)
- Thành phố, làng chài, trạm dừng chân, thành gates, hội mạo hiểm giả.
- Không có sinh vật tấn công; dùng để nhận nhiệm vụ, mua sắm, nghỉ ngơi, nâng cấp trang bị.

### B. Khu vực săn săn (Hunting Zone)
- Có 3–8 loài sinh vật đặc trưng (không tính biến thể thường/tinh anh/thủ lĩnh).
- Mỗi sinh vật có: hình ảnh, tên, danh sách kỹ năng, mô tả, vùng xuất hiện.

### C. Điểm đồng nghĩa / Hang động (Dungeon)
- Nơi chứa boss khu vực hoặc mani stage đặc biệt.
- Yêu cầu cấp độ nhất định hoặc item khóa để vào.

### D. Khu vực bí mật (Secret Zone)
- Khóa sau khi hoàn thành missione chính của vùng, hoặc tìm được vật phẩm bí ẩn.

### Ví dụ minh họa — Thánh Quốc Valoria (Vùng 01)

1. **Quảng Trường Triệu Hồi** — Nơi đặt vòng tròn ma pháp trung tâm, điểm xuất hiện của các lữ khách từ thế giới khác. *(An toàn)*
2. **Đền Thờ Nữ Thần** — Nơi làm lễ nhận lớp nhân vật (class) và kiểm tra chỉ số ban đầu. *(An toàn)*
3. **Hội Mạo Hiểm Giả** — Trụ sở nhận nhiệm vụ, đăng ký cấp bậc và giao lưu giữa các lữ khách. *(An toàn)*
4. **Khu Chợ Sầm Uất** — Nơi buôn bán vũ khí, giáp trụ, dược phẩm và nguyên liệu sơ khai. *(An toàn)*
5. **Phố Thợ Rèn** — Nâng cấp trang bị, chế tạo vật phẩm từ nguyên liệu thô. *(An toàn)*
6. **Khu Trọ Lữ Khách** — Nghỉ ngơi, lưu trú, hồi phục thể lực an toàn cho người mới. *(An toàn)*
7. **Tường Thành & Cổng Tây** — Điểm kiểm soát ra vào, nối liền thành phố với vùng đồng cỏ bên ngoài. *(Cổng chuyển vùng đến Zephyria)*

> Áp dụng mô hình tương tự cho 12 vùng còn lại, điều chỉnh chủ đề, cấp độ và số lượng khu vực theo bảng ở mục 1.

---

## 3. Ý tưởng mở rộng 7 hạng mục trong `home.html`

### 3.1. Bản đồ (MAP) — đã có
- 13 vùng đất, mỗi vùng có trang chủ vùng (`*-0.html`) và các trang chi tiết khu vực.
- Gợi ý thêm: nút "Xem toàn bộ Atlas" ở home, bộ lọc theo chủ đề (rừng, sa mạc, tuyết, biển, không trung).

### 3.2. Mob — đã có
- Mỗi vùng có file `.md` mô tả sinh vật kèm prompt thiết kế tranh AI.
- Gợi ý thêm: hiển thị tỉ lệ rơi item, vùng xuất hiện cụ thể, cấp độ khuyên dùng.

### 3.3. NPC (Hiện đang Soon)
**Loại NPC theo từng vùng:**
| Loại | Vai trò | Ví dụ |
|---|---|---|
| Nhận nhiệm vụ (Quest Giver) | Phân phối nhiệm vụ chính và phụ | Thủ thư thư viện Chronopolis, Hội Mạo Hiểm Giả Valoria |
| Huấn luyện lớp (Class Trainer) | Nhận lớp nhân vật, kiểm tra chỉ số ban đầu | Đền Thờ Nữ Thần Valoria |
| Thương nhân (Merchant) | Mua bán vũ khí, giáp, dược phẩm, nguyên liệu | Khu Chợ Sầm Uất Valoria, Làng Chài Vịnh Lam Ngọc |
| Quản lý bang hội (Guildmaster) | Đăng ký bang, guerra bang, cấp bậc | Từng vùng lớn |
| Thợ rèn (Blacksmith) | Nâng cấp, sửa chữa, chế tạo trang bị | Phố Thợ Rèn Valoria |

**Ví dụ NPC điển hình:**
- **Valoria:** Thủ thư Hội Mạo Hiểm (nhận nhiệm vụ đầu tiên), Thợ rèn Hisa (nâng cấp vũ khí thấp cấp).
- **Zephyria:** Nông dân Lãnh Đạo (nhận nhiệm vụ thu hoạch), Thợ săn zileo (bán thuốc trị nọc độc).
- **Chronopolis:** Keeper of Time (hướng dẫn giải đố thời gian), Pháp sư Thời Gian (huấn luyện kỹ năng không-thời gian).

### 3.4. Potions (Hiện đang Soon)
**Loại thuốc & chất pha chế:**

| Loại | Hiệu ứng | Nguyên liệu gợi ý |
|---|---|---|
| Thuốc hồi HP | Khôi phục máu ngay lập tức | Cỏ máu rồng (Valoria), nấm phù sa (Mycelia) |
| Thuốc hồi Mana | Khôi phục magia | Hoa linh tinh (Sylvanas), tinh thể Lumina |
| Thuốc buff tạm thời | Tăng tấn công/phòng thủ/tiết kiệm trong thời gian | Ngọn lửa Solaria, sương giá Frostpeak |
| Thuốc kháng trạng thái | Chống đơ, chậm, ngủ, độc | Của chuột chũi (Zephyria), cám dê núi |
| Elixir hiếm | Hồi toàn bộ HP + Mana, revive 1 lần | Bảo vật Chronopolis, rồng băng Frostpeak |

**Công thức pha chế (Alchemy — kỹ năng số 04):**
- Cấp 1: Thuốc nhỏ HP/Mana (cỏ Valoria + nước suối Zephyria)
- Cấp 2: Thuốc trung bình (nấm Sylvanas + sa cát Solaria)
- Cấp 3: Thuốc cao cấp (tinh thể Lumina + sương Mistveil)
- Cấp 4: Elixir huyền thoại (vật phẩm Chronopolis + linh khí Aethelgard)

### 3.5. Weapons (Hiện đang Soon)
**3 loại chính:**

| Loại | Icon | Đặc điểm | Vũ khí ví dụ |
|---|---:|---|---|
| Kiếm (Sword) | 🗡️ | Tấn công vừa, defensa trung bình, phù hợp nouvel người | Kiếm Sương Valoria, Kiếm Băng Frostpeak |
| Cung (Bow) | 🏹 | Tấn công từ xa, tốc độ nhanh, defensa thấp | Cung Gió Zephyria, Cung Mây Aethelgard |
| Phù phép (Magic) | 🔮 | Tấn công phép thuật, điều khiển khu vực, tiêu hao mana | Trượng Chronopolis, Ảo Cảm Mistveil |

**Hệ thống cấp bậc vũ khí:**
- Thông thường (Common) → Đáng chú (Uncommon) → Hiếm (Rare) → Huyền thoại (Legendary) → Thần thoại (Mythic).
- Vũ khí đặc trưng từng vùng (ví dụ: "Kiếm Sương Valoria" chỉ rơi/triển khai ở Valoria hoặc khu vực liên quan).

### 3.6. PETs (Hiện đang Soon)
**Thú cưng theo từng vùng đất:**

| Vùng | Thú cưng gợi ý | Loại | Kỹ năng hỗ trợ |
|---|---|---|---|
| Valoria | Sương Sáng Valoria | Hình thú | Tăng HP hồi phục |
| Zephyria | Slime Xanh Lục | Động vật cầm trú | Giảm dano vật lý |
| Sylvanas | Tinh Linh Cung Thủ | Thú đồng hành | Tăng lượt tấn công cung |
| Solaria | Kỳ Nhông Lửa | Thần thú | Tấn công lửa diện rộng |
| Frostpeak | Sói Tuyết Trắng | Thú chiến | Chậm đối thủ |
| Vịnh Lam Ngọc | Rùa Biển Đẹt Trứng | Thú thủy | Tăng phòng thủ dưới nước |
| Archipel | Đại Bàng Hải | Thú bay | Tăng di chuyển trên không |
| Aethelgard | Tinh Linh Trọng Lực | Thần thú | Giảm trọng lực đối thủ |
| Chronopolis | Bọ Bánh Răng | Thú cơ khí | Tăng tốc độ chiêu Técn |
| Lumina | Tinh Thể Hư Ảo | Thần thú | Phản đòn phép thuật |
| Mistveil | Bóng Ma Sương | Thú hư hán | Tăng né tránh |
| Nebula | Nấm Phát Quang | Thú sinh vật lạ | Hồi mana cho chủ nhân |
| Mycelia | Nấm Khổng Lồ | Thú đặc biệt | Tán phát bào tử gây độc |

**Cơ chế PET:**
- Săn bắt hoặc nhận qua nhiệm vụ ở từng vùng.
- Tiến hóa 3 cấp: Thú đồng hành (cấp 1) → Thú chiến (cấp 2) -> Linh thú (cấp 3).
- Kỹ năng hỗ trợ động khi PET cùng đi vào chiến đấu.

### 3.7. SKILLs (đã có cơ bản, có thể mở rộng)
Hiện tại `SKILLs/skills.html` đã có 12 kỹ năng:
- Chiến đấu: Đấu sĩ, Cung thủ, Phù thuỷ.
- Life skill: Pha chế thuốc, Thợ rèn, Khai khoáng, Khai thác gỗ, Chế tạo, Câu cá, Nấu ăn, Trồng trọt, Spellbinding.

**Gợi ý mở rộng:**
- Cây nâng cấp kỹ năng: mỗi kỹ năng có 5 cấp, tiêu hao điểm kỹ năng khi level up.
- Kỹ năng đỉnh cao (Ultimate) mở khóa ở cấp 50, 100, 150.
- Kỹ năng kết hợp (Combo): ví dụ Cung thủ + Pha chế thuốc = tên muni độc.

---

## 4. Luồng tiến độ người chơi đề xuất

1. **Valoria (Cấp 1–5):** Học लड़/Khởi động, nhận lớp, hoàn thành nhiệm vụ hướng dẫn.
2. **Zephyria (Cấp 3–8):** Săn Slime, goblin, cướp đường; học kỹ năng cơ bản.
3. **Sylvanas (Cấp 6–12):** Rừng elf, hang nhện, Enemy cao cấp hơn.
4. **Vịnh Lam Ngọc (Cấp 10–16):** Chiến đấu dưới nước, boss hải tặc.
5. **Solaria (Cấp 9–15):** Sa mạc, bọ cạp, người đá.
6. **Frostpeak (Cấp 12–18):** Tuyết, rồng băng, cung điện băng tinh.
7. **Archipel (Cấp 13–19):** Đảo, chim khổng lồ, rương kho báu giả.
8. **Mistveil (Cấp 14–20):** Sương mù, bóng ma, sự kiện mê hoặc.
9. **Aethelgard (Cấp 16–22):** Đảo bay, trọng lực, sấm sét.
10. **Lumina (Cấp 15–21):** Rừng tinh thể, sinh vật ánh sáng.
11. **Nebula (Cấp 17–23):** Thảo nguyên nấm, sinh vật 뿥 phò.
12. **Mycelia (Cấp 20–26):** Rừng nấm khổng lồ, boss cuối trung kỳ.
13. **Chronopolis (Cấp 18–25+):** Vưởng game cuối, vấn thời gian, boss Trùm cuối.

---

## 5. Gợi ý cải thiện giao diện `home.html`

| Vị trí | Gợi ý |
|---|---|
| Hero stats | Thêm "Số lượng NPC", "Số lượng Pet", "Số lượng Vũ khí" khi các hạng mục ra mắt. |
| Menu-item | Thêm thẻ màu cho cấp độ khuyên dùng (ví dụ: xanh cho 1–5, đỏ cho 20+). |
| Accordion | Thêm nút "Mở tất cả" / "Đóng tất cả" cho 7 thẻ hạng mục. |
| Tìm kiếm | Thêm ô tìm kiếm toàn bộ atlas (theo tên vùng, mob, npc, item). |
| Bộ lọc | Thêm chip lọc theo chủ đề: Rừng, Sa mạc, Tuyết, Biển, Không trung, Thành. |
| Trạng thái Soon | Thay badge "Soon" bằng ngày dự kiến ra mắt hoặc nút "Thông báo khi có". |
| Footer | Thêm liên kết đến tài liệu thiết kế (`game-structure-ideas.md`). |

---

## 6. Cấu trúc dữ liệu gợi ý (JSON)

Để sau này kết nối dữ liệu thật vào `home.html` thay vì hardcode HTML, có thể dùng schema JSON sau:

```json
{
  "region": {
    "id": "valoria",
    "name": "Thánh Quốc Valoria",
    "en": "Holy Kingdom Valoria",
    "number": 1,
    "icon": "🏰",
    "theme": "Thành phố khởi đầu",
    "level": "1-5",
    "areas": 7,
    "url": "MAP/[1]starting city - Thành Quốc valoria/valoria-0.html"
  },
  "npc": {
    "id": "valoria_guildmaster",
    "region": "valoria",
    "name": "Hội trưởng Hội Mạo Hiểm",
    "role": "Quest Giver",
    "location": "Hội Mạo Hiểm Giả",
    "dialog": "Chào lữ khách, muốn nhận nhiệm vụ không?"
  },
  "potion": {
    "id": "small_hp_potion",
    "name": "Thuốc Hồi HP Nhỏ",
    "effect": "Hồi 50 HP ngay lập tức",
    "ingredients": ["Cough máu rồng", "Nước suối Zephyria"],
    "alchemy_level": 1
  },
  "weapon": {
    "id": "valoria_sword",
    "name": "Kiếm Sương Valoria",
    "type": "Sword",
    "rarity": "Uncommon",
    "damage": 12,
    "region": "valoria"
  },
  "pet": {
    "id": "slime_valoria",
    "name": "Slime Sương",
    "region": "valoria",
    "skill": "Tăng HP hồi phục 5%",
    "evolution_stages": 3
  },
  "skill": {
    "id": "dau-si",
    "name": "Đấu sĩ",
    "category": "Chiến đấu",
    "max_level": 5,
    "url": "SKILLs/skills.html#dau-si"
  }
}
```

---

## 7. Lộ trình triển khai các mục "Soon"

| Ưu tiên | Hạng mục | Nội dung cần làm | Mốc tham khảo |
|---|---|---|---|
| 1 | **NPC** | Viết danh sách NPC, vai trò, đối thoại, vị trí cho 13 vùng | Giai đoạn 1 |
| 2 | **Weapons** | Xây dựng 3 loại vũ khí, cấp bậc, vũ khí đặc trưng từng vùng | Giai đoạn 1 |
| 3 | **PETs** | Xác định thú cưng mỗi vùng, kỹ năng hỗ trợ, cơ chế tiến hóa | Giai đoạn 2 |
| 4 | **Potions** | Lập công thức pha chế, nguyên liệu, hiệu ứng theo cấp độ | Giai đoạn 2 |
| 5 | **SKILLs** | Mở rộng cây nâng cấp, kỹ năng đỉnh cao, combo kỹ năng | Giai đoạn 3 |

---

## 8. Kết luận

Tài liệu này là bộ khung ý tưởng để phát triển tiếp các hạng mục còn đang **Soon** trong `home.html` và làm phong phú thêm thế giới MMORPG World. Mọi ý tưởng có thể được điều chỉnh theo tiến độ thực tế và phản hồi từ người chơi.

*Nguồn tham khảo: `README.md` (kiến trúc hệ thống), `home.html` (giao diện Atlas), các file `.md` trong `Home/MOB/` (mô tả sinh vật chi tiết).*
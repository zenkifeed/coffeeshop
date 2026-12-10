# Khách VIP 2.0: spec cải tiến mode chiều khách VIP

- **Dự án:** Quán Cà Phê Nhỏ (`coffeeshop`)
- **Người viết:** Nam (GD)
- **Ngày:** 27/09/2026
- **Người làm:** Claude Code
- **Phạm vi:** Phần 1 (cú rót sướng tay hơn), Phần 2 (mỗi dụng cụ một mini-game), Phần 3 (khách VIP có tính cách). **Không** làm tiến trình dài hạn.

---

## 0. Đọc trước khi làm

1. Tuân thủ `CLAUDE.md`: `npm test` phải đạt hết trước mỗi commit, tác giả commit chỉ ghi `namdp <namdp@ondigames.com>` (đặt qua biến môi trường, không thêm Co-Authored-By), sửa `README.md` và chữ hướng dẫn trong game cùng commit khi cách chơi đổi.
2. Đẩy lên `main` là Vercel tự deploy lên bản chơi thật. **Làm trên nhánh riêng `vip-2`**, chỉ đẩy `main` khi Nam duyệt.
3. Làm theo thứ tự ở mục 13. Mỗi giai đoạn kết thúc bằng `npm test` đạt và một commit.
4. Mọi con số trong spec là **số khởi điểm**. Riêng mục 3 (ràng buộc kinh tế) là luật cứng.
5. Logic thuần (chọn khách, tính tiền, chấm hạng mini-game) phải chạy được trong Node để kiểm thử, không đụng DOM hay Three.js (giữ nguyên cách tách `logic.js` / `game.js` / `scene.js` hiện có).

---

## 1. Mục tiêu và phạm vi

**Vấn đề hiện tại:** cả game có khoảng 120 lượt VIP, lượt nào cũng là cùng một cú giữ rồi thả dài 1,6 giây. Không có gì để giỏi lên, VIP nào cũng giống nhau, trượt thì nhạt, và màn rót che mất quán 3D.

**Mục tiêu:**

- Mỗi lượt VIP khác lượt trước: mỗi dụng cụ có một mini-game riêng, mỗi kiểu khách thêm một luật.
- Mỗi lượt đều sướng tay: có âm thanh, có phản ứng của khách, hỏng thì ra cảnh hài.
- Có lý do để chơi chuẩn: chuỗi vạch vàng.
- **Không phải cân bằng lại cả game** (mục 3).

**Làm:**

- Phần 1: nhịp và tiếng khi rót, mặt khách phản ứng, cảnh hỏng hài, chuỗi vạch vàng, máy quay sà vào bàn VIP thay cho màn che.
- Phần 2: 8 mini-game theo 8 loại dụng cụ (`prop` của trạm).
- Phần 3: 8 kiểu khách VIP (1 thường + 7 có tính cách), có ngoại hình, câu thoại và luật riêng.

**Không làm** (đã bỏ khỏi đề xuất gốc vì phải cân bằng lại cả game):

- Sổ Khách VIP, thanh thân thiết, buff riêng theo khách.
- Quà trang trí góc VIP, Giờ vàng VIP, bảng xếp hạng.
- **Mọi buff giữ lâu dài.** Vì vậy hai ý trong đề xuất gốc được đổi:
  - Nhà Phê Bình không treo bằng khen tăng giá quán nữa. Thay vào đó khách hiện thẻ review có số sao và trả thưởng trong lượt đó.
  - Mèo Hoàng Gia không tặng phụ kiện cho gấu nữa, chỉ thưởng trong lượt.

---

## 2. Hiện trạng code (để định hướng)

| Việc | Chỗ trong code |
|---|---|
| Cấu hình VIP | `src/data.js` → `CFG.vip` (`every`, `wait`, `pour`, `band`, `gold`, `q`, `auto`), `FEATURES.vip`, `VAULT` id `vip` |
| Sinh khách VIP, đồng hồ chờ, gấu pha giúp | `src/logic.js` → `step()` (khách VIP đi thẳng tới `LAYOUT.vipSpot`, slot `-1`; quá `CFG.vip.wait` thì `c.rush = true`, sự kiện `vipRush`) |
| Chấm hạng và trả tiền rót tay | `src/logic.js` → `vipBand(seed)`, `vipGrade(seed, k)`, `serveVip(S, W, id, grade)`, `holdVip()`, `vipWaiting()` |
| Màn rót | `src/game.js` → `vipTappable`, `openVipGame`, `closeVipGame`; DOM `#vipGame`; CSS `.vg-*` trong `style.css` |
| Bong bóng khách VIP | `src/game.js` → `bubbles()` (class `.bub.vip`, nút "Chạm!", thanh chờ `.vt`) |
| Hình khách, vương miện | `src/chars.js` → `buildKid(look)` với `look.vip`; `src/scene.js` → `lookFor(seed)`, góc VIP `buildVipCorner()` |
| Máy quay | `src/scene.js` → `fit()`, `updateCamera()`, `introPose()`, `punch()`, `shake()` |
| Âm thanh | `src/audio.js` → `sfx.tick`, `sfx.perfect`, `sfx.star`, `sfx.meh`, `sfx.combo(n)`, `sfx.vip`, `sfx.cash` |
| Rung | `src/feel.js` → `haptic(kind)`, `motionScale` (giảm chuyển động) |
| Kiểm thử | `tools/selftest.mjs` (khối "Kim cương, Kho báu, tăng tốc, khách VIP, món hot"), `tools/balance.mjs` (người chơi giả rót `'perfect'` ngay khi có khách VIP chờ) |

8 loại dụng cụ và món dùng chúng:

| `prop` | Góc Phố | Sân Vườn | Phố Cổ | Rooftop | Đồi Thông |
|---|---|---|---|---|---|
| `espresso` | Cà phê đen | Caramel latte | Mocha sô-cô-la | Espresso tonic | Cà phê phin Cầu Đất |
| `can` | Cà phê sữa | | Cà phê cốt dừa | | Sữa chua dâu tằm |
| `carton` | Bạc xỉu | Sinh tố bơ | | | |
| `icebin` | Trà đá | | | Cà phê dừa đá xay | |
| `kettle` | Americano | | Cold brew | Cold brew cam sả | Sữa đậu nành nóng |
| `pitcher` | | Latte | Cappuccino | Matcha latte | Cacao nóng |
| `cream` | | Cà phê muối | Cà phê trứng | Affogato kem vani | |
| `syrup` | | Trà đào | | | Trà atiso |

Góc Phố có 5 mini-game, Sân Vườn mở thêm 3 (`pitcher`, `cream`, `syrup`). Từ Phố Cổ trở đi, cái mới đến từ kiểu khách, hình latte art (mục 7.7) và màu món.

---

## 3. Ràng buộc kinh tế (luật cứng)

### 3.1 Mốc gốc

Đo bằng `tools/balance.mjs` (seed 11) trên code hiện tại. Người chơi giả rót `'perfect'` mọi lượt; tiền VIP và kim cương VIP được đếm bằng cách cộng kết quả trả về của `serveVip`:

| Chi nhánh | Thời gian xong | Lượt VIP | Tiền VIP / tổng tiền | Kim cương từ VIP | Kim cương cả chi nhánh |
|---|---|---|---|---|---|
| Góc Phố | 33,1 phút | 18 | 24,7% | 36 | 68 |
| Sân Vườn | 29,3 phút | 20 | 27,0% | 40 | 73 |
| Phố Cổ | 30,8 phút | 25 | 15,7% | 50 | 85 |
| Rooftop Sài Gòn | 29,5 phút | 26 | 23,6% | 52 | 87 |
| Đồi Thông Đà Lạt | 31,3 phút | 28 | 22,7% | 56 | 93 |

**Việc đầu tiên:** thêm cờ `--vip` cho `balance.mjs` để in bảng trên, chạy trên code hiện tại và dán kết quả làm mốc vào `tools/selftest.mjs` (hằng `VIP_BASELINE`). Nếu số đo lại khác bảng trên thì lấy số đo lại.

### 3.2 Luật

Với người chơi giả rót chuẩn mọi lượt (bot trong `balance.mjs`), ở **từng** chi nhánh:

1. Thời gian xong lệch không quá **±10%** so với mốc.
2. Tỷ lệ tiền VIP lệch không quá **±3 điểm %** so với mốc.
3. Kim cương từ VIP lệch không quá **±10%** so với mốc.
4. Các kiểm thử cân bằng đang có vẫn đạt: có thưởng đầu trong 1,5 phút, không chờ quá 7 phút giữa hai lần nhận thưởng, chơi qua được cả chuỗi quán.

Thêm 1–3 thành kiểm thử trong `selftest.mjs`.

### 3.3 Được và không được chỉnh

- **Không đụng:** giá trạm, giá nâng cấp, nhiệm vụ, Kho báu, tăng tốc, món hot, `CFG.vip.every`, `gemsPerStar`, `gemsPerTask`, `gemsMove`.
- **Núm chỉnh chính:** `CFG.vip.q.perfect.mul`. Bot luôn rót chuẩn, nên chỉ số này quyết định ngân sách. Giữ `q.good.mul` khoảng 55–60% của `q.perfect.mul`.
- **Núm phụ** (khi núm chính không đủ): `mul` từng kiểu khách, `CFG.vip.streak`, `CFG.vip.trend`. Góc Phố chưa có Cặp Đôi, Nhà Phê Bình và Mèo nên hệ số trung bình ở đó thấp hơn các chi nhánh sau. Nếu chỉ Góc Phố lệch ngân sách thì chỉnh `mul` của các kiểu khách có ở Góc Phố, đừng chỉnh `q.perfect.mul`.
- **Kim cương:** mỗi lượt VIP tặng kim cương **đúng một lần** theo bảng `q`, lấy theo **hạng thấp nhất** của lượt đó (cả với khách nhiều ly). Không kiểu khách nào tặng thêm kim cương.
- **Bất biến:** trượt (`q.miss.mul`) luôn trả nhiều hơn để gấu pha giúp (`auto.mul`). Phải có kiểm thử cho điều này.

### 3.4 Báo cáo thêm (không phải cổng chặn)

Thêm cờ `--real` cho `balance.mjs`: người chơi giả chấm hạng theo tỷ lệ trúng giả định, in cùng bảng như trên để Nam xem.

- Lượt thường: vạch vàng 40%, ngon 45%, trượt 15%.
- Lượt có biến tấu `zone` hoặc `hideGold`: vạch vàng 25%, ngon 50%, trượt 25%.
- Bà Ngoại: chọn đúng món 85%.

---

## 4. Cấu hình (`src/data.js`)

### 4.1 `CFG.vip`

```js
vip: {
  every: [90, 150], wait: 25,                 // giữ nguyên
  // chấm hạng: mul = hệ số tiền một ly, gems = kim cương cả lượt (tính một lần theo hạng thấp nhất)
  q: { perfect: { mul: 6, gems: 2 }, good: { mul: 3.5, gems: 1 }, miss: { mul: 2, gems: 0 } },
  auto: { mul: 1.5, gems: 0 },                // gấu pha giúp; luôn < q.miss.mul
  streak: { per: 0.1, max: 3 },               // chuỗi vạch vàng: +10% mỗi bậc, tối đa +30%
  trend: { mul: 1.4, dur: { perfect: 30, good: 15, miss: 10 } },  // Idol: khách tới dày hơn trong dur giây
  firstSlow: 0.75,                            // lần đầu gặp một mini-game: mọi chuyển động chậm lại còn 75%
  mini: { /* thông số từng mini-game, mục 7 */ },
},
```

Các trường `pour`, `band`, `gold` cũ chuyển vào `CFG.vip.mini.can` (mục 7.3). Xoá hẳn khỏi `CFG.vip` khi `vipBand` / `vipGrade` không còn dùng.

> Vì sao `q.perfect` từ ×10 xuống ×6: kiểu khách có hệ số riêng (trung bình khoảng ×1,24) và chuỗi vạch vàng (khoảng ×1,3 khi chơi chuẩn) cộng lại ra khoảng ×9,5–10, tức gần bằng ngân sách hiện nay. Chỉnh lại theo mục 3.

### 4.2 `VIP_KINDS` (mới)

```js
// Kiểu khách VIP. w = trọng số khi chọn; gate = điều kiện xuất hiện; mod = biến tấu mini-game;
// mul = hệ số tiền mỗi ly; cups = số ly; wait = giây chờ riêng (mặc định CFG.vip.wait); cd = số lượt VIP phải chờ giữa hai lần xuất hiện.
export const VIP_KINDS = [
  { id: 'normal',  n: 'Khách VIP',          w: 30, gate: {},                    mod: {},                 mul: 1,   cups: 1 },
  { id: 'snob',    n: 'Chú Sành Điệu',      w: 15, gate: { vipN: 3 },           mod: { zone: 0.6 },      mul: 1.5, cups: 1 },
  { id: 'shipper', n: 'Anh Shipper',        w: 15, gate: { vipN: 3 },           mod: { speed: 1.4 },     mul: 1.2, cups: 1, wait: 12 },
  { id: 'idol',    n: 'Idol Livestream',    w: 12, gate: { vipN: 6 },           mod: {},                 mul: 1,   cups: 1, trend: true },
  { id: 'granny',  n: 'Bà Ngoại Lãng Tai',  w: 12, gate: { vipN: 8, open: 3 },  mod: {},                 mul: 1.2, cups: 1, riddle: true },
  { id: 'couple',  n: 'Cặp Đôi Hẹn Hò',     w: 10, gate: { shop: 1 },           mod: {},                 mul: 0.6, cups: 2 },
  { id: 'critic',  n: 'Nhà Phê Bình',       w: 10, gate: { shop: 2 },           mod: { hideGold: true }, mul: 1.5, cups: 1 },
  { id: 'cat',     n: 'Mèo Hoàng Gia',      w: 3,  gate: { shop: 1, open: 3 },  mod: {},                 mul: 0.7, cups: 3, cd: 20 },
];
```

`gate`: `vipN` = số lượt VIP đã xong (cả game), `shop` = chỉ số chi nhánh tối thiểu (0 = Góc Phố), `open` = số trạm đang mở tối thiểu.

Câu thoại từng kiểu (mục 8.3) để trong trường `say` của mỗi kiểu.

### 4.3 Câu đố của Bà Ngoại

Thêm trường `riddle` cho **từng trạm** trong `SHOPS[].stations` (nội dung ở mục 8.4).

---

## 5. Logic (`src/logic.js`)

### 5.1 Chọn kiểu khách

- `pickVipKind(S, W, rng)`: lọc `VIP_KINDS` theo `gate` và `cd`, rồi bốc theo trọng số `w` bằng `rng` truyền vào (để mô phỏng và kiểm thử tái lập được).
- 3 lượt VIP đầu tiên của cả game (`S.vipN < 3`) luôn là `normal`.
- Không bao giờ có hai khách VIP cùng lúc (giữ luật hiện tại).

### 5.2 Đơn hàng

Tạo lúc khách VIP xuất hiện (trong `step()`, chỗ đang tạo `c`):

- `c.kind`: id kiểu khách.
- `c.orders`: mảng id trạm, dài bằng `cups`. `orders[0] === c.st` (vẫn theo luật món hot hiện có). Cặp Đôi bốc ly 2 ngẫu nhiên, có thể trùng món. Mèo bốc 3 món khác nhau nếu đủ trạm mở.
- `c.riddle` (chỉ Bà Ngoại): 3 id trạm đang mở gồm món đúng (`c.st`) và 2 món khác, đã xáo thứ tự.
- Bong bóng khách chỉ hiện icon món `orders[0]`. Riêng Bà Ngoại hiện dấu `?`.

### 5.3 Đồng hồ chờ

Dùng `kind.wait ?? CFG.vip.wait` thay cho `CFG.vip.wait` ở chỗ tính `c.rush`, và ở thanh chờ trên bong bóng (`bubbles()` trong `game.js`, đang chia cho `CFG.vip.wait`). Luật `held` giữ nguyên: đang mở màn chơi thì đồng hồ dừng.

### 5.4 `serveVip` (đổi chữ ký, vẫn nhận kiểu cũ)

```js
// res: 'perfect' | 'good' | 'miss'  (kiểu cũ, coi như một ly)
//   hoặc { grades: ['perfect', 'good', ...], wrong: false }   (wrong: Bà Ngoại chọn sai món)
export function serveVip(S, W, id, res)
```

Cách tính:

1. Thiếu hạng ở ly nào thì coi ly đó là `'miss'`. Nếu `wrong` thì mọi ly bị hạ trần xuống `'good'`.
2. `low` = hạng thấp nhất trong các ly.
3. `bonus = 1 + streak.per × min(S.vipStreak, streak.max)`, tính theo chuỗi **trước** lượt này.
4. Tiền ly `i` = `profitOf(S, orders[i]) × (món hot ? CFG.hot.mul : 1) × q[grade_i].mul × kind.mul × bonus`. Với Bà Ngoại chọn sai thì `kind.mul` lấy 1 (không có lì xì).
5. Kim cương = `q[low].gems` (một lần).
6. Cập nhật chuỗi theo `low`: `perfect` thì +1, `good` giữ nguyên, `miss` về 0.
7. Idol: `W.trend = { mul: CFG.vip.trend.mul, left: max(W.trend?.left || 0, CFG.vip.trend.dur[low]) }`.
8. `S.vipN++`. Nếu là Mèo thì ghi `S.vipCatAt = S.vipN`.
9. Trả về `{ amt, gems, grade: low, grades, c, kind, st, hot, streak: S.vipStreak, streakBefore, bonus, trend }`.

### 5.5 Gấu pha giúp (khách chờ quá giờ)

- Tiền = `profitOf(S, c.st) × (hot) × auto.mul × cups`. Gấu chỉ pha ly đầu, nhân số ly cho gọn. Không kim cương, không `kind.mul`, không `bonus`.
- Lúc có sự kiện `vipRush`: `S.vipStreak = 0`. Sự kiện mang theo chuỗi vừa mất (`lost`) để game báo cho người chơi.
- `S.vipN++` khi gấu đưa ly cho khách VIP.

### 5.6 Khách tới dày hơn (Idol)

- `W.trend` giảm dần theo `dt` trong `step()`. Hết giờ thì phát sự kiện `trendEnd` rồi đặt `W.trend = null`.
- Lúc hẹn giờ khách kế tiếp: `W.spawnT = D.gap * (0.7 + rng() * 0.6) / (W.trend ? W.trend.mul : 1)`.
- `W.trend` nằm trong `W` (thế giới tạm), tải lại trang thì mất. Không tính vào `rate()` hay tiền lúc vắng mặt.

### 5.7 Trạng thái lưu

Thêm vào `freshState()` ở gốc `S`, **không** thêm vào `freshShop()` (để chuyển chi nhánh vẫn giữ):

```js
vipStreak: 0, vipN: 0, vipCatAt: -99,
```

`hydrate()` đã trộn mặc định nên bản lưu cũ tự có `0`.

Trong `cloud.js`, hàm `sameProgress` đang bỏ qua các trường lên xuống được (`money`, `boost`, `seen`…) trước khi so hai bản lưu. `vipStreak` cũng lên xuống được, nên thêm `vipStreak: 0` vào danh sách bỏ qua đó. Nếu không, hai bản chỉ khác nhau ở chuỗi sẽ bị coi là khác tiến trình và bật hỏi chọn bản lưu vô cớ. `vipN` và `vipCatAt` chỉ tăng cùng số khách đã phục vụ nên giữ nguyên.

Lần đầu gặp một mini-game hoặc một kiểu khách: ghi `S.seen['vipg_' + prop]` và `S.seen['vipk_' + kind]`. `newFeatures()` chỉ lọc theo khoá của `FEATURES` nên khoá mới không ảnh hưởng.

### 5.8 Hàm tiện ích xuất ra

- `vipKind(c)` trả về định nghĩa kiểu khách của `c`.
- `vipCups(c)` trả về số ly.
- `vipBonus(S)` trả về hệ số chuỗi hiện tại (để giao diện hiện "+20%").

---

## 6. Phần 1: cú rót sướng tay hơn

Áp dụng cho **mọi** mini-game trừ khi mục 7 nói khác. Ưu tiên: **P0** phải có, **P1** nên có, **P2** làm nếu kịp.

### 6.1 Máy quay sà vào bàn VIP thay cho màn che (P0)

- Mở màn chơi thì máy quay lướt về phía `LAYOUT.vipSpot` (khoảng 0,5 giây, chậm dần về cuối), lại gần hơn một chút, để khách VIP nằm ở **nửa trên** màn hình. Đóng màn thì lướt về vị trí thường.
- API gợi ý: `scene.focus(point | null)`, trộn vào `camBase` / `camTarget` trong `updateCamera()`. Không phá `fit()` khi xoay màn hình hay đổi cỡ cửa sổ.
- Thẻ chơi (`#vipGame`) thành **bảng dưới**: neo đáy màn hình, cao tối đa khoảng 56% màn hình, rộng `min(420px, 100% - 32px)`. Nền phía sau chỉ tối nhẹ, không làm mờ, để vẫn thấy quán.
- Giảm chuyển động (`motionScale < 1`): lướt ngắn và ít lại gần hơn.

### 6.2 Chân dung khách trong thẻ (P0)

- Đầu thẻ có chân dung SVG của khách (mặt tròn kiểu `buildKid`, thêm phụ kiện theo kiểu khách ở mục 8), tên kiểu khách và một bong bóng thoại.
- Mặt đổi theo `mood` mà mini-game báo lên:

| mood | Khi nào | Mặt |
|---|---|---|
| `idle` | Chưa làm gì | Mỉm cười chờ |
| `near` | Sắp vào vùng ngon | Mắt to dần |
| `hold` | Đang trong vạch vàng | Nín thở, má phồng |
| `over` | Quá vùng ngon | Nhăn mặt, lo lắng |
| `love` | Kết quả vạch vàng | Mắt trái tim |
| `smile` | Kết quả ngon | Cười |
| `meh` | Kết quả trượt | Miệng "ơ" |
| `wet` | Cảnh hỏng (tràn, bắn) | Ướt mặt, có giọt nước, lấy tay lau |

- Với game không phải kiểu đổ đầy: `near` khi đang trong vùng xanh, `hold` khi trong vạch vàng, `over` khi vừa ra khỏi vùng xanh.
- Khi có kết quả, khách 3D ngoài quán cũng làm động tác (`love` hoặc `cheer` khi vạch vàng) như hiện nay.

### 6.3 Nhịp và tiếng (P0)

- `sfx.tick` nhận thêm tham số cao độ `0..1`. Với mini-game kiểu đổ đầy, tiếng tick cao dần theo mực nước.
- Lần đầu vào vạch vàng trong một lượt: tiếng `ding` nhẹ và rung `pour`.
- Kết quả: vạch vàng thì `sfx.perfect` và rung `perfect`, ngon thì `sfx.star`, trượt thì `sfx.meh` và rung `error`.
- Mini-game kiểu đổ đầy **rót nhanh dần**: `dk/dt = (a + b·k) / T`, với `a = 0.6`, `b = 0.8`, `T` = thời gian rót của game đó. Đổ từ rỗng tới đầy mất khoảng `1,06 × T`. Canh theo cảm giác thay vì đếm giây.

### 6.4 Cảnh hỏng thành cảnh hài (P0)

- Mỗi mini-game có một "cảnh hỏng" riêng (mục 7): tràn ly, phụt hơi, đá văng, siro bắn…
- Cảnh hỏng không phạt thêm, vẫn chấm hạng như bình thường. Chỉ thêm hình, tiếng (`sfx.splash` mới), mặt `wet` và một câu thoại `spill` của khách.
- **P2:** nếu có gấu đang rảnh, một bạn gấu đi tới mép quầy gần bàn VIP, đứng lau khoảng 1,2 giây rồi về chỗ. Làm trong `logic.js` bằng trạng thái nhân viên mới `wipe` để mô phỏng tính đúng thời gian gấu bận.

### 6.5 Chuỗi vạch vàng (P0)

- Đầu thẻ có chip chuỗi khi `S.vipStreak ≥ 1`: icon lửa (`ICON.flame`), số bậc và "+N%".
- Vạch vàng làm chuỗi tăng: chip nảy lên, phát `sfx.combo(n)`.
- Mất chuỗi (trượt hoặc để gấu pha giúp) khi chuỗi đang ≥ 2: toast "Mất chuỗi vạch vàng (N)".
- Bong bóng khách VIP trong quán hiện nhỏ icon lửa và số khi chuỗi ≥ 2.

### 6.6 Không cho chơi lại để gỡ (P0)

- Nút ✕ chỉ hiện **trước lần chạm đầu tiên** vào mini-game đầu tiên của lượt. Chạm rồi là phải chơi hết lượt (cả ly 2, ly 3 của Cặp Đôi và Mèo).
- Chuyển tab hoặc ẩn trang giữa chừng: đóng màn, bỏ kết quả, khách vẫn chờ (giữ như hiện nay).

---

## 7. Phần 2: mỗi dụng cụ một mini-game

### 7.1 Khung chung

**Tách hai file mới:**

- `src/vipmini.js` (**thuần**, chạy được trong Node): thông số từng game tính từ seed và biến tấu, cùng hàm chấm hạng từ nhật ký thao tác.
  - `miniParams(prop, seed, mod, shopIndex)` trả về object thông số đã áp biến tấu.
  - `gradeMini(prop, params, log)` trả về `{ grade, info }`.
- `src/vipgames.js` (DOM): vẽ và nhận thao tác từng game.
  - `mountMini(prop, stageEl, ctx)` trả về `{ destroy() }`.
  - `ctx = { params, drink: { n, c, ice }, first, sfx, haptic, onInput(), onMood(mood), onDone(grade, info) }`.
  - `onInput()` được gọi ở lần chạm đầu (để ẩn nút ✕). `info` gồm `{ spill: boolean, caption: string }`.

`vipBand` / `vipGrade` cũ gộp vào game `can`.

**Luật chung:**

- Một ngón tay, chơi được bằng chuột. Dùng pointer events, vùng chơi đặt `touch-action: none`.
- Mỗi game kéo dài 1,5–5 giây. Game nào cũng có giới hạn thời gian, hết giờ thì tự chấm với trạng thái hiện tại.
- Ba hạng như cũ: `perfect` (vạch vàng) / `good` (ngon) / `miss` (trượt).
- Vị trí mục tiêu (vạch, vùng, số viên đá, hình latte art…) tính từ `seed` của khách. Mở lại màn cho cùng khách thì ra đúng như cũ.
- Dòng hướng dẫn ngắn ở dưới vùng chơi, luôn hiện.
- Lần đầu gặp game này (`!S.seen['vipg_' + prop]`): mọi chuyển động nhân `CFG.vip.firstSlow`, thêm bàn tay gợi ý chuyển động.

**Biến tấu** (`mod`, lấy từ kiểu khách):

| Biến tấu | Tác dụng |
|---|---|
| `zone: k` | Nhân bề rộng vùng ngon, vạch vàng, bán kính dung sai và cửa sổ thời gian với `k` |
| `speed: k` | Nhân mọi tốc độ chuyển động (rót, kim, ly, muỗng, nhịp) với `k`; chia các giới hạn thời gian cố định (kettle, pitcher) cho `k`. Không đổi bề rộng vùng |
| `hideGold: true` | Ẩn chỉ báo vạch vàng trên màn hình; vẫn chấm như cũ |

### 7.2 `espresso`: Chiết shot

- **Hình:** đồng hồ áp suất bán nguyệt. Vùng xanh có dải vàng ở giữa, bên dưới là thanh "shot" đầy dần.
- **Điều khiển:** giữ để bơm áp (kim lên), thả thì kim tụt. Kim có rung nhẹ (sóng sin cộng nhiễu nhỏ).
- **Thông số khởi điểm:**
  - Giữ từ đáy lên đỉnh mất khoảng 0,8 giây; thả từ đỉnh về đáy mất khoảng 1,0 giây; rung ±0,04.
  - Vùng xanh rộng 0,30, vạch vàng 0,10, tâm theo seed trong khoảng [0,45; 0,75] (trên thang 0..1).
- **Chấm:** thanh shot đầy tới 1 thì xong. Kim trong vùng xanh thì thanh đầy 0,5 mỗi giây, trong vạch vàng 1,0 mỗi giây, ngoài vùng xanh thì đứng yên.
  - Xong trong ≤ 1,9 giây tính từ lần chạm đầu: `perfect`.
  - Xong trong ≤ 4,0 giây: `good`.
  - Hết 4,0 giây chưa xong: `miss` ("Shot nhạt thếch…").
- **Cảnh hỏng:** kim chạm đỉnh thì máy phụt hơi nước, khung chơi rung, khách giật mình (`over`).
- **Tiếng:** máy rì rì theo áp suất; tiếng tick cao dần theo thanh shot.

### 7.3 `can`: Rót hai tầng

Kế thừa cú rót hiện tại.

- **Hình:** ly thuỷ tinh như `.vg-cup`, có hai cặp vạch (tầng sữa và tầng cà phê).
- **Điều khiển:** giữ để rót sữa đặc (màu `#f3e2b8`), thả ở vạch 1. Nghỉ 0,3 giây, rồi giữ để rót món (màu `drink.c`), thả ở vạch 2.
- **Thông số khởi điểm:**
  - `T = 1,6` giây, rót nhanh dần (6.3).
  - Tầng 1: tâm theo seed trong [0,22; 0,34], vùng ngon 0,16, vạch vàng 0,07.
  - Tầng 2: tâm trong [0,62; 0,80], vùng ngon 0,22, vạch vàng 0,08.
- **Chấm:** mỗi tầng chấm như `vipGrade` cũ. Hạng cả ly là hạng thấp hơn của hai tầng. Tầng 1 rót lố qua vùng ngon của tầng 2 thì dừng luôn, tính `miss`.
- **Cảnh hỏng:** rót tới miệng ly thì tràn: nước trào xuống thân ly, bắn lên chân dung khách (`wet`).

### 7.4 `carton`: Ly chạy

- **Hình:** ly trôi qua lại trên bàn (khách đang xoay ly, không chịu để yên), hộp sữa phía trên đi theo ngón tay. Lúc vào game, hộp tự lắc 0,6 giây cho vui (không chấm).
- **Điều khiển:** đặt ngón xuống là rót. Giữ ngón và kéo ngang để hộp đi theo ly. Nhấc tay là kết thúc. Dòng rót chỉ vào ly khi vòi nằm trên miệng ly; lệch ra thì nước đổ ra bàn.
- **Thông số khởi điểm** (toạ độ ngang vùng chơi từ −1 tới 1):
  - Ly trôi 0,6 đơn vị mỗi giây, đổi hướng ở các điểm tính từ seed (không chỉ ở mép).
  - Miệng ly ±0,16.
  - Ly đầy trong 1,6 giây nếu rót trúng liên tục, rót nhanh dần (6.3).
  - Vạch như cú rót một tầng: tâm trong [0,55; 0,80], vùng ngon 0,24, vạch vàng 0,09.
- **Chấm:** nhấc tay (hoặc hết 5 giây tính từ lần chạm đầu) thì chấm mực nước theo vạch. Hạ một hạng nếu lượng đổ ra bàn > 25% lượng đã rót.
- **Cảnh hỏng:** bàn loang sữa, khách nhấc chân lên tránh.

### 7.5 `icebin`: Đếm đá

- **Hình:** muỗng đá chạy qua lại phía trên, ly đứng yên ở vị trí theo seed. Miệng ly có vòng vàng ở giữa. Bong bóng khách ghi "N viên thôi nhé!".
- **Điều khiển:** chạm để thả một viên. Viên rơi thẳng xuống từ vị trí muỗng lúc chạm, mất 0,35 giây.
- **Thông số khởi điểm** (toạ độ ngang vùng chơi từ −1 tới 1):
  - `N = 2 + floor(seed × 3)`, tức 2–4 viên. Muỗng có `N + 2` viên.
  - Muỗng chạy qua lại 1,0 đơn vị mỗi giây.
  - Ly: tâm theo seed trong [−0,5; 0,5], miệng ±0,18, vòng vàng ±0,07. Tức là mỗi lần muỗng đi qua có khoảng 0,36 giây để thả trúng ly và 0,14 giây để trúng vòng vàng.
- **Chấm:** game dừng khi có đủ N viên trong ly, khi hết đá, hoặc sau 6 giây.
  - Đủ N viên, không viên nào rơi ra ngoài, viên nào cũng trúng vòng vàng: `perfect`.
  - Đủ N viên: `good`.
  - Hết đá hoặc hết giờ mà chưa đủ: `miss`.
- **Cảnh hỏng:** viên đá trượt văng ra, nảy trên bàn, có một viên trúng đầu gấu ("cốp").
- **Tiếng:** "cạch" khi đá vào ly (cao dần theo số viên), "cốp" khi trượt.

### 7.6 `kettle`: Rót vòng tròn

- **Hình:** phễu nhìn từ trên xuống, vòng chấm hướng dẫn, dòng nước theo ngón tay, bột cà phê sẫm dần ở chỗ đã rót.
- **Điều khiển:** kéo ngón tay vẽ vòng tròn quanh phễu. Nhấc tay là kết thúc.
- **Thông số khởi điểm** (bán kính phễu = 1):
  - Thời lượng 3 giây tính từ lần chạm đầu (chia cho `speed`).
  - Bán kính mục tiêu 0,6; vùng xanh ±0,18; vòng vàng ±0,08.
- **Chấm:** lấy mẫu vị trí ngón tay mỗi khung hình. Đếm số vòng = |tổng góc quay| / 2π.
  - ≥ 70% mẫu nằm trong vòng vàng và ≥ 2 vòng: `perfect`.
  - ≥ 65% mẫu nằm trong vùng xanh và ≥ 1,5 vòng: `good`.
  - Còn lại: `miss`.
- **Cảnh hỏng:** rót ra ngoài phễu thì nước bắn tung toé ra khay.

### 7.7 `pitcher`: Vẽ latte art

- **Hình:** mặt ly sữa màu `drink.c`, có nét chấm mẫu và chấm tròn ở điểm bắt đầu. Nét vàng mờ (vùng vàng) nằm dọc nét mẫu.
- **Điều khiển:** đặt ngón vào chấm bắt đầu rồi kéo theo nét, một nét liền. Nhấc tay là kết thúc.
- **Hình mẫu** (một nét liền, 40–60 điểm, toạ độ chuẩn hoá, khai báo trong `vipmini.js`): chọn theo seed trong các hình đã mở ở chi nhánh hiện tại.

| Chi nhánh | Hình có thể ra |
|---|---|
| Sân Vườn | Trái tim |
| Phố Cổ | Trái tim, Chiếc lá |
| Rooftop | Trái tim, Chiếc lá, Hoa tulip |
| Đồi Thông | Trái tim, Chiếc lá, Hoa tulip, Mặt gấu |

- **Thông số khởi điểm:** tối đa 4 giây (chia cho `speed`); dung sai xanh 0,09, vàng 0,05.
- **Chấm:**
  - Độ phủ = tỷ lệ điểm mẫu có điểm vẽ nằm trong dung sai.
  - Chống vẽ bừa: nếu khoảng cách trung bình từ điểm vẽ tới nét mẫu > 1,5 × dung sai xanh thì hạ một hạng.
  - Độ phủ vàng ≥ 80%: `perfect`. Độ phủ xanh ≥ 60%: `good`. Còn lại: `miss`.
- **Kết quả:** hiện đúng hình người chơi vừa vẽ trên mặt ly, kèm lời khách. Vẽ méo thì khách nhận xét cho vui ("Con gấu này… hơi giống khoai tây").

### 7.8 `cream`: Đánh bông

- **Hình:** bát kem nhìn nghiêng, cây đánh trứng theo ngón tay, lớp bọt dâng lên, có vạch ở thành bát.
- **Điều khiển:** giữ và xoay ngón tay thành vòng (bán kính bao nhiêu cũng được). Xoay càng nhanh bọt càng dâng. Nhấc tay là kết thúc.
- **Thông số khởi điểm:**
  - Mỗi vòng xoay tăng mức bọt 0,12 (nhân `speed`); không xoay thì bọt tụt 0,05 mỗi giây.
  - Vạch: tâm trong [0,55; 0,80], vùng ngon 0,26, vạch vàng 0,09.
  - Tối đa 5 giây.
- **Chấm:** nhấc tay (hoặc hết giờ) thì chấm mức bọt theo vạch. Mức bọt chạm 1 thì xẹp, tính `miss`.
- **Cảnh hỏng:** bọt xẹp "phụt", kem bắn lên mặt khách.

### 7.9 `syrup`: Nhỏ theo nhịp

- **Hình:** chai siro lắc qua lại trên miệng ly. Mỗi lần miệng chai qua giữa ly là một nhịp; một vòng tròn thu nhỏ báo lúc tới nhịp và đổi vàng trong cửa sổ vàng. Ly có các lớp màu chuyển dần (trà đào kiểu hoàng hôn).
- **Điều khiển:** chạm đúng nhịp để nhỏ một giọt, 3 nhịp. Có một nhịp dẫn "1–2–3" trước khi bắt đầu.
- **Thông số khởi điểm:** mỗi nhịp 0,7 giây (chia cho `speed`); cửa sổ vàng ±70 ms, xanh ±150 ms.
- **Chấm từng giọt** (lệch thời gian so với nhịp gần nhất): vàng 2 điểm, xanh 1 điểm, ngoài cửa sổ hoặc bỏ nhịp 0 điểm.
  - Tổng ≥ 5: `perfect`. Tổng ≥ 3: `good`. Còn lại: `miss`.
- **Cảnh hỏng:** giọt lệch bắn ra ngoài ly, dính lên bàn thành vệt.
- **Tiếng:** tick nhịp dẫn; mỗi giọt trúng cao hơn giọt trước.

---

## 8. Phần 3: khách VIP có tính cách

### 8.1 Tổng quan

| Kiểu | Luật thêm | Thưởng |
|---|---|---|
| Khách VIP (thường) | Không | Theo bảng `q` |
| Chú Sành Điệu | `zone: 0.6`: vùng ngon và vạch vàng hẹp lại | `mul` 1,5 |
| Anh Shipper | Chờ 12 giây; `speed: 1.4` | `mul` 1,2 (tiền boa) |
| Idol Livestream | Đang quay trực tiếp: khung LIVE, bình luận bay | Khách tới dày hơn ×1,4 trong 30 / 15 / 10 giây theo hạng |
| Bà Ngoại Lãng Tai | Gọi món bằng câu đố, chọn 1 trong 3 món rồi mới pha | Đúng: `mul` 1,2 (lì xì). Sai: pha món đã chọn, trần hạng là `good`, không lì xì |
| Cặp Đôi Hẹn Hò | 2 ly liền nhau (có thể là 2 mini-game khác nhau) | `mul` 0,6 mỗi ly. Cả hai ly vạch vàng thì tim bay khắp quán |
| Nhà Phê Bình | `hideGold`: không thấy vạch vàng | `mul` 1,5; thẻ review số sao khi rời quán |
| Mèo Hoàng Gia (hiếm) | 3 ly liền nhau | `mul` 0,7 mỗi ly. Cả ba ly vạch vàng thì ăn mừng lớn |

- Mọi kiểu khách đều đội vương miện (dấu hiệu nhận ra khách VIP), thêm phụ kiện riêng.
- Lần đầu gặp một kiểu khách (`!S.seen['vipk_' + id]`): đầu thẻ hiện một dòng giải thích luật của khách đó.
- Toast lúc khách xuất hiện: `${kind.n} đang ngồi ở bàn VIP!` cộng một câu `say.hi`.

### 8.2 Ngoại hình (`chars.js`, `scene.js`)

`buildKid(look)` nhận thêm `look.acc` (id kiểu khách). Dựng bằng hình khối như các phần khác của game:

| Kiểu | Phụ kiện 3D | Màu áo |
|---|---|---|
| normal | Như hiện nay | Vàng `0xffd166` |
| snob | Kính một tròng có dây, ria mép cong, nơ cổ | Nâu đậm |
| shipper | Thùng giao hàng sau lưng, áo khoác | Xanh lá |
| idol | Kính râm hình tim, tay cầm gậy selfie có điện thoại | Hồng |
| granny | Tóc bạc búi, khăn len, kính tròn | Tím nhạt |
| couple | Hai hình nhân ngồi cạnh nhau (một tóc búi), mỗi người một vương miện nhỏ | Hai màu khác nhau |
| critic | Mũ nồi, kính cận, tay cầm sổ tay | Xám |
| cat | Mô hình mèo mới `buildCat()` (đầu tròn, tai nhọn, đuôi), áo choàng đỏ và vương miện | — |

- **Cặp Đôi:** trong logic vẫn **một** khách. Cảnh 3D dựng thêm một hình nhân "bạn đi cùng" ngồi ở ghế thứ hai. Thêm `LAYOUT.vipSpot2` cạnh `vipSpot` và một ghế nệm nữa trong `buildVipCorner()`.
- **Mèo:** `buildCat()` cần tối thiểu động tác `love` và `cheer`, và một hằng vị trí đầu cho `headScreen`. Nếu khó thì tạm dùng `buildKid` đội mũ tai mèo, ghi chú lại để Nam biết.
- Chân dung SVG trong thẻ (6.2) có cùng phụ kiện.

### 8.3 Câu thoại (`VIP_KINDS[].say`)

Mỗi lần bốc ngẫu nhiên một câu trong nhóm. `hi` dùng cho toast và bong bóng khi mở thẻ; `perfect` / `good` / `miss` hiện ở kết quả; `spill` hiện ở cảnh hỏng.

**normal**

- hi: "Nghe nói chủ quán tự tay pha, tôi ghé thử đây!" · "Cho tôi một ly thật đặc biệt nhé."
- perfect: "Chuẩn không cần chỉnh!" · "Ly này đáng đồng tiền bát gạo!"
- good: "Ngon đó nha!" · "Được lắm, lần sau ghé tiếp."
- miss: "Ờm… cũng uống được." · "Lần sau cố lên nhé chủ quán."
- spill: "Ối, tràn ra tay tôi rồi!" · "Ly này… hơi bị nhiều."

**snob**

- hi: "Hồi quán cậu còn là cái xe đẩy, tôi đã uống rồi." · "Tôi chỉ uống ly nào chuẩn từng mi-li-mét."
- perfect: "Hừm… được. Rất được." · "Cuối cùng cũng có người hiểu tôi."
- good: "Tạm chấp nhận." · "Thiếu một chút tinh tế, nhưng thôi."
- miss: "Cậu đang đùa với tôi đấy à?" · "Kính của tôi rơi mất vì sốc."
- spill: "Bộ vest may đo của tôi!" · "Ria mép tôi ướt hết rồi!"

**shipper**

- hi: "Nhanh giùm em, còn 12 đơn nữa!" · "Anh ơi lẹ lẹ, khách em đang chờ!"
- perfect: "Đỉnh! 5 sao cho quán, em boa thêm nè!" · "Chuẩn luôn, em chạy đây!"
- good: "Ổn áp, em đi nha!" · "Được rồi anh, cảm ơn nha!"
- miss: "Thôi kệ, em chạy đây!" · "Không kịp chê nữa, đi đây!"
- spill: "Ướt hết thùng hàng rồi anh ơi!" · "Để em lau đỡ bằng áo mưa."

**idol**

- hi: "Hello cả nhà, hôm nay mình review quán gấu nè!" · "Mọi người bấm tim để chủ quán rót đẹp nha!"
- perfect: "Trời ơi đẹp xỉu, cả nhà ghé quán liền nha!" · "Ly này lên xu hướng chắc luôn!"
- good: "Cũng xinh nè, mọi người thấy sao?" · "Ổn nha, quán được 4 tim!"
- miss: "Ơ… thôi coi như clip hài nha cả nhà." · "Ly này để làm video thử thách nhé."
- spill: "Tràn luôn! Clip này chắc viral quá!" · "Đang live mà tràn ly, cứu!"
- Bình luận bay trong lúc chơi: "rót đi anh ơi" · "tới vạch chưa?" · "hồi hộp quá" · "gấu dễ thương vậy" · "tràn tràn tràn" · "chấm hóng" · "xin địa chỉ quán"

**granny**

- hi: câu đố của món (8.4)
- đúng món: "Đúng rồi, con giỏi ghê! Bà lì xì nè." · "Ờ, đúng món bà thích đó con."
- sai món: "Ủa bà gọi món này hả? Thôi uống luôn cho vui." · "Cái này hơi lạ, mà thôi bà uống."
- perfect: "Ngon như hồi bà còn con gái!" · "Mai bà rủ hội dưỡng sinh tới."
- good: "Được đó con." · "Vừa miệng bà."
- miss: "Hơi nhạt, mà thôi, bà thương." · "Con pha giống ông nhà bà pha ghê."
- spill: "Trời đất ơi, ướt khăn len của bà!" · "Từ từ thôi con, bà có vội đâu."

**couple**

- hi: "Tụi mình hẹn hò lần đầu, pha giúp hai ly thật xinh nha!" · "Hôm nay kỷ niệm một năm của tụi mình đó!"
- perfect (cả hai ly): "Ly của anh với ly của em đẹp y như nhau!" · "Cảm ơn chủ quán, tụi mình sẽ quay lại!"
- good: "Dễ thương ghê!" · "Tụi mình thích lắm!"
- miss: "Không sao, có nhau là được rồi." · "Ly hơi lạ, nhưng hẹn hò vẫn vui."
- spill: "Anh ơi, áo em!" · "Ôi, khoảnh khắc đáng nhớ thật…"

**critic** (lúc chơi không nói, chỉ ghi chép; bong bóng hiện "…" và tiếng bút sột soạt)

- hi: "Tôi sẽ chấm điểm. Đừng để ý tôi." · "…"
- Thẻ review khi khách rời quán (vạch vàng 3 sao, ngon 2 sao, trượt 1 sao):
  - 3 sao: "Tuyệt tác. Tôi sẽ viết hẳn một trang về quán này." · "Hoàn hảo, như một bản nhạc jazz."
  - 2 sao: "Ổn định, có tiềm năng." · "Đáng thử, nhưng chưa làm tôi rơi nước mắt."
  - 1 sao: "Tôi đã có những kỳ vọng. Giờ thì không." · "Hương vị… đáng để suy ngẫm, theo nghĩa xấu."
- spill: "Cà phê dính lên sổ tay của tôi rồi."

**cat**

- hi: "Meo. (Ta muốn ba ly. Ngay.)" · "Meo meo. (Hoàng gia không xếp hàng.)"
- perfect: "Meooo~ (Ta phong ngươi làm pha chế hoàng gia.)" · "Rừ rừ… (Tạm được với ta.)"
- good: "Meo. (Chấp nhận.)" · "Meo? (Cũng được đấy.)"
- miss: "Hừ! (Ta đi đây.)" · "Meo… (Thất vọng.)"
- spill: "MEO!! (Lông ta ướt rồi!)" · "Phì! (Ngươi dám?)"

### 8.4 Câu đố của Bà Ngoại (`riddle` của từng trạm)

| Chi nhánh | id | Món | Câu đố |
|---|---|---|---|
| Góc Phố | `den` | Cà phê đen | "Cho bà cái món đen thui, đắng như thuốc bắc mà ai cũng ghiền đó con." |
| Góc Phố | `sua` | Cà phê sữa | "Cái món nâu nâu, có sữa đặc ngọt lịm nằm dưới đáy ly ấy." |
| Góc Phố | `bacxiu` | Bạc xỉu | "Món nhiều sữa hơn cà phê, trắng trắng như tóc bà nè." |
| Góc Phố | `trada` | Trà đá | "Thứ nước quán nào cũng cho không, mà bà thích uống ở quán con." |
| Góc Phố | `ame` | Americano | "Cái món cà phê pha loãng mấy đứa Tây ba lô hay uống đó con." |
| Sân Vườn | `latte` | Latte | "Món có vẽ hình trái tim trên mặt, bà uống cho trẻ lại." |
| Sân Vườn | `muoi` | Cà phê muối | "Cà phê gì mà mằn mặn, kem béo béo, nghe nói ở Huế nổi lắm." |
| Sân Vườn | `tradao` | Trà đào | "Món có miếng trái màu hồng hồng, ngọt ngọt thơm thơm." |
| Sân Vườn | `sinhto` | Sinh tố bơ | "Cái món xanh xanh sền sệt, béo ngậy, xay từ trái ngoài vườn." |
| Sân Vườn | `caramel` | Caramel latte | "Món có sốt đường thắng vàng óng, thơm như kẹo kéo hồi xưa." |
| Phố Cổ | `trung` | Cà phê trứng | "Món có lòng đỏ đánh bông, hồi xưa ông ngoại con hay dẫn bà đi uống." |
| Phố Cổ | `cotdua` | Cà phê cốt dừa | "Cà phê gì mà trắng trắng, thơm mùi dừa Bến Tre đó con." |
| Phố Cổ | `coldbrew` | Cold brew | "Cái món cà phê ngâm nước lạnh cả đêm, chờ lâu mà ngon." |
| Phố Cổ | `capu` | Cappuccino | "Cái món bọt sữa bông như mây, rắc bột nâu nâu ở trên." |
| Phố Cổ | `mocha` | Mocha sô-cô-la | "Cà phê trộn sô-cô-la, vừa như cà phê vừa như kẹo." |
| Rooftop | `tonic` | Espresso tonic | "Cà phê gì mà sủi tăm lăn tăn như nước ngọt vậy con?" |
| Rooftop | `matcha` | Matcha latte | "Món xanh lè màu lá chuối, trà bột của Nhật đó." |
| Rooftop | `duaxay` | Cà phê dừa đá xay | "Món dừa xay lạnh buốt, uống một hơi là buốt óc." |
| Rooftop | `camsa` | Cold brew cam sả | "Cà phê ủ lạnh mà có mùi cam với sả, nghe lạ lạ." |
| Rooftop | `affogato` | Affogato kem vani | "Viên kem vani chan cà phê nóng lên trên, vừa nóng vừa lạnh." |
| Đồi Thông | `cacao` | Cacao nóng | "Món nâu nâu nóng hổi, ngồi cạnh lò sưởi uống là hết lạnh." |
| Đồi Thông | `dauna` | Sữa đậu nành nóng | "Sữa làm từ hạt đậu, nóng nóng, sáng nào bà cũng uống." |
| Đồi Thông | `atiso` | Trà atiso | "Trà nấu từ cái bông Đà Lạt trồng nhiều, uống mát gan." |
| Đồi Thông | `caudat` | Cà phê phin Cầu Đất | "Cà phê phin hạt trồng trên đồi Cầu Đất đó con, đậm lắm." |
| Đồi Thông | `dautam` | Sữa chua dâu tằm | "Món chua chua ngọt ngọt, màu tím hồng như trái dâu tằm." |

**Màn đố:** thẻ hiện câu đố và 3 ô món (icon `drinkIcon` và tên) theo `c.riddle`. Chọn xong thì vào mini-game của **món đã chọn**; `wrong = (món chọn !== c.st)`. Chưa chọn thì vẫn đóng được bằng ✕. Chọn là tính như lần chạm đầu (6.6).

### 8.5 Chi tiết riêng

- **Idol:**
  - Trong thẻ có chữ "LIVE" nhấp nháy, số người xem tăng dần, bình luận bay từ dưới lên (không che vùng chơi).
  - Lúc khách tới dày hơn: toast "Quán lên xu hướng! Khách đổ về trong N giây" (trượt thì "Clip fail viral…"). Có một chip đếm ngược trên thanh trên, cùng phong cách với nút tăng tốc. Sự kiện `trendEnd` thì chip biến mất.
- **Cặp Đôi / Mèo:**
  - Đầu thẻ ghi "Ly 1/2", "Ly 2/3"… Xong mỗi ly thì hiện kết quả ly đó 0,6 giây, rồi chuyển sang mini-game ly kế.
  - Tiền bay ra một lần ở cuối.
  - Ăn mừng lớn khi mọi ly vạch vàng: `scene.cheerAll()`, tim và confetti khắp quán, `scene.punch`.
- **Nhà Phê Bình:** kết quả trong thẻ chỉ hiện "Ông ấy ghi chép gì đó…". Hạng thật hiện ở thẻ review (sao và một câu) nổi lên 2 giây sau khi đóng màn, lúc khách đứng dậy.
- **Anh Shipper:** thanh chờ trên bong bóng chạy nhanh hơn; trong thẻ khách rung chân sốt ruột.

---

## 9. Luồng màn chơi (`game.js`)

`openVipGame(id)` thành bộ điều phối:

```
chạm khách VIP
  → máy quay sà vào bàn VIP (6.1), mở bảng dưới, holdVip(true)
  → [Bà Ngoại] màn đố → chọn món
  → với mỗi ly i trong orders:
       mountMini(prop của món ly i, …) → chơi → onDone(grade_i)
       hiện kết quả ly (0,6 giây nếu còn ly tiếp)
  → L.serveVip(S, W, id, { grades, wrong })
  → kết quả cuối: câu thoại, chip chuỗi, âm thanh và rung (6.3–6.5)
  → đóng bảng, máy quay về, tiền và kim cương bay từ khách về két (như hiện nay)
  → [Nhà Phê Bình] thẻ review sau 2 giây
```

- `R.vip` giữ trạng thái luồng (ly hiện tại, các hạng, đã chạm chưa, handle `destroy` của game hiện tại).
- `closeVipGame()` gọi `destroy()` của mini-game đang mở, bỏ lắng nghe sự kiện, `holdVip(false)`, trả máy quay về.
- Toast `vipRush` hiện "chỉ được gấp 1,5" (dấu phẩy thập phân như chỗ khác trong game) và báo mất chuỗi nếu có.
- Giữ nguyên các chặn hiện có: không mở khi đang có modal, đang tạm dừng, hay đang mở một khách VIP khác.

---

## 10. Hình, tiếng, CSS

- `audio.js`: `sfx.tick(pitch)`, `sfx.splash`, `sfx.clink(n)` (đá vào ly), `sfx.meow`, `sfx.shutter` (idol chụp ảnh), `sfx.scribble` (nhà phê bình), `sfx.whisk` (tiếng đánh kem lặp khi đang xoay). Tất cả tạo bằng code như các tiếng hiện có; tôn trọng `opts.sound`.
- `style.css`: bảng dưới `#vipGame`, khung chân dung, chip chuỗi, chip xu hướng, thẻ review. Dùng lại biến màu hiện có (`--panel`, `--ink`, `--mint`, `--red`…). Vừa màn hình điện thoại 360px, lề 16px, không cuộn ngang.
- Giảm chuyển động: giảm rung khung, giảm hạt bay, giữ nguyên cơ chế và thời gian chấm.
- Không thêm thư viện hay tệp ảnh ngoài. Mọi hình vẽ bằng code (SVG, DOM, Three.js) như phần còn lại của game.

---

## 11. Kiểm thử (`tools/selftest.mjs`, `tools/balance.mjs`)

Sửa các kiểm thử VIP hiện có cho khớp chữ ký mới (ví dụ phép so `r.amt` với `q.perfect.mul` phải nhân thêm `kind.mul` và `bonus`). Thêm kiểm thử mới:

**Chọn khách và đơn hàng**

- [ ] 3 lượt VIP đầu luôn là `normal`.
- [ ] Mỗi kiểu chỉ ra khi đạt `gate`: Bà Ngoại cần ≥ 3 trạm mở, Cặp Đôi từ Sân Vườn, Nhà Phê Bình từ Phố Cổ, Mèo cách nhau ≥ 20 lượt.
- [ ] Bốc nhiều lần với rng cố định: tỷ lệ từng kiểu gần với trọng số (sai số hợp lý).
- [ ] `orders` dài bằng `cups`, `orders[0] === c.st`. Mèo có 3 món khác nhau khi đủ trạm. `c.riddle` có món đúng và 3 món khác nhau.

**Tính tiền và chuỗi**

- [ ] Khách nhiều ly: tiền bằng tổng từng ly; kim cương một lần theo hạng thấp nhất.
- [ ] Chuỗi: vạch vàng +1, ngon giữ nguyên, trượt về 0, gấu pha giúp về 0; `bonus` dừng ở `1 + per × max`.
- [ ] Bà Ngoại chọn sai: mọi ly trần `good`, không có `kind.mul`.
- [ ] Bất biến: tiền trượt > tiền gấu pha giúp (khách thường, cùng món).
- [ ] Anh Shipper chuyển sang gấu pha sau 12 giây; đang mở màn thì đồng hồ dừng.
- [ ] Idol: trong 30 giây sau vạch vàng, số khách tới nhiều hơn rõ rệt so với đối chứng cùng rng; `trendEnd` phát đúng lúc.
- [ ] Bản lưu cũ không có `vipStreak` / `vipN` vẫn tải được, giá trị mặc định 0; chuyển chi nhánh giữ nguyên hai trường này.

**Mini-game** (hàm thuần trong `vipmini.js`, dùng nhật ký thao tác giả)

- [ ] Mỗi game có ít nhất một nhật ký ra `perfect`, một ra `good`, một ra `miss`.
- [ ] Các trường hợp biên đúng như mục 7: tràn ly, lố tầng 1, hết đá, bọt xẹp, vẽ bừa bị hạ hạng, bỏ nhịp.
- [ ] `zone` làm hẹp vùng đúng tỷ lệ; `hideGold` không đổi kết quả chấm; `speed` đổi thông số thời gian đúng như bảng 7.1.
- [ ] Cùng seed thì cùng thông số.

**Ngân sách (mục 3.2)**

- [ ] Từng chi nhánh: thời gian ±10%, tỷ lệ tiền VIP ±3 điểm %, kim cương VIP ±10% so với `VIP_BASELINE`.
- [ ] Các kiểm thử cân bằng cũ vẫn đạt.

**`balance.mjs`**

- Bot rót chuẩn mọi ly (`grades` toàn `'perfect'`), Bà Ngoại luôn chọn đúng.
- Cờ `--vip` in bảng mục 3.1; cờ `--real` in thêm bảng theo tỷ lệ trúng giả định (3.4).

---

## 12. Tài liệu trong game và README

Theo `CLAUDE.md`, sửa cùng commit với thay đổi cách chơi:

- `FEATURES.vip.d`: "Khách VIP đủ kiểu ghé bàn VIP riêng. Chạm vào khách để tự tay pha: mỗi món một trò pha khác nhau, pha chuẩn thì tiền gấp nhiều lần kèm kim cương."
- `README.md`, đoạn **Khách VIP**: tả chung, không ghi số. Nhắc đủ các ý: nhiều kiểu khách, mỗi kiểu một yêu cầu riêng; mỗi món một trò pha (rót, chiết shot, đếm đá, vẽ latte art…); pha chuẩn liên tiếp thì được chuỗi vạch vàng; bận tay thì gấu pha giúp nhưng tiền ít hơn nhiều.
- Nếu `runCoach` hay Cài đặt có chữ nhắc tới "rót ở vạch vàng" thì sửa cho khớp.

---

## 13. Thứ tự làm và tiêu chí xong

| Giai đoạn | Nội dung | Xong khi |
|---|---|---|
| A. Mốc | Cờ `--vip` cho `balance.mjs`, đo mốc trên code cũ, ghi `VIP_BASELINE` | Bảng mốc có trong selftest |
| B. Lõi logic | `VIP_KINDS`, chọn khách, `orders`, `serveVip` mới, chuỗi, xu hướng, chờ riêng, trạng thái lưu, cập nhật bot | Kiểm thử mục 11 phần logic đạt; chỉnh `q.perfect.mul` cho lọt ngân sách |
| C. Khung và cảm giác | Bảng dưới, máy quay sà vào, chân dung và mood, âm thanh, chuỗi, khoá nút ✕, luồng nhiều ly; game `can` làm đầu tiên (kế thừa cú rót cũ) | Chơi trọn một lượt VIP thường bằng game `can` trên điện thoại |
| D. Mini-game | 7 game còn lại, mỗi game một commit, kèm kiểm thử chấm hạng | Đủ 8 game; mỗi game có đủ 3 hạng trong kiểm thử |
| E. Kiểu khách | Ngoại hình 3D và chân dung, câu thoại, màn đố, LIVE, review, Cặp Đôi (ghế 2), Mèo | Đủ 8 kiểu xuất hiện được trong game |
| F. Hoàn thiện | Chỉnh lại ngân sách lần cuối, `--real`, sửa chữ trong game và README, kiểm tra giảm chuyển động và màn hình 360px | `npm test` đạt; gửi Nam bảng `--vip` và `--real` |

**Tiêu chí xong cả tính năng:**

- [ ] Chơi 20 lượt VIP liên tiếp ở Sân Vườn gặp ít nhất 5 mini-game và 5 kiểu khách khác nhau.
- [ ] Không lượt nào quá 5 giây thao tác mỗi ly (trừ màn đố).
- [ ] Khách VIP luôn nhìn thấy được ở nửa trên màn hình khi đang chơi, trên cả điện thoại dọc lẫn máy tính.
- [ ] Mọi luật ở mục 3 đạt.
- [ ] `npm test` đạt; README và chữ trong game khớp cách chơi mới.

---

## 14. Giả định cần Nam xác nhận

Claude Code cứ làm theo các giả định này. Nam đổi ý thì chỉ cần sửa số trong `data.js`.

1. Hệ số hiển thị của khách thường khi vạch vàng giảm từ ×10 xuống khoảng ×6 (khoảng ×7,8 khi chuỗi đầy), đổi lại có khách ×1,5 và chuỗi +30%.
2. Gấu pha giúp giảm từ ×2 xuống ×1,5 để trượt (×2) vẫn lời hơn bỏ mặc.
3. Anh Shipper **không** chạy đồng hồ khi đang mở màn (khác đề xuất gốc), để tránh ca lỗi giữa chừng. Cảm giác vội đến từ thời gian chờ 12 giây và tốc độ ×1,4.
4. Chạm rồi thì phải chơi hết lượt (nút ✕ ẩn). Chuyển tab thì bỏ kết quả và khách vẫn chờ.
5. Trọng số và mốc mở từng kiểu khách như mục 4.2.

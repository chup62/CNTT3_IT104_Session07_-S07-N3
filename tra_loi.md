# Tra loi

- **Phan dau trang:** `header { position: sticky; top: 0; }` va gan diem neo cho thuoc tinh `top`, dinh ghim phan dau tai mep tren khi cuon. `z-index: 90` giup thanh dieu huong nam tren cac the mon.
- **Nhan "Mon moi":** `.menu-item { position: relative; }` la diem tua, `.new-tag { position: absolute; top: 0.75rem; right: 0.75rem; margin: 0; }` dat nhan o goc tren ben phai cach 12 px va khong lam thay doi vi tri the.
- **Nut "Goi dat ban":** `.call-button { position: fixed; right: 1rem; bottom: 1rem; }` gan diem tua voi khung nhin, giu nut cach ben phai va ben duoi 16 px khi cuon.
- **Chan trang:** `footer { padding-bottom: 5rem; }` tao khoang trong duoi de chu dia chi khong bi nut che khi cuon het trang.
- **Di dong 390 px:** Tieu de the duoc them `padding-right` de khong de len chu ten mon.

Neu bo `z-index` cua nut, cac the mon van co the duoc ve sau hoac tren nut do thu tu xep lop va moi phan tu co the tao stacking context. `fixed` chi co nghia nut neo vao khung nhin; no khong bao dam nam tren cac phan tu khac neu khong duoc dat thu tu lop cao hon.

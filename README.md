# GoCharting Açılış Seviyeleri

GoCharting için Lipi v2 göstergesi. Günlük, haftalık ve aylık açılış seviyelerini grafiğe çizer.

> **Durum:** Sözdizimi resmi Lipi belgelerine göre kontrol edildi, ancak script henüz GoCharting'de derlenip çalıştırılmadı.

| Etiket | Anlamı | Çizgi |
|---|---|---|
| DO / WO / MO | Bugünün, bu haftanın, bu ayın açılışı | Düz |
| PDO / PWO / PMO | Önceki gün, hafta, ay açılışı | Kesikli |
| PDH/PDL, PWH/PWL, PMH/PML | Önceki dönemin en yükseği / en düşüğü (varsayılan kapalı) | Noktalı |

## Kurulum

1. GoCharting'e giriş yapıp Terminal V2'yi aç.
2. Alttaki **Script** düğmesine tıkla.
3. `acilis_seviyeleri.lipi` içeriğini yapıştır ve **Add to chart** de.

## Notlar

- Seviyeler grafikte yüklü barlardan hesaplanır. Geçmiş yetmezse sağ altta uyarı çıkar; daha büyük bir zaman dilimine (ör. 1 saat) geç.
- Günlük veya daha küçük zaman dilimi kullan.
- Yatırım tavsiyesi değildir.

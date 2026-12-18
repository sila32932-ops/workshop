# AI & Dev Tools Workshop · Başlangıç Reposu

Bu repoyla kendi kişisel sayfanı yapıp internette yayınlayacaksın.
Kodu AI yazacak, sen anlayacak ve kontrol edeceksin.

> **Kural:** Açıklayamadığın kodu commit etme.

---

## CP1 · Kurulum (10 dk)

1. Bu sayfanın üstündeki **Use this template → Create a new repository** butonuna bas.
   - Repo adı: istediğin bir isim (ör. `kisisel-sayfa`)
   - **Public** seç
   - Formun en üstündeki **Include all branches** anahtarı **On** olsun (geride kalırsan yetişmek için lazım)
2. Terminalde:
   ```bash
   git clone https://github.com/KULLANICI_ADIN/REPO_ADIN.git
   cd REPO_ADIN
   code .
   ```
3. Bu README'nin en altına adını yaz, sonra:
   ```bash
   git add .
   git commit -m "ilk commit"
   git push
   ```

✅ **Geçtin mi?** GitHub'da commit'in görünüyorsa evet.

---

## CP2 · AI ile sayfayı doldur (20 dk)

1. VS Code'da Copilot Chat'i aç (sağ üstteki sohbet ikonu).
2. **Önce plan iste, kod isteme:**
   > "Bu repodaki index.html'i benim kişisel sayfam yapmak istiyorum. Önce ne yapacağını madde madde planla, henüz kod yazma."
3. Planı beğenince bölüm bölüm kodlat. `index.html` içindeki `GÖREV (CP2)` yorumlarına bak.
4. Her bloğu bir cümleyle açıklayabiliyor musun? Açıklayamıyorsan AI'a sor.

✅ **Geçtin mi?** Sayfada kendi adın, hakkında yazısı ve linklerin var.

> Yetişemedin mi? `git checkout cp-2`

---

## CP2.5 · Skill kur, kendin yaz (15 dk)

**a) Hazır skill kur: Ponytail**

Ponytail, AI'a "en az kodla çöz" demeyi öğreten bir skill.

1. Repoda şu klasörü oluştur: `.github/skills/ponytail/`
2. İçine Ponytail'in `SKILL.md` dosyasını koy:
   <https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md>
3. **Kurmadan önce dosyayı oku.** Skill, AI'a verilen bir talimattır.
4. Copilot Chat'te `/` yaz → listede `ponytail` görünüyor mu?
5. Dene: `/ponytail sayfaya koyu/açık tema butonu ekle`

**b) Kendi skill'ini yaz**

`.github/skills/acikla/SKILL.md` dosyasını oluştur:

```markdown
---
name: acikla
description: Seçili kodu yeni başlayan biri için satır satır Türkçe açıklar
---
- Her bloğun ne yaptığını tek cümleyle yaz
- Teknik terimi ilk geçtiği yerde parantez içinde açıkla
- Sonunda "kendini test et" için 2 soru sor
```

Bir kod parçasını seç → Chat'te `/acikla` yaz.

✅ **Geçtin mi?** İki skill de `/` menüsünde görünüyor.

> Yetişemedin mi? `git checkout cp-3`

---

## CP3 · Hata avı (10 dk)

Sayfan **stilsiz** görünüyor, değil mi? Bu bir hata.

1. **Önce kendin bul** (5 dk). İpucu: tarayıcıda F12 → Console / Network.
2. Sonra AI'a sor. Hangisi daha hızlı buldu? AI doğru yeri mi gösterdi?

✅ **Geçtin mi?** Sayfa koyu arka planlı ve kart görünümlü.

> Yetişemedin mi? `git checkout cp-4`

---

## CP4 · Yayınla (10 dk)

1. GitHub'da repo → **Settings → Pages**
2. Source: **Deploy from a branch** · Branch: **main** (checkpoint branch'ine geçtiysen onu seç) · Folder: **/ (root)** → Save
3. 1-2 dakika sonra linkin hazır: `https://KULLANICI_ADIN.github.io/REPO_ADIN/`
4. Linkini bu reponun **Issue #1** ("Sayfalarımız") sayfasına yorum olarak yaz:
   <https://github.com/dogancanyildiz/workshop-starter/issues/1>

✅ **Geçtin mi?** Telefonundan linki açabiliyorsan evet.

---

## Erken bitirenlere

- Koyu/açık tema butonu
- Projelerini `projeler.json` dosyasından okuyup listeleyen bir bölüm
- `/commit-mesaji` adında ikinci bir skill yaz

## Kaynaklar

- Komut kopya kâğıdı: [`docs/komutlar.md`](docs/komutlar.md)
- Agent Skills standardı: <https://agentskills.io>
- Ponytail: <https://github.com/DietrichGebert/ponytail>

---

Adım:

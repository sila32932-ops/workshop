# Komut Kopya Kâğıdı

## Terminal

| Komut | Ne yapar |
|---|---|
| `pwd` | Neredeyim? |
| `ls` | Bu klasörde ne var? (Windows PowerShell'de de çalışır) |
| `cd klasor` | Klasöre gir · `cd ..` bir üst klasöre çık |
| `mkdir klasor` | Yeni klasör oluştur |
| `code .` | Bu klasörü VS Code'da aç |

## Git döngüsü

```
clone → değiştir → add → commit → push
```

| Komut | Ne yapar |
|---|---|
| `git clone URL` | Repoyu bilgisayarına indir |
| `git status` | Ne değişti? (Şüphedeysen bunu yaz) |
| `git add .` | Değişiklikleri pakete koy |
| `git commit -m "mesaj"` | Paketi kaydet |
| `git push` | GitHub'a gönder |
| `git pull` | GitHub'daki yenilikleri al |
| `git checkout cp-2` | Checkpoint branch'ine geç |

## Copilot Chat

| Yaz | Ne olur |
|---|---|
| `/` | Komut ve skill listesi |
| `/skills` | Skill ayarları |
| `/ponytail` | En az kodla çözüm modu |
| `/acikla` | Seçili kodu Türkçe açıklar (kendi skill'in) |

## AI ile çalışırken 4 kural

1. Açıklayamadığın kodu gönderme.
2. API anahtarı, şifre, `.env` asla commit edilmez.
3. Ödevde AI kullandıysan söyle.
4. AI'ın çıktısını çalıştırıp kontrol et. Emin görünmesi doğru olduğu anlamına gelmez.

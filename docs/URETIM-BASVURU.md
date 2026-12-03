# Üretime erişim başvurusu — kopyalanabilir yanıtlar (2. başvuru, sürüm 1.7.0)

Her yanıt Play Console'un 300 karakter sınırının altındadır (parantezde uzunluk). Göndermeden önce **her cümlenin sizin için doğru olduğunu** kontrol edin; doğru olmayan bir ifadeyi silin ya da düzeltin.

## Göndermeden önce kontrol listesi
- [ ] İlk inceleme tarihinden bu yana **en az 14 gün** geçti ve bu süre boyunca **en az 12 test kullanıcısı** kapalı teste kayıtlı kaldı.
- [ ] **1.7.0 (versionCode 27)** kapalı test kanalına yüklendi ve test kullanıcıları güncelledi.
- [ ] **Veri güvenliği formu** sıralama için güncellendi (oyun puanları + uygulamanın ürettiği rastgele kimlik; bkz. `PLAY-LISTING.md`).
- [ ] Gizlilik politikası yayında ve "Misafir sıralaması" bölümünü içeriyor (17 Kasım 2026 güncellemesi canlıda doğrulandı).

---

## 1. Kapalı testiniz hakkında

**Kapalı testinize katılacak kullanıcıları nereden buldunuz?** (220)
```
Test kullanıcılarını ailemden ve arkadaşlarımdan rica ederek buldum; ücretli bir test hizmeti kullanmadım. İlk başvurudan sonra kapalı testi aynı grupla en az 14 gün daha sürdürdüm ve her yeni sürümü onlara kullandırdım.
```

**Test kullanıcısı bulmak ne kadar kolaydı?** — Kendi deneyiminize göre işaretleyin (aile/arkadaş için genelde "Kolay").

**Kapalı testiniz sırasında test kullanıcılarından nasıl bir etkileşim aldınız?** (288)
```
Test kullanıcıları uygulamayı düzenli olarak kullandı: kelime kartları, aralıklı tekrar, günlük plan ve özellikle oyunlar (Eşleştirme, Harf Avı, Karışık Harfler). İkinci test döneminde oyunlarda birbirleriyle yarıştılar; kullanım beklediğimiz gibi oyun ve kelime çalışması ağırlıklı oldu.
```

**Test kullanıcılarından aldığınız geri bildirimleri özetleyin. Nasıl topladığınızı da belirtin.** (264)
```
Kullanıcılar uygulamayı beğendi. Test bölümleri yerine oyunlarla çalışmayı tercih ettiklerini ve birbirlerinin sonuçlarını görmek istediklerini söylediler; birkaç hata ve iyileştirme önerisi ilettiler. Geri bildirimleri yüz yüze görüşerek ve mesajlaşarak topladım.
```

## 2. Uygulamanız hakkında

**Uygulamanızın hedef kitlesi kim?** (159)
```
YDS ve YÖKDİL sınavlarına hazırlanan üniversite öğrencileri, lisansüstü ve akademisyen adayları ile İngilizce kelime bilgisini geliştirmek isteyen yetişkinler.
```

**Uygulamanızın kullanıcılara nasıl değer sağladığını açıklayın** (277)
```
Sınavlarda çıkan 2.100'den fazla kelimeyi aralıklı tekrar ve oyunlarla (Eşleştirme, Harf Avı, Karışık Harfler) öğretir. Günlük plan düzenli çalışmayı sağlar, gramer anlatımı konuları özetler, sıralama arkadaşlarla yarışarak motivasyon verir. Hesap gerekmez, çevrimdışı çalışır.
```

**İlk yıl kaç kez yüklenmesini bekliyorsunuz?** — Gerçekçi tahmininiz; yeni ve niş bir uygulama için genelde "0 - 10 bin".

## 3. Üretime hazırlık durumunuz

**Kapalı testinizde öğrendiklerinize dayalı olarak uygulamanızda hangi değişiklikleri yaptınız?** (283)
```
Geri bildirimlere göre uygulamayı oyun odaklı yaptım: test bölümlerini kaldırıp Harf Avı ve Karışık Harfler oyunlarını ekledim, kayıt gerektirmeyen misafir sıralaması ekledim, girişi Google'a indirdim, kelime kartlarını ve erişilebilirliği iyileştirdim, bildirilen hataları giderdim.
```

**Uygulamanızın üretime hazır olduğuna nasıl karar verdiniz?** (256)
```
Kapalı test en az 12 kullanıcıyla 14 günü aştı ve yeni sürümler sorunsuz kullanıldı. Otomatik birim ve uçtan uca testlerin hepsi geçiyor, erişilebilirlik taraması temiz. Gizlilik politikası ve veri güvenliği bilgileri güncel; hesap ve veri silme çalışıyor.
```

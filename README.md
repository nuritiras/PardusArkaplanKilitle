## Nasıl Kullanılır?
Uygulamanın sistem dosyalarına (/etc/ ve /usr/share/) yazabilmesi için yetkili kullanıcı (root) olarak çalıştırılması şarttır.

Terminali açın, dosyayı kaydettiğiniz dizine gidin ve şu komutu verin:

Bash
#### sudo python3 pardus-kilit.py
<img width="502" height="639" alt="image" src="https://github.com/user-attachments/assets/505354b2-d6e2-40ea-b804-74fe97fafb55" />

## Uygulamanın Yaptığı İşlemler (Özet)
Resim Taşıma: Seçtiğiniz resmi /usr/share/backgrounds/kurumsal-duvar.jpg olarak kopyalar (eski varsa üzerine yazar).

Dconf Profil: /etc/dconf/profile/user dosyasını kontrol eder, yoksa oluşturur.

Ayar Yazma: /etc/dconf/db/local.d/01-wallpaper dosyasına GNOME arka plan ayarlarını yazar.

Kilitleme: /etc/dconf/db/local.d/locks/wallpaper-lock dosyası ile bu ayarların değiştirilmesini engeller.

Güncelleme: dconf update komutu ile ayarları sisteme işler.

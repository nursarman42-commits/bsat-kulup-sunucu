# Bilişim Kulübü Sunucusu

**Ad Soyad:** Sefanur Sarman
**Port:** 8008

## Adımlar

**Adım 1 — Makineyi tanıma:** free, df, nproc ve ip komutlarıyla makinenin belleğine, diskine, çekirdek sayısına ve ağ arayüzlerine baktım. Makinede 7.6 GB bellek ve 12 çekirdek var, kök dizinin bulunduğu disk %1 dolu, IP adresim 172.22.146.61.

**Adım 2 — Kulüp klasörü:** kulup grubunu oluşturup kendimi bu gruba ekledim. /srv/kulup klasörünün sahibini casper, grubunu kulup yaptım ve izinlerini 775 (drwxrwxr-x) olarak ayarladım.

**Adım 3 — Web sunucusu:** Nginx'i kurdum, ayar dosyasında portu 8008, sayfa klasörünü /srv/kulup olarak değiştirdim. nginx -t ile ayarı test edip servisi yeniden başlattım ve açılışta başlayacak şekilde ayarladım.

**Adım 4 — Duyuru betiği:** duyurular.txt dosyasındaki duyuruları okuyup /srv/kulup/index.html sayfasını üreten duyuru.sh betiğini tamamladım ve çalıştırma izni verdim. Betiği cron'a ekleyerek 5 dakikada bir çalışmasını sağladım; yeni eklediğim duyurunun sayfaya kendiliğinden geldiğini gördüm.

**Adım 5 — Ağdan kontrol:** ss -tln ile Nginx'in 8008 portunu dinlediğini, curl -I ile sunucunun 200 OK yanıtı verdiğini gördüm.

**Adım 6 — Günlükler:** journalctl ile Nginx servisinin yeniden başlatma kayıtlarını, access.log ile tarayıcıdan ve curl'den gelen istekleri inceledim.

**Adım 7 — Yedek:** /srv/kulup klasörünü tar ile tarihli ve sıkıştırılmış bir arşive yedekledim ve arşivin içini açmadan listeledim.

## Yapay Zekâ Kullanımı

Ödev boyunca Claude'u rehber olarak kullandım: komutların ve parametrelerin ne işe yaradığını, çıktıların nasıl okunacağını sordum ve karşılaştığım hataları (nano, SSH anahtarı, sudo parolası) çözmek için yardım aldım. Bütün komutları kendi terminalimde çalıştırdım. duyuru.sh betiğindeki SAYI ve ZAMAN satırları ile bu README'deki adım özetlerinin taslağı Claude'un yardımıyla hazırlandı; ben okuyup kontrol ettim.

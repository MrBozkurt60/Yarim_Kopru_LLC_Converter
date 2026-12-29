# Yarım Köprü LLC Rezonans Dönüştürücü Analizi
Bu projede yüksek verimli güç kaynaklarında standart olarak kullanılan Yarım Köprü LLC Rezonans Dönüştürücü topolojisi MATLAB/Simulink ortamında modellenmiştir. LLC dönüştürücülerin en temel karakteristiği olan "frekans kontrollü çalışma (PFM)" prensibini analiz etmek amacıyla, sistem üç farklı anahtarlama frekansında (70 kHz, 100 kHz ve 130 kHz) test edilmiştir. Proje tasarımı ETD49 trafosuna göre yapılmıştır.

<img width="1648" height="540" alt="300" src="https://github.com/user-attachments/assets/dfa785b7-d55e-4c0b-bfaa-31a578d51e7a" />

Devre; DC giriş kaynağı, 180° faz farkıyla sürülen iki MOSFET'ten oluşan yarım köprü, rezonans kondansatörü ve bobininden oluşan rezonans tankı, izolasyonu sağlayan yüksek frekanslı bir transformatör ve sekonder tarafta orta uçlu tam dalga doğrultucudan oluşmaktadır.


Giriş Gerilim Aralığı: 350-430V (nominal 390V)

Yük Gerilimi: 24 V

Yük Akımı : 10 A

Dmax : 0.5

fr1 : 100 kHz

fmax: 150 kHz


Anahtarlama frekansının ($f_s$), sistemin doğal rezonans frekansına ($f_r$) yaklaşıp uzaklaşmasının verim ve sinyal kalitesi üzerindeki etkileri kapsamlı bir şekilde incelenmiştir:

**100 kHz (Optimal Rezonans Durumu):** Sistemin doğal rezonans noktasına en yakın olduğu frekanstır. Rezonans tankının empedansı minimuma inmiş ve devrede maksimum güç transferi sağlanmıştır.

**Sistem Verimi:** %94.43

**Çıkış Gücü:** 182.4 W

**Primer Akım THD Değeri:** %2.687 

<img width="1413" height="677" alt="301" src="https://github.com/user-attachments/assets/cf0148fe-bf64-4002-a316-53a875455e2b" />

**70 kHz (Rezonans Altı Bölge - Kapasitif Eğilim):**
Anahtarlama frekansı rezonans noktasının altına düştüğünde, sistemin ZVS (Zero Voltage Switching) avantajını kaybetmeye başladığı ve reaktif güç dolaşımının arttığı gözlemlenmiştir.

**Sistem Verimi:** %25.32 

**Primer Akım THD Değeri:** %24.01 

<img width="1422" height="692" alt="302" src="https://github.com/user-attachments/assets/3b0bd3eb-70f9-4057-8c15-68f10d2014e4" />

**130 kHz (Rezonans Üstü Bölge - Endüktif Eğilim):**
Frekans rezonans noktasının üzerine çıkarıldığında, çıkış gerilimini regüle etmek için güç transferinin kısıtlandığı bölgeye geçilmiştir.

**Sistem Verimi:** %36.75

**Primer Akım THD Değeri:** %13.5

<img width="1421" height="677" alt="303" src="https://github.com/user-attachments/assets/a71bf136-3178-4602-808c-8f88b1b5812c" />

Alt ve üst MOSFET akımlarının osiloskop ekranındaki analizi, 180 derecelik faz farkıyla çalışan anahtarların rezonans tankına başarıyla sinüzoidal bir akım bastığını doğrulamaktadır.

<img width="1918" height="922" alt="304" src="https://github.com/user-attachments/assets/be9c910d-df93-478a-8f7f-a22311bafbd7" />


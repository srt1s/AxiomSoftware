# Axiom Software Client — Statik Güvenlik ve Koruma Değerlendirme Raporu

**İncelenen Dosya:** `AxiomSoftware_Client.exe` (`v1.1.10.0`)  
**SHA-256:** `A2DCBC3322E67DE22E192F93D5BEDD1C25FEDE9AD3000F3C78237F63177A51B9`  
**Boyut:** 68.416.789 bayt (~65,25 MB)  
**Mimari:** .NET 8.0 Single-File Self-Contained (x64) + Native Koruma Kütüphanesi (`AxiomGuard.dll`)  
**Dijital İmza (Authenticode):** Yok (`NotSigned`)  
**Analiz Yöntemi:** Salt okunur statik analiz (dosya çalıştırılmadan PE, .NET metadata, gömülü kaynaklar, P/Invoke ve string analizi)

---

## Genel Değerlendirme Skorları

| Kategori | Skor | Özet |
| :--- | :---: | :--- |
| **Yazılım Koruması (Tersine Mühendislik & Lisans)** | **6 / 10** | Bağımsız bir .NET masaüstü uygulaması için ortalamanın üzerinde; hibrit mimari ve modern kriptografi güçlü, ancak managed katman ve statik gizleme zayıf. |
| **Son Kullanıcı Güvenliği** | **3 / 10** | Bu sürümde RAT/stealer bulgusu yok; ancak imzasız olması, kapalı/gizlenmiş yapı ve uzaktan EXE indirebilen otomatik güncelleme mekanizması nedeniyle yüksek güven riski taşır. |

---

## 1. Zararlı Yazılım (RAT / Stealer) Kontrol Özeti

Yapılan statik incelemede **doğrudan bir RAT veya bilgi hırsızı (InfoStealer)** davranışına rastlanmamıştır:

* Tarayıcı şifresi/çerezi, Discord token, kripto cüzdan, keylogger, ekran görüntüsü/kamera kaydı veya Windows başlangıcına (Startup / Task Scheduler) kalıcı yerleşme kodu tespit edilmemiştir.
* Gömülü ek zararlı EXE, DLL veya betik bulunmamaktadır (manifest kaynaklarında yalnızca arayüz görselleri yer almaktadır).
* `Process.Start` yalnızca yapılandırma klasörünü açmak (`explorer.exe`) ve indirilen güncelleme paketini başlatmak için kullanılmaktadır.
* `WMI` (`ManagementObjectSearcher`), `Registry` (`HKCU`) ve Windows `DPAPI` (`CryptProtectData` / `CryptUnprotectData`) çağrıları donanım kimliği (HWID) üretimi ve lisans oturum saklama amacıyla kullanılmaktadır.

---

## 2. Yazılım Koruması — Güçlü Yanlar

1. **Sunucu Taraflı Doğrulama ve Asimetrik Kriptografi**
   * Lisans doğrulaması yalnızca yerel kontrollerle sınırlı değildir; sunucu yanıtları açık anahtarlı kriptografi (`ECDsa` + `SHA-256`) ve `HMAC-SHA256` ile doğrulanmaktadır.
   * Sunucu saati (`HTTP Date` başlığı) kontrol edilerek basit sistem saati manipülasyonlarına karşı koruma sağlanmaktadır.

2. **Hibrit Mimari (`AxiomGuard.dll` + VMProtect)**
   * Hassas lisans/oturum doğrulama fonksiyonlarının bir bölümü managed (.NET) katmandan çıkarılarak VMProtect ile korunan native bir kütüphaneye (`AxiomGuard.dll`) taşınmıştır.
   * `AxiomGuard.dll` dışa yalnızca sınırlı sayıda fonksiyon açmakta ve yalnızca `KERNEL32.dll` bağımlılığı taşımaktadır.

3. **Çoklu Donanım Sinyali (HWID) ve Yerel Şifreleme**
   * HWID hesabı tek bir bileşen yerine CPU, UUID, anakart, disk ve `MachineGuid` sinyallerinin kombinasyonuna dayanmaktadır.
   * Yerel oturum/lisans verileri `AesGcm` ve Windows `DPAPI` ile korunmaktadır.

4. **Çok Katmanlı Anti-Debug ve Bütünlük Kontrolleri**
   * `IsDebuggerPresent`, `CheckRemoteDebuggerPresent`, `NtQueryInformationProcess`, `NtSetInformationThread`, zamanlama kontrolleri (`QueryPerformanceCounter`), `.NET` profiler/startup hook ortam değişkeni kontrolleri ve çalışma zamanı IL bütünlük kontrolleri (`GetILAsByteArray`) bir arada kullanılmaktadır.

5. **Güncelleme Bütünlük Kontrolü**
   * Otomatik güncelleyici, indirilen dosyanın boyutunu, geçerli Windows PE başlığını ve `SHA-256` özetini doğrulamaktadır.

---

## 3. Yazılım Koruması — Zayıf Yanlar

1. **Ana Uygulamanın .NET (IL) Katmanında Kalması ve Temel Obfuscar Kullanımı**
   * Açık kaynaklı ve temel düzeyde bir gizleyici olan **Obfuscar**, kontrol akışı düzleştirme (control-flow flattening) veya IL sanallaştırma sağlamamaktadır.
   * Bu nedenle sınıf yapısı, P/Invoke çağrıları, ağ uç noktaları ve uygulama akışı statik analizde büyük ölçüde anlaşılabilir durumdadır.

2. **Basit Statik Gizleme Kalıpları**
   * String tablosu ve bazı yapılandırma/anti-debug sabitleri tekrarlı veya tek baytlık XOR tabanlı yöntemlerle gizlenmiştir. Bu tür statik gizleme yöntemleri çalışma zamanına ihtiyaç duymadan analiz edilebildiği için yeterli gizlilik sağlamamaktadır.

3. **Dar Managed–Native Sınırı**
   * `AxiomGuard.dll` yalnızca sınırlı sayıda yardımcı fonksiyon üzerinden çağrılmakta; ana iş mantığı ve karar noktaları büyük ölçüde .NET tarafında kalmaktadır.

4. **Dijital Kod İmzasının (`Authenticode`) Bulunmaması**
   * Çalıştırılabilir dosyanın imzasız olması Windows ve güvenlik yazılımları tarafında kaynak/bütünlük doğrulamasını engellemekte ve antivirüs yanlış pozitif oranını artırmaktadır.

5. **İstemci Taraflı Tekil Güven Noktası**
   * Uygulamanın tüm işlevsel mantığının istemci üzerinde çalışması, yerel koruma katmanları ne kadar artırılırsa artırılsın mimari olarak doğal bir güvenlik tavanı oluşturmaktadır.

---

## 4. Son Kullanıcı Güvenliği Açısından Riskler ve İyileştirme Önerileri

* **Kod İmzalama:** Güvenilir bir Authenticode sertifikası ile binary imzalamak, hem bütünlüğü kanıtlar hem de güvenlik yazılımlarındaki güven skorunu iyileştirir.
* **İmzalı Güncelleme Manifesti:** Otomatik güncelleyicinin yalnızca SHA-256 kontrolü değil, sabit gömülü açık anahtar (`ECDsa`) ile imzalanmış bir güncelleme manifestini doğrulaması tedarik zinciri (supply-chain) riskini ciddi ölçüde azaltır.
* **Koruma Mimarisi İyileştirmesi:** Basit XOR gizleme kalıplarından kaçınılması, mümkün olan kritik mantığın sunucu tarafına veya NativeAOT / iyi izole edilmiş native modüllere dengeli biçimde dağıtılması koruma seviyesini yükseltecektir.
* **Güncelleme URL Tutarlılığı:** İstemci içindeki güncelleme URL'sinde yer alan boşluk karakterinin (`Axiom Software` vs. `AxiomSoftware`) depo adıyla birebir uyumlu hale getirilmesi önerilir.

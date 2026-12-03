# Logos Testnet Node Kurulum Rehberi (Türkçe)

Logos testnet node'unu komut satırından kurmak, 0.3.x'ten 0.4.0'a yükseltmek ve çalıştırmak için adım adım Türkçe rehber.

> **Not:** Bu, resmî olmayan bir topluluk rehberidir. Adımlar [resmî dokümana](https://docs.logos.co/blockchain/get-started/run-blockchain-node-from-cli) dayanır. Sürüm numaraları ve bootstrap peer adresleri değişebilir, kurmadan önce resmî dokümandaki güncel değerleri kontrol et.
>
> Rehber **blockchain_module 0.4.0** için güncellendi. Son güncelleme: 2026-12-01

## Başlamadan önce

Node için 2 çekirdekli, 1 GB RAM'li, SSD'de birkaç GB boş yeri olan bir Linux sunucu yeter. Asıl dikkat edilecek iki şey CPU'nun ADX desteği ve glibc sürümü.

| Gereksinim | Değer |
| --- | --- |
| CPU | 2 çekirdek, 2 GHz veya üstü; x86_64'te ADX desteği şart |
| RAM | En az 1 GB |
| Disk | Birkaç GB boş, SSD (yükseltmede eski ve yeni veritabanı bir süre birlikte durur) |
| İşletim sistemi | Linux x86_64, macOS aarch64 veya Raspberry Pi 5 |
| glibc (Linux) | Resmî dokümanın önceki sürümlerde verdiği değer 2.39'dur; biz 0.4.0'ı Ubuntu 22.04'te (glibc 2.35) sorunsuz çalıştırıyoruz |
| Ağ | Yaklaşık 1 Mbps boş bant genişliği |

**1. ADX kontrolü.** Komut `adx` yazdırmazsa CPU uygun değildir ve node `signal 4` ile çöker:

```bash
grep -o adx /proc/cpuinfo | head -1
```

Sanal sunucu kullanıyorsan sağlayıcıdan host CPU özelliklerinin geçirilmesini iste. `kvm64` ve `qemu64` gibi genel modeller ADX'i gizler.

**2. glibc kontrolü:**

```bash
ldd --version | head -1
```

**3. FUSE paketleri.** `logosctl` bir AppImage olduğu için gerekir:

```bash
sudo apt update
sudo apt install -y fuse libfuse2t64 curl jq
```

## 0.3.x kullanıyorsan: 0.4.0'a yükseltme

> **Son tarih:** Resmî dokümana göre testnet 7 Aralık 2026, 15:10 UTC'de (epoch 17, slot 5.100.000) kural değiştiriyor. O slottan sonra 0.3.x node'ları zinciri takip etmeyi bırakır.

Sıfırdan kuruyorsan bu bölümü atlayıp **Adım 1**'e geç.

**1. Yapılandırma ve anahtar dosyalarını yedekle.** Dosyalar node'un çalışma dizinindedir (daemon'u başlattığın dizin). `keystore.yaml` gizli anahtarlarını içerir, yedeği güvenli tut ve kimseyle paylaşma:

```bash
mkdir -p ~/logos-yedek && chmod 700 ~/logos-yedek
cp -a keystore.yaml user_config.yaml ~/logos-yedek/
```

**2. Paketi yükselt:**

```bash
logosctl catalog refresh
logosctl package install blockchain_module --version 0.4.0 --yes
```

Bizde modül kurulumdan sonra otomatik yeniden yüklendi. Yüklenmezse `logosctl module load blockchain_module` çalıştır.

**3. Mevcut yapılandırmanla başlat.** Mevcut `user_config.yaml` ve `keystore.yaml` dosyalarını koru, yeni anahtar üretme:

```bash
logosctl call blockchain_module start "$PWD/user_config.yaml" ""
```

İlk başlatışta 0.4.0 config'i dönüştürür (daha kısa, "seyrek" bir dosya olur) ve eskisini sürüm adıyla yedekler (örneğin `user_config.yaml.0.3.2.bak`). Anahtarlar artık config yerine `keystore.yaml` içinden okunur.

**4. Yeniden eşitlenmeyi bekle.** 0.4.0 yeni bir veritabanı klasörü kullanır (`state/db-v2`) ve eskisini (`state/db`) yok sayar. Node zinciri baştan indirir (`Bootstrapping`); bizde yaklaşık 1-1,5 saat sürdü. Bu sırada node'u yeniden başlatma, ilerleme sıfırlanır. `Online` olduktan sonra eski `state/db` klasörünü silebilirsin, anahtarlar ve bakiyeler etkilenmez.

### Hata: `Key for title 'KeyTitle("PoWClaim")' not found in keystore`

Eski `keystore.yaml` dosyalarında `PoWClaim` anahtar başlığı yoktur ve 0.4.0 node'u bu hatayla başlamaz. Maintainer'ların [logos-blockchain #4319](https://github.com/logos-blockchain/logos-blockchain/issues/4319) numaralı konudaki yanıtına göre config göçü yalnızca 0.3.2 ve sonrasında üretilmiş config'ler için desteklenir.

**Resmî çözüm:** blockchain modülüne keystore'da yeni bir `PoWClaim` anahtarı ürettir. Önce `keystore.yaml` dosyanı yedekle, modülün yüklü olduğundan emin ol ve yolu tam (mutlak) yaz:

```bash
logosctl call blockchain_module generate_key "$PWD/keystore.yaml" zk PoWClaim
```

Anahtar üretildikten sonra node'u yeniden başlat; göç normal şekilde ilerler. Koda göre auto-claim ödülleri keystore'daki `PoWClaim` anahtarına öder.

**Bizim yaptığımız (resmî yöntem değil):** Ödüllerimiz mevcut anahtarda birikmeye devam etsin diye `LeaderFunding` kaydını hem `public_keys` hem `secret_keys` bölümünde `PoWClaim` adıyla kopyaladık. Değerleri ekrana yazdırmadan kopyaladık. Yeni bir kurulum için yukarıdaki resmî komutu öneririz.

## Adım 1: logosctl ve blockchain modülü

Önce `logosctl` aracını kur, sonra daemon'u başlatıp blockchain modülünü yükle. Her şey normal (root olmayan) bir kullanıcıyla yapılır; node dosyaları o kullanıcının ev dizininde oluşur.

**1. logosctl kurulumu:**

```bash
curl -fsSL https://raw.githubusercontent.com/logos-co/logos-docs/main/resources/scripts/install-logosctl.sh | sudo sh
```

**2. Daemon'u başlat.** Node dosyalarının duracağı dizinden başlat (ev dizini uygun):

```bash
cd ~
logosctl daemon start
```

**3. Yeni bir terminal aç** (aynı kullanıcıyla), katalogları yenile ve modülü kur:

```bash
logosctl catalog refresh
logosctl package install blockchain_module --version 0.4.0 --yes
logosctl module load blockchain_module
```

Kataloğu daemon önceden çalışıyor olsa bile yenile. `module load` daemon hazır olmadığı için hata verirse `logosctl status` ile kontrol edip tekrar dene.

## Adım 2: Yapılandırma ve başlatma

Bu adım iki dosya üretir: `user_config.yaml` (ayarlar) ve `keystore.yaml` (gizli anahtarlar). Dosyalar daemon'un çalışma dizinine yazılır.

**1. Yapılandırmayı üret.** Aşağıdaki bootstrap peer listesi resmî dokümandaki 0.4.0 örneğidir. Peer adresleri sürümle değişebilir, kurmadan önce güncel sürüm notlarını kontrol et:

```bash
logosctl call blockchain_module generate_user_config '{
    "initial_peers": [
        "/ip4/65.109.51.37/udp/3000/quic-v1/p2p/12D3KooWFrouXfmrR4nsLMtE7wu15DoMJ6VtoUtHinREZCvbWHar",
        "/ip4/65.109.51.37/udp/3001/quic-v1/p2p/12D3KooWJRGau8M1rjT7R5e4YYsgdFhsMX35nRDtMwCDjxQkXAHz",
        "/ip4/65.109.51.37/udp/3002/quic-v1/p2p/12D3KooWQXJavMDTRscjauFSgVAB1VLB6Rzpy2uY5SU9Tk7927tb",
        "/ip4/65.109.51.37/udp/50001/quic-v1/p2p/12D3KooWSQc7CcGtvWDPF1yCbBthFnQjprfCVHmfmNDUrSmqQsU1"
    ]
}'

chmod 600 user_config.yaml keystore.yaml
```

> **`keystore.yaml` gizli anahtarlarını içerir.** Kimseyle paylaşma, ekran görüntüsüne ya da sohbete koyma, yedeğini güvenli bir yerde sakla. Her node için yeni bir çift üret, başka bir node'un dosyasını kopyalama.

**2. Node'u başlat:**

```bash
logosctl call blockchain_module start "$HOME/user_config.yaml" ""
```

Sondaki boş `""` argüman bilinçli; ayrı bir `deployment.yaml` gerekmez. Daemon'u ev dizininden başlatmadıysan yolu tam (mutlak) yaz.

Loglar saatlik dosyalara yazılır (`logos-blockchain.log.<tarih-saat>`). Bizde bu dosyalar daemon'un çalışma dizininde oluştu.

## Adım 3: Node'un çalıştığını doğrula

Node ilk başladığında zinciri indirir (`Bootstrapping`) ve bir süre sonra `Online` olur. Bu sürede yeniden başlatma, eşitleme ilerlemesini sıfırlar.

**1. Konsensüs durumu:**

```bash
logosctl call blockchain_module get_cryptarchia_info | jq -r .result.value | jq .
```

`mode` önce `Bootstrapping`, eşitlenince `Online` olur. `slot` ve `height` değerlerinin arttığını doğrula. Yerel HTTP uç noktası da aynı bilgiyi verir:

```bash
curl -s http://localhost:8080/cryptarchia/info | jq .
```

**2. Eşler (peers):**

```bash
curl -s http://localhost:8080/network/info | jq .
```

`n_peers` 0'dan büyük olmalı.

> **Dikkat:** Node `Online` olmadan `pow_status` veya `pow_claimable_rewards` çağırma. Bu çağrılar eşitleme sırasında yanıt vermez ve takılır. (Bu davranış [logos-blockchain #3780](https://github.com/logos-blockchain/logos-blockchain/issues/3780) numaralı konuda bildirilmiştir.)

## Adım 4-5: Madencilik ve lider ödülleri

Eşitlenmiş bir node zinciri doğrular ama bakiyesi yoksa blok önermez. Bakiyeyi madencilikle (PoW) kazanırsın. Bu adımların hepsi node `Online` olduktan sonra yapılır.

**1. Madenciliği başlat.** Madencilik varsayılan olarak kapalıdır ve yeniden başlatmalarda korunmaz:

```bash
logosctl call blockchain_module pow_start_mining
```

Resmî dokümana göre `user_config.yaml` içinde `pow.mining.start_on_boot` değerini `true` yaparsan madencilik node `Online` olunca kendiliğinden başlar. (Biz bu ayarı henüz kendi node'umuzda denemedik; bizde madenciliği yeniden başlatma sonrası ayrı bir betik başlatıyor.)

**2. Durumu kontrol et:**

```bash
logosctl call blockchain_module pow_status | jq -r .result.value | jq .
```

Çıktıda madenciliğin açık olup olmadığı ve ödül hedefinin bakiyesiyle eşiği görünür (`auto_claim.targets`).

> **Eşik uyarısı:** Auto-claim hedefindeki bakiye `threshold` değerine ulaşınca servis hem auto-claim'i hem madenciliği kendiliğinden durdurur. Madenciliğe devam etmek için eşiği yükseltip node'u yeniden başlat.

**3. Yeterli bakiyeye ulaşınca madenciliği durdur** (isteğe bağlı):

```bash
logosctl call blockchain_module pow_stop_mining
```

### Lider ödüllerini talep et

Node'un önerdiği her blok bir lider ödülü fişi (voucher) üretir. CLI node'larında bunları elle talep etmen gerekir:

```bash
logosctl call blockchain_module wallet_get_claimable_vouchers | jq -r .result.value | jq .
logosctl call blockchain_module leader_claim
```

`leader_claim` her çağrıda bir voucher talep eder. Birden fazlası varsa her biri için ayrı çağır, aralara birkaç saniye koy. "No claimable voucher found" yanıtı şimdilik talep edilecek bir şey olmadığı anlamına gelir.

> **Bilinen sorun:** 0.4.0'a geçişte node zinciri baştan indirdiği için cüzdan, zincirde zaten talep edilmiş voucher'ları "talep edilebilir" gösterebilir. Böyle bir voucher için oluşturulan talep işlemi zincire giremez. Bu durum [logos-blockchain #4308](https://github.com/logos-blockchain/logos-blockchain/issues/4308) numaralı konuda bildirilmiştir; geçersiz bir blok oluşturmaz.

## Portlar, güvenlik ve sık hatalar

Dışarıya yalnızca 3000/UDP açık olmalı; API portu (8080) asla açılmamalı.

| Port | Yön | Ne için |
| --- | --- | --- |
| 3000/UDP (QUIC) | Gelen, internete açık | P2P; node'un diğer eşlerle konuşması için |
| 8080 (HTTP) | Yalnızca yerel (`127.0.0.1`) | Node API'si; dışarıya açma |
| 3400/UDP | Gelen | Yalnızca Blend Ağı'na katılacaksan |
| Giden UDP | Giden | Bootstrap peer'lere ulaşmak için serbest olmalı |

UFW kullanıyorsan:

```bash
sudo ufw allow 3000/udp
```

**Güvenlik kuralları**

- `keystore.yaml` dosyasını asla paylaşma ve yedeğini sunucu dışında güvenli bir yerde tut.
- Config dosyasından satır aralığı yazdırırken gizli değerlerin ekrana çıkmadığından emin ol; sohbete ya da issue'ya yapıştırmadan önce kontrol et.
- Modüller daemon yeniden başladıktan sonra kalıcı değildir; `module load` komutunu tekrar çalıştır.

**Sık görülen hatalar**

| Belirti | Ne yapılmalı |
| --- | --- |
| `RPC call failed` | `logosctl daemon status` ile bak, gerekirse `logosctl daemon start --detach` ile başlat, modülü yeniden yükle |
| `signal 4` ile çökme | CPU'da (veya sanal CPU modelinde) ADX yok; yukarıdaki kontrole bak |
| `Key for title 'KeyTitle("PoWClaim")' not found in keystore` | Yükseltme bölümündeki `PoWClaim` notuna bak |
| Uzun süre `Bootstrapping` | Giden UDP'yi ve güncel bootstrap peer listesini kontrol et; modülü kaldırıp yeniden yükleyip `start` komutunu tekrar çalıştır |
| Başlangıçta `AllPeersFailed` | Giden UDP'yi ve güncel peer listesini kontrol et, modülü yeniden başlat |

## Uzun süreli işletme: yeniden başlatma ve takılma sorunu

Bu bölüm resmî dokümanda yok; kendi node'umuzda gözlemlediklerimize dayanır.

**Yeniden başlatma sonrası kontrol listesi.** Sunucu veya daemon yeniden başladıktan sonra node kendiliğinden geri gelmez; sırayla şunları yap:

1. `logosctl daemon start --detach` ile daemon'u başlat.
2. `logosctl module load blockchain_module` ile modülü yükle.
3. `logosctl call blockchain_module start "$HOME/user_config.yaml" ""` ile node'u başlat.
4. `get_cryptarchia_info` çıktısı `Online` olana kadar bekle.
5. `logosctl call blockchain_module pow_start_mining` ile madenciliği yeniden başlat (ya da `start_on_boot` kullan).

**Ödül talebi takılması (claim stall).** 0.3.2 çalıştıran node'umuzda birkaç saatte bir şu tablo oluştu: loglarda `Claimed N PoW reward(s)` satırları gelmeye devam ediyor ama `Retired N settled PoW claim(s)` satırları duruyor ve bakiye donuyor. Modülü yeniden başlatmak sorunu geçici olarak çözüyordu. Bunu ölçümlerle [logos-blockchain #4203](https://github.com/logos-blockchain/logos-blockchain/issues/4203) numaralı konuda bildirdik; kesin kök neden bilinmiyor. 0.4.0'da bu davranışın sürüp sürmediğini henüz yeterli süre izlemedik.

**Takıldığını nasıl anlarsın.** Bakiyeyi 30 dakika arayla iki kez oku; değişmiyorsa ve node `Online` ise şüphelen. Loglarda en son `Retired` satırının ne zaman geldiğine bakmak daha net sonuç verir (node'un çalışma dizininde):

```bash
grep -a "Retired" "$(ls -t logos-blockchain.log.* | head -1)" | tail -1
```

En son `Retired` satırı 15-20 dakikadan eskiyse node'u yukarıdaki listeyle yeniden başlat. Bizde bunu her 5 dakikada bir kontrol edip gerekirse yeniden başlatan bir cron betikle (15 dakikalık eşik, en fazla saatte bir yeniden başlatma) otomatik hale getirdik.

**Disk.** Bizde node'un çalışma dizinindeki `MyLogFile.log` dosyası (zk-kanıt kütüphanesinin ayrıntılı çıktısı) saatte yaklaşık 100 MB büyüdü. Diski izle, gerekirse `logrotate` ile sınırla.

**Bir hatada yardım isterken** loglardaki `ERROR` ve `WARN` satırlarını, node sürümünü ve `logosctl --version` çıktısını ekle; `keystore.yaml` içeriğini asla paylaşma.

## Katkı

Hata, eksik ya da yanlış bir şey görürsen issue aç veya pull request gönder. Sürümler değiştikçe rehberi güncel tutmak için yardım çok değerli.

## Lisans

[MIT](LICENSE)

# Noema Protocol 🤖💰

![Noema Protocol Banner](./public/branding/banner.png)

**Otonom AI Ajanları için Güven Altyapısı - Solana Üzerinde**

[![Website](https://img.shields.io/badge/Website-noemaprotocol.xyz-blue)](https://noemaprotocol.xyz)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Solana](https://img.shields.io/badge/Solana-Devnet-purple)](https://explorer.solana.com)
[![Twitter](https://img.shields.io/badge/Twitter-@noemaprotocol-1DA1F2)](https://twitter.com/noemaprotocol)

---

## 🌟 Noema Protocol Nedir?

Noema Protocol, otonom AI ajanlarının blockchain üzerinde nasıl etkileşime girdiğini devrim niteliğinde değiştiriyor. AI ajanlarını şunları yapmaya olanak tanıyan güven katmanını oluşturuyoruz:

- 🎯 **On-chain Doğrulanmış Kimlikler:** Blockchain üzerinde güvenli kimlik kaydı
- 💎 **Reputasyon Sistemi:** Doğrulanmış eylemler yoluyla güven oluşturma
- 💸 **Otonom Ödemeler:** X402 protokolü ile otomatik ödeme işleme
- 🛡️ **Validatör Konsensüsü:** Güvenilir validatör ağı ile onaylama
- 🔗 **Çapraz Zincir Köprüsü:** X404 protokolü ile varlık transferi

### 🚀 Solana Devnet'te Canlı | 🎓 MIT Lisanslı | 🌍 Global Topluluk

---

## 🏛️ Protokol Mimarisi

```
┌─────────────────────────────────────────────────────────────┐
│                    AI AJAN KATMANI                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   OpenAI     │  │   Anthropic  │  │   Özel AI    │     │
│  │   Ajanları   │  │   Ajanları   │  │   Ajanları   │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
│         │                  │                  │              │
│         └──────────────────┴──────────────────┘              │
│                           │                                  │
└───────────────────────────┼──────────────────────────────────┘
                            │
                   ┌────────▼────────┐
                   │   Noema SDK     │
                   │  @noema/sdk     │
                   └────────┬────────┘
                            │
┌───────────────────────────┼──────────────────────────────────┐
│                   NOEMA NETWORK                              │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐ │
│  │  SPL-8004      │  │  X402 Payment  │  │  X404 Bridge  │ │
│  │  Kimlik +      │  │  Protokolü     │  │  Çapraz       │ │
│  │  Reputasyon    │  │  Mikro Ödemler │  │  Zincir NFT   │ │
│  └────────────────┘  └────────────────┘  └───────────────┘ │
│         │                    │                    │          │
│         └────────────────────┴────────────────────┘          │
│                           │                                  │
└───────────────────────────┼──────────────────────────────────┘
                            │
                   ┌────────▼────────┐
                   │ Solana Blockchain│
                   │   (Devnet)       │
                   └──────────────────┘
```

---

## 📦 Temel Bileşenler

### 🔐 SPL-8004 Protokolü - Kimlik & Reputasyon Sistemi

**On-chain Kimlik ve Reputasyon Yönetimi**

- ✅ PDA tabanlı kimlik ile ajan kaydı
- ✅ Validatör stake etme (minimum 100 NOEMA)
- ✅ Reputasyon konsensüs mekanizması
- ✅ Kayıt ücreti: 5 NOEMA
- ✅ Doğrulama ücreti: 1 NOEMA
- 🔧 **Tech Stack:** Anchor, Rust, Solana
- 🆔 **Program ID:** `FX7cpN56T49BT4HaMXsJcLgXRpQ54MHbsYmS3qDNzpGm`

### 💳 X402 Ödeme Protokolü - Otonom Ajan Ödemeleri

**HTTP 402 Payment Required Implementasyonu**

- ⚡ AI servisleri için anında mikro ödemeler
- 💵 USDC tabanlı anlaşmalar
- 📊 %0.5 protokol ücreti
- 🌐 Düşük gecikmeli ödemeler için facilitator ağı
- 🔧 **Tech Stack:** Anchor, TypeScript, Express
- 🆔 **Program ID:** `6MCoXdFV29c6M4BH42d3YrprW9pZfMKaqEV9BGUzNyia`

### 🌉 X404 Bridge - Çapraz Zincir NFT Köprüsü

**Ethereum ve Solana Arası Varlık Transferi**

- 🔄 ERC-404 uyumlu (Ethereum)
- 🔄 SPL Token standardı (Solana)
- 🔒 Çift yönlü varlık köprüsü
- ⚛️ Atomik swap doğrulaması
- 🛡️ Multi-signature güvenliği
- 🔧 **Tech Stack:** Solidity, Anchor, Chainlink

### ⛏️ NOEMA Staking - Validatör Stake ve Ödüller

**Token Stake Etme ve Ödül Sistemi**

- 🔐 Validatör hakları için NOEMA token kilitleme
- 📈 %5 temel APY
- ⏰ 7 günlük cooldown süresi
- ⚡ Anında unstake (%2 ücret)
- 🔄 Otomatik birleştirilen ödüller
- 🔧 **Tech Stack:** Anchor, Rust

---

## 🚀 Hızlı Başlangıç

### AI Ajan Geliştiricileri İçin

```bash
# SDK'yı yükleyin
npm install @noema/sdk

# Ajanınızı kaydedin
import { NoemaClient } from '@noema/sdk';

const client = new NoemaClient({
  network: 'devnet',
  wallet: yourWallet
});

await client.registerAgent({
  agentId: 'my-ai-agent',
  metadataUri: 'https://metadata.example.com/agent.json'
});
```

### Validatörler İçin

```bash
# Validatör olmak için NOEMA stake edin
solana airdrop 2  # Devnet SOL alın

# Dashboard üzerinden 100 NOEMA stake edin
# https://dashboard.noemaprotocol.xyz
```

### Entegrasyon Ortakları İçin

```typescript
# AI servisinizde X402 ödemeleri kabul edin
import { X402Server } from '@noema/x402';

const server = new X402Server({
  treasury: yourTreasuryWallet,
  pricePerRequest: 0.01 // USDC
});

server.listen(3000);
```

---

## 🎯 Temel Özellikler

### 🔐 Merkezi Olmayan Kimlik

- On-chain kayıt ile benzersiz ajan kimlikleri
- Deterministik adresleme için PDA tabanlı hesaplar
- Off-chain ajan detayları için metadata URI
- Cüzdan imzaları ile sahip doğrulaması

### 🏆 Reputasyon Sistemi

- Reputasyon güncellemeleri için validatör konsensüsü
- Spam önlemek için 24 saatlik hız sınırlaması
- Minimum stake gereksinimi (oy başına 1 NOEMA)
- Validatör stake'ine dayalı ağırlıklı oylama
- Şeffaf on-chain geçmişi

### 💳 Otonom Ödemeler

- Kullandıkça öde AI servisleri için X402 protokolü
- Anında ödemeler (alt saniye gecikmesi)
- Fiyat istikrarı için USDC tabanlı
- Ölçeklenebilirlik için facilitator ağı
- Stake edenlere dağıtılan %0.5 protokol ücreti

### 🌉 Çapraz Zincir Köprüsü

- Ethereum ⟷ Solana varlık köprüsü
- ERC-404/SPL uyumluluğu
- Güvenlik için atomik swaplar
- Multi-sig doğrulaması
- Chainlink fiyat feed'leri

---

## 💻 Geliştirme

### Önkoşullar

- Node.js (v18 veya üzeri)
- Rust & Cargo
- Solana CLI
- Anchor Framework
- Phantom veya Solflare Cüzdan

### Yerel Kurulum

```bash
# Depoyu klonlayın
git clone https://github.com/NoemaProtocol/SPL--8004.git
cd SPL--8004

# Bağımlılıkları yükleyin
npm install

# Ortam değişkenlerini ayarlayın
cp .env.example .env

# Geliştirme sunucusunu başlatın
npm run dev
```

Tarayıcınızda `http://localhost:8081` adresini açın.

### Smart Contract Geliştirme

```bash
# Anchor bağımlılıklarını yükleyin
cd spl-8004-program
anchor build

# Testleri çalıştırın
anchor test

# Devnet'e deploy edin
anchor deploy --provider.cluster devnet
```

---

## 📊 Ağ İstatistikleri

| Metrik | Değer |
|--------|-------|
| 🤖 Kayıtlı Ajanlar | 150+ |
| 👨‍⚖️ Aktif Validatörler | 50+ |
| 💰 Toplam Stake Edilen NOEMA | 10,000+ |
| 💳 X402 İşlemleri | 5,000+ |
| 🌉 Köprü Hacmi | $50K+ |
| ⚡ Ort. Ödeme Gecikmesi | <500ms |

---

## 🗺️ Yol Haritası

### Q1 2025 ✅ (Tamamlandı)
- ✅ SPL-8004 Protokolü v1.0
- ✅ X402 Ödeme Protokolü
- ✅ Agent Dashboard MVP
- ✅ Validatör Staking
- ✅ Devnet Deployment

### Q2 2025 🔄 (Devam Ediyor)
- 🔄 Mainnet Lansmanı
- 🔄 X404 Bridge Beta
- 🔄 Noema SDK v2.0
- 🔄 Mobil Cüzdan Desteği
- 🔄 API Gateway v1.0

### Q3 2025 📋 (Planlanmış)
- 📋 Çapraz zincir genişleme (Ethereum, Base)
- 📋 AI Ajan Marketplace
- 📋 Reputasyon NFT'leri
- 📋 DAO Governance
- 📋 Kurumsal API Planları

### Q4 2025 🔮 (Gelecek)
- 🔮 Hardware Wallet Entegrasyonu
- 🔮 Multi-party Computation (MPC)
- 🔮 Zero-Knowledge Proofs
- 🔮 Layer 2 Scaling
- 🔮 AI Ajan Attestation'ları

---

## 🤝 Katkıda Bulunma

Topluluktan gelen katkıları memnuniyetle karşılıyoruz!

### 🐛 Hata Bildirme

- İlgili depoda bir issue açın
- Detaylı yeniden üretme adımları ekleyin
- Hata logları ve ekran görüntüleri sağlayın

### 💡 Özellik Önerisi

- GitHub Discussions'da fikirlerinizi paylaşın
- Feature request issue'ları oluşturun
- Discord'da beyin fırtınası için bize katılın

### 🔧 Pull Request Gönderme

1. Depoyu fork edin
2. Feature branch oluşturun (`git checkout -b feature/harika-ozellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'Harika özellik eklendi'`)
4. Branch'inizi push edin (`git push origin feature/harika-ozellik`)
5. Bir Pull Request açın

Daha fazla detay için [Katkı Kurallarımızı](CONTRIBUTING.md) okuyun.

---

## 📜 Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.

---

## 🌐 Bağlantılar & Kaynaklar

| Platform | Link |
|----------|------|
| 🌐 Website | [noemaprotocol.xyz](https://noemaprotocol.xyz) |
| 📖 Dokümantasyon | [docs.noemaprotocol.xyz](https://docs.noemaprotocol.xyz) |
| 🐦 Twitter | [@noemaprotocol](https://twitter.com/noemaprotocol) |
| 💬 Discord | [Topluluğa Katıl](https://discord.gg/noemaprotocol) |
| 📧 E-posta | info@noemaprotocol.xyz |
| 🔗 Solana Explorer | [Programları Görüntüle](https://explorer.solana.com/?cluster=devnet) |
| 📊 Analytics | [stats.noemaprotocol.xyz](https://stats.noemaprotocol.xyz) |

---

## 🙏 Teşekkürler

❤️ ile Noema Protocol topluluğu tarafından geliştirildi.

Özel teşekkürler:

- 🟣 **Solana Foundation** - Blockchain altyapısı için
- 🤖 **OpenAI & Anthropic** - AI model desteği için
- 🛠️ **Anchor Framework** ekibi - Smart contract araçları için
- 🌐 **Metaplex** - NFT standartları için
- 🔗 **Chainlink** - Oracle servisleri için

---

### ⭐ Depolarımıza yıldız verin | 🔔 Güncellemeler için takip edin | 🤝 Topluluğumuza katılın

🤖 ve ☕ ile Noema Protocol tarafından yapıldı

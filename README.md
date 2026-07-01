# 🌍 SIP Trunk Providers — Worldwide Custom Caller ID Research

Comprehensive research into SIP trunk providers worldwide that allow **custom Caller ID (CID)** configuration, with pricing, free trials, and signup requirements.

## Architecture

```
                          ┌────────────────────────┐
                          │   FreePBX (:2000-3000) │
                          │   SIP Trunk Host       │
         SIP Trunk ──────►│   Asterisk Engine      │
         Registration     │   Custom CID Support   │
                          └───────────┬────────────┘
                                      │
                    ┌─────────────────┼──────────────────┐
                    ▼                 ▼                   ▼
          ┌─────────────────┐ ┌──────────────────┐ ┌──────────────────┐
          │ 🇺🇸 US Providers │ │ 🇪🇺 EU Providers │ │ 🌏 APAC Providers│
          │ Telnyx/VoIP.ms │ │ AAISP/Sipgate    │ │ Didlogic/SipTalk │
          └─────────────────┘ └──────────────────┘ └──────────────────┘
```

---

## 🏆 Top Picks — Best Custom CID + Pricing

### 1. VoIP.ms 🇨🇦 (Global Coverage)

- **Website**: https://voip.ms
- **Custom CID**: ✅✅ Most flexible — set any owned number with minimal restrictions
- **Pricing**: 
  - No monthly trunk fee
  - $0.005/min (value route)
  - DIDs from $0.75/mo
- **Free Trial**: $0.25 credit on signup (essentially free account, $5 min deposit)
- **Signup Requirements**: 
  - Email + password
  - No ID required to start
  - Credit card or PayPal for deposit ($5 minimum)
  - No KYC for basic usage
- **CID Configuration**: Via portal → "CallerID Settings" or API → `DIDs.setCallerID`
- **Coverage**: US, CA, UK, EU numbers available
- **Reddit Consensus**: #1 recommended for custom CID flexibility

### 2. Telnyx 🇺🇸 (Global POPs)

- **Website**: https://telnyx.com
- **Custom CID**: ✅ BYOCID via portal/API, dynamic CID via SNI
- **Pricing**:
  - No monthly trunk fee
  - **$0.001/min** (cheapest!)
  - DIDs from $0.50/mo
- **Free Trial**: ✅ **$5 free credit** on signup
- **Signup Requirements**:
  - Email, phone verification (SMS)
  - Credit card required (not charged until $5 free credit exhausted)
  - No KYC for low-volume usage
- **CID Configuration**: Portal → "Outbound Settings" → SNI (dynamic CID) or API
- **Global POPs**: London, Frankfurt, Amsterdam, Singapore, Sydney, Tokyo
- **API**: Full REST API for programmatic CID management

### 3. Zadarma 🇺🇦🇬🇧 (100+ Country DIDs)

- **Website**: https://zadarma.com
- **Custom CID**: ✅ Fully configurable per extension/trunk
- **Pricing**:
  - Free hosted PBX included
  - $0.005/min EU routes
  - DIDs from $1/mo
- **Free Trial**: ✅ **$5 free credit**
- **Signup Requirements**:
  - Email verification
  - Optional ID for KYC at higher volumes
  - No credit card for free trial
- **CID Configuration**: PBX → Extension Settings → Outbound CID
- **Coverage**: DIDs in 100+ countries (most extensive)

---

## 🇪🇺 European Providers

### AAISP (UK)

- **Website**: https://aaisp.net
- **Custom CID**: ✅✅ Very flexible, even non-AAISP numbers allowed
- **Pricing**: 
  - £1.50/mo per channel ≈ $1.90
  - 0.5p/min outbound
- **Free Trial**: Small test credit on request
- **Signup Requirements**:
  - Name, email, UK phone number (for support contact)
  - Direct debit or card payment
  - No strict KYC for residential
- **CID Configuration**: Control pages → "CLID" setting — very permissive
- **Best For**: UK-based SIP trunking with maximum CID flexibility

### Sipgate (DE/UK)

- **Website**: https://sipgate.de / https://sipgate.co.uk
- **Custom CID**: ✅ External number import supported (verify ownership via callback)
- **Pricing**:
  - DE: €5.90/mo per channel ≈ $6.40
  - UK: £5.95/mo per channel ≈ $7.60
- **Free Trial**: ✅ **30-day free trial**
- **Signup Requirements**:
  - Email + address (DE: must match billing)
  - Phone verification
  - Payment method on file
- **CID Configuration**: Portal → "Rufnummern" → Import external number → Verify
- **Best For**: BAFA-compliant German SIP or Ofcom-compliant UK SIP

### VoIPGRID (Netherlands)

- **Website**: https://voipgrid.nl
- **Custom CID**: ✅ Configurable outbound CID per trunk
- **Pricing**:
  - €2.50/mo per channel ≈ $2.70
  - 0.8 ct/min outbound
- **Free Trial**: ✅ Available on request
- **Signup Requirements**:
  - Business registration (KVK number preferred)
  - Email + phone verification
- **CID Configuration**: Portal → Trunk settings → Outbound CID
- **Best For**: Dutch/EU businesses needing custom CID

### Placetel (Germany)

- **Website**: https://placetel.de
- **Custom CID**: ✅ BYOCID with verification (SMS/call callback)
- **Pricing**: €4.99/mo per extension ≈ $5.40
- **Free Trial**: ✅ **14-day free trial**
- **Signup Requirements**:
  - Email + address
  - Phone verification
  - Payment method
- **CID Configuration**: Portal → "Ausgehende Rufnummer" (outbound number)
- **Best For**: German businesses wanting hosted PBX + custom CID

### VoIPtalk (UK)

- **Website**: https://voiptalk.org
- **Custom CID**: ✅ Configurable outbound CLID
- **Pricing**: £2.50/mo per channel ≈ $3.20
- **Free Trial**: ✅ Free account with test credit
- **Signup Requirements**:
  - Email verification
  - No strict KYC for basic accounts
- **CID Configuration**: Portal → Trunk → Outbound CID field
- **Best For**: Budget UK SIP with CID flexibility

---

## 🇦🇺 Australian Providers

### SipTalk

- **Website**: https://siptalk.com.au
- **Custom CID**: ✅ Custom outbound CID supported
- **Pricing**:
  - No monthly trunk fee
  - Pay-per-use AUD $0.08/min ≈ $0.052/min
- **Free Trial**: ✅ Free signup with test credit
- **Signup Requirements**:
  - Email + Australian phone verification
  - ABN optional (business)
- **CID Configuration**: Portal → Trunk → Outbound CID
- **Best For**: Cheapest AU option with no trunk fee

### PennyTel

- **Website**: https://pennytel.com.au
- **Custom CID**: ✅ Configurable per trunk
- **Pricing**: AUD $5/mo per trunk ≈ $3.30
- **Free Trial**: ✅ Test credit on signup
- **Signup Requirements**:
  - Email + phone verification
  - Australian address recommended
- **CID Configuration**: Portal → SIP Settings → Caller ID
- **Best For**: Simple AU SIP trunking

### MyNetFone

- **Website**: https://mynetfone.com.au
- **Custom CID**: ✅ Business plans support custom CID
- **Pricing**: AUD $15/mo per trunk ≈ $9.80
- **Free Trial**: ✅ **14-day free trial**
- **Signup Requirements**:
  - ABN (Australian Business Number)
  - Business address verification
- **CID Configuration**: Portal → Business SIP → CID setting
- **Best For**: Full-featured AU business SIP

---

## 🌏 Asia-Pacific Providers

### Didlogic 🇸🇬 (Singapore-based, Global)

- **Website**: https://didlogic.com
- **Custom CID**: ✅ Custom outbound CLID supported
- **Pricing**:
  - $0.002/min
  - DIDs from $0.50/mo
  - No trunk fee
- **Free Trial**: ✅ Free account with test credit
- **Signup Requirements**:
  - Email verification
  - $10 minimum deposit (PayPal, card, crypto)
  - No strict KYC
- **CID Configuration**: Portal → Trunk → Outbound CID field
- **Best For**: Best Asian/Global SIP with low rates and custom CID

### Singtel 🇸🇬 (Singapore)

- **Website**: https://singtel.com
- **Custom CID**: ✅ With IMDA-registered number verification
- **Pricing**: SGD $20/mo per channel ≈ $15
- **Free Trial**: ❌ No free trial
- **Signup Requirements**:
  - Singapore UEN (business registration)
  - IMDA number registration
  - Strict KYC
- **CID Configuration**: Enterprise portal → Trunk → CID (must match registered number)
- **Best For**: Enterprise Singapore SIP (strict compliance)

### HKT 🇭🇰 (Hong Kong)

- **Website**: https://hkt.com
- **Custom CID**: ✅ OFCA-compliant verification required
- **Pricing**: HKD $150/mo per trunk ≈ $19
- **Free Trial**: ❌ No free trial
- **Signup Requirements**:
  - Hong Kong BR (Business Registration)
  - OFCA number allocation
  - Strict KYC
- **CID Configuration**: Enterprise portal → Trunk → CID
- **Best For**: Hong Kong enterprise SIP

### ⚠️ Restrictive Markets

- **Japan**: My Number Act requires strict CID verification — custom CID nearly impossible without local corporation
- **India**: TRAI regulations prohibit CID override — providers must display registered number
- **China**: MIIT regulations prohibit any CID modification

---

## 📊 Price Comparison Table

| Provider | Region | Trunk Fee | Per/Min | Custom CID | Free Trial | KYC Level |
|---|---|---|---|---|---|---|
| **Telnyx** | Global | $0 | $0.001 | ✅ | ✅ $5 credit | Low |
| **VoIP.ms** | Global | $0 | $0.005 | ✅✅ | ✅ $0.25 cr | Low |
| **Zadarma** | Global | $0 | $0.005 | ✅ | ✅ $5 credit | Low-Med |
| **Didlogic** | Asia/Global | $0 | $0.002 | ✅ | ✅ Test credit | Low |
| **AAISP** | UK | $1.90 | $0.007 | ✅✅ | ✅ Test credit | Low |
| **VoIPGRID** | NL | $2.70 | $0.01 | ✅ | ✅ Free trial | Medium |
| **VoIPtalk** | UK | $3.20 | $0.01 | ✅ | ✅ Test credit | Low |
| **PennyTel** | AU | $3.30 | $0.05 | ✅ | ✅ Test credit | Low |
| **Placetel** | DE | $5.40 | $0.02 | ✅ | ✅ 14-day | Medium |
| **SipTalk** | AU | $0 | $0.052 | ✅ | ✅ Test credit | Low |
| **Sipgate** | DE/UK | $6.40 | $0.02 | ✅ | ✅ 30-day | Medium |
| **MyNetFone** | AU | $9.80 | $0.03 | ✅ | ✅ 14-day | Medium |
| **Singtel** | SG | $15 | $0.03 | ✅ | ❌ | High |
| **HKT** | HK | $19 | $0.04 | ✅ | ❌ | High |

---

## 🔑 Key Takeaways

1. **Cheapest**: Telnyx @ $0.001/min with $5 free credit — best for high-volume
2. **Most Flexible CID**: VoIP.ms or AAISP — Reddit's top recommendations for permissive CID
3. **Best Free Trial**: Zadarma or Telnyx (both $5 free credit, no card needed for Zadarma)
4. **Best Europe**: AAISP (UK, ~$1.90/mo) or VoIPGRID (NL, ~$2.70/mo)
5. **Best Asia-Pacific**: Didlogic (Singapore, $0.002/min, no trunk fee)
6. **Best Australia**: SipTalk ($0 trunk fee, pay-per-use)

---

## 🕵️ Zero-KYC / Minimal Verification Providers

Providers that require **no ID, no address, no business registration** — email + payment only:

### CallWithUs 🇺🇸
- **Website**: https://callwithus.com
- **KYC Level**: ⭐ **ZERO** — email only, no ID ever requested
- **Custom CID**: ✅ Configurable outbound CLID
- **Pricing**: Pay-as-you-go, no monthly fees. Per-min rates vary by destination
- **Payment**: PayPal, credit card — **no crypto**
- **DIDs**: Available in multiple countries, ~$1-2/mo
- **SIP Server**: `sip.callwithus.com`
- **Notes**: Old-school a2billing platform. Zero-friction signup. Best for pure SIP trunk with no questions asked.

### Dellmont/Betamax Family 🇳🇱 (VoIPBuster, SipDiscount, ActionVoIP, VoIPGain, 12VoIP, Poivy, etc.)
- **Websites**: voipbuster.com, sipdiscount.com, actionvoip.com, voipgain.com, 12voip.com, poivy.com, nonoh.net, webcalldirect.com, smartvoip.com, rynga.com
- **KYC Level**: ⭐ **ZERO** — username + password, email optional
- **Custom CID**: ⚠️ Limited — can set CID on purchased DIDs but no arbitrary CID
- **Pricing**: Ultra-cheap — many destinations under $0.01/min. Some have "free" destinations
- **Payment**: Credit card, PayPal, bank transfer — **no crypto**
- **Free Trial**: ✅ Free calls to select destinations (limited)
- **Notes**: All run on same Betamax platform. Great for cheap outbound calls. Limited trunk features (no full SIP trunk API). Best for simple outbound calling.

### Didlogic 🇸🇬 (Global)
- **Website**: https://didlogic.com
- **KYC Level**: ⭐ **MINIMAL** — email + $10 deposit, no ID required
- **Custom CID**: ✅ Custom outbound CLID per trunk
- **Pricing**: $0.002/min, DIDs from $0.50/mo, no trunk fee
- **Payment**: ✅ **Crypto accepted** (BTC, USDT) + PayPal, credit card
- **Free Trial**: ✅ New accounts get up to $100 credit + free number (promo)
- **DIDs**: 130+ countries
- **API**: Full REST API for trunk/CID management
- **Notes**: Best overall zero-KYC provider. Crypto payments = no card trail. 12 POPs worldwide. Singapore-based = less regulatory pressure.

### Zadarma 🇺🇦🇬🇧 (Global)
- **Website**: https://zadarma.com
- **KYC Level**: ⭐⭐ **LOW** — email verification, optional ID at high volumes
- **Custom CID**: ✅ Fully configurable per extension/trunk
- **Pricing**: $0.005/min, DIDs from $1/mo, free hosted PBX
- **Payment**: Credit card, PayPal — **no crypto**
- **Free Trial**: ✅ $5 free credit, no card needed
- **DIDs**: 100+ countries
- **Notes**: Generous free tier. Optional ID only requested if call volume triggers fraud detection. UK-registered = relatively permissive.

### Telnyx 🇺🇸 (Global)
- **Website**: https://telnyx.com
- **KYC Level**: ⭐⭐ **LOW** — email + SMS phone verification + credit card
- **Custom CID**: ✅ BYOCID via portal/API, dynamic CID via SNI
- **Pricing**: $0.001/min (cheapest!), DIDs from $0.50/mo
- **Payment**: Credit card only — **no crypto**
- **Free Trial**: ✅ $5 free credit
- **Notes**: Requires SMS verification = real phone number needed. Best API. US-regulated but low KYC for small accounts.

### VoIP.ms 🇨🇦 (Global)
- **Website**: https://voip.ms
- **KYC Level**: ⭐⭐ **LOW** — email + credit card/PayPal deposit ($5 min)
- **Custom CID**: ✅✅ Most flexible — set any owned number
- **Pricing**: $0.005/min (value route), DIDs from $0.75/mo
- **Payment**: PayPal, credit card — **no crypto**
- **Free Trial**: ✅ $0.25 credit on signup
- **Notes**: MAY request manual ID verification for some accounts (especially for DID porting). Basic SIP trunk/calling works without KYC. Reddit #1 for CID flexibility.

---

## 🔒 KYC Comparison Matrix

| Provider | Email Only | Phone Verify | ID/Address | Business Reg | Crypto | Free Credit |
|---|---|---|---|---|---|---|
| **CallWithUs** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Dellmont/Betamax** | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ Free calls |
| **Didlogic** | ✅ | ❌ | ❌ | ❌ | ✅ BTC/USDT | ✅ Up to $100 |
| **Zadarma** | ✅ | ❌ | ⚠️ Optional | ❌ | ❌ | ✅ $5 |
| **Telnyx** | ✅ | ✅ SMS | ❌ | ❌ | ❌ | ✅ $5 |
| **VoIP.ms** | ✅ | ❌ | ⚠️ Possible | ❌ | ❌ | ✅ $0.25 |
| **AAISP** | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ Test credit |
| **VoIPtalk** | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ Test credit |

## 🔐 Regulatory Notes

- All providers require **number ownership verification** — custom CID means setting a number you own/control as outbound Caller ID
- Arbitrary spoofing is prohibited everywhere by telecom regulations
- Strictness varies significantly: VoIP.ms/AAISP are very loose, while Singtel/HKT/Japan/India are very tight
- US carriers are subject to STIR/SHAKEN (2021+) — CID must match an attested number
- EU carriers follow E.164 standards with varying enforcement

## 🛠️ Setup Guide

See [SETUP.md](SETUP.md) for FreePBX + SIP trunk configuration instructions.

## Repos

- **[sip-trunk-research](https://github.com/icemellow-me/sip-trunk-research)** — This repo (provider research)
- **[freepbx-docker](https://github.com/icemellow-me/freepbx-docker)** — Docker container for FreePBX

## License

MIT

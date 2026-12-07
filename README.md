# repo-merkezi

Yapay zeka araç repolarının tek adresi. Repolar buraya **kopyalanmaz**: her biri `repolar/` altında bir **submodule** (işaretçi) olarak durur. Merkez hafif kalır, kaynaklar kendi sahiplerinde güncel kalır.

Herhangi bir yapay zekaya bu linki ver: **https://github.com/kutayaydeniz/repo-merkezi**
Önce `KATALOG.md`'yi okur, işe uyan repoyu seçer, sadece onu indirip kendi rehberini takip eder (kurallar `AGENTS.md`'de).

## Hangi yapay zeka ne yapabilir

| Nerede | Okur mu | Çalıştırır mı (ör. video render) |
|---|---|---|
| Claude (sohbet + bulut alanı, GitHub bağlı) | Evet | Evet |
| Claude Code (bilgisayar / web) | Evet | Evet |
| Codex | Evet | Evet |
| ChatGPT / Gemini tarayıcıda | Evet | Hayır ya da çok sınırlı |

## Örnek kullanım

> repo-merkezi'ni kullan: lemo-opuscar ile Pop Art stilinde 5 saniyelik bir hip-hop intro videosu yap.

## Kendi bilgisayarında

```
git clone https://github.com/kutayaydeniz/repo-merkezi.git
cd repo-merkezi
git submodule update --init --depth 1 repolar/lemo-opuscar   # sadece gerekeni indirir
```

## Yeni repo eklemek

Yapay zekaya "repo-merkezi'ne şu repoyu ekle: <link>" demen yeterli. Elle eklemek için:

```
git submodule add --depth 1 <link> repolar/<kisa-ad>
git config -f .gitmodules submodule.repolar/<kisa-ad>.shallow true
```

Sonra `KATALOG.md`'ye şablondaki gibi bir kart ekle ve commit'le.

## Kurallar

- `repolar/` içindekiler sadece okunur kaynaktır; projeler bu reponun dışında yapılır.
- Başkasının kodu kopyalanmaz, link (submodule) verilir. Her reponun lisansı kendi içindedir.

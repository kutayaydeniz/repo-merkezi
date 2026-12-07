# KATALOG

Her kart: ne yapar, ne zaman kullanılır, neye ihtiyaç duyar, nereden başlanır.
Each card: what it does, when to use it, what it needs, where to start. Agents: pick from here, then follow the repo's own guide.

---

## Repolar (submodule, `repolar/` altında)

### lemo-opuscar
- **Kaynak:** https://github.com/lemomo-ai/lemo-opuscar
- **Klasör:** `repolar/lemo-opuscar`
- **Ne yapar:** Tamamen kodla kısa film üretir (canvas/WebGL kareleri, müzik, seslendirme → MP4). 99 film stili var: Pop Art, Isometric People Scene, Silhouette Rhythm, Neon Tubes, Watercolor Brush, Ukiyo-e, Data Storytelling, 3D Map Explainer…
- **Ne zaman:** video, kısa film, tanıtım, açıklayıcı animasyon, intro, sunuma gömülecek klip istendiğinde. / video, short film, promo, explainer, animation, intro clip.
- **Ne zaman değil:** var olan bir videoyu kesmek, kırpmak, dönüştürmek.
- **İhtiyaç:** Node 20+, ffmpeg 7+, Python 3.11+ (veya uv). Windows'ta Git Bash. ✦ işaretli 3 stil ayrıca bir görsel üretici ister. Bir film 30–60 dk sürer, epey token harcar.
- **Başlangıç:** `repolar/lemo-opuscar/AGENTS.md` → stil listesi `styles/README.md` → demolar: https://lemomo-ai.github.io/lemo-opuscar/
- **Kurulum:** kütüphane kökünden `sh plugin/skills/lemo-opuscar/scripts/setup.sh deps`
- **Çıktı yeri:** hub'ın dışında bir proje klasörü (asla `repolar/` içine değil).

---

## Araçlar (submodule yok, kendi kendine kurulur)

### HyperFrames
- **Ne yapar:** HTML + CSS + GSAP ile yazılmış animasyonları MP4'e render eden komut satırı aracı. scenes.design'daki hazır motion graphics prompt'ları bununla render edilir.
- **Ne zaman:** scenes.design'dan alınmış bir sahne prompt'u ya da HTML/GSAP animasyonu video olacaksa.
- **Kullanım:** `npx hyperframes render` (npm paketi, klonlamaya gerek yok).
- **Kaynak:** https://scenes.design

---

## Kart şablonu

```
### <kısa-ad>
- **Kaynak:** <github url>
- **Klasör:** `repolar/<kısa-ad>`
- **Ne yapar:** <1–2 cümle, reponun kendi anlattığı>
- **Ne zaman:** <hangi isteklerde seçilmeli; Türkçe + İngilizce anahtar kelimeler>
- **Ne zaman değil:** <karıştırılabileceği işler>
- **İhtiyaç:** <sistem araçları, API anahtarı, GPU…>
- **Başlangıç:** <ilk okunacak dosya>
```

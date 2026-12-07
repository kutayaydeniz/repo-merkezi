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

### manim (ManimGL, 3Blue1Brown sürümü)
- **Kaynak:** https://github.com/3b1b/manim
- **Klasör:** `repolar/manim`
- **Ne yapar:** Python koduyla hassas, programatik animasyonlar üretir; açıklayıcı matematik videoları için tasarlanmış (3Blue1Brown videolarının motoru). Formül, grafik, geometri, vektör, adım adım dönüşüm animasyonları.
- **Ne zaman:** matematik / mühendislik / algoritma anlatımı, formül ve grafik animasyonu, ders ya da sınav konusu açıklayan video. / math explainer, equation animation, graph, geometry, algorithm visualization.
- **lemo-opuscar ile farkı:** manim = kesin, matematiksel, sade anlatım; lemo-opuscar = stilli, hikâyeli kısa film (müzik, seslendirme, sanat stili).
- **Ne zaman değil:** Manim Community sürümü (`pip install manim`) isteniyorsa. İki sürüm ayrı; bu repo `manimgl` paketi, kurulum talimatları birbirine karışmamalı.
- **İhtiyaç:** Python 3.10+, FFmpeg, OpenGL; LaTeX isteğe bağlı (formüller için; Windows'ta MiKTeX). Linux'ta Pango geliştirme başlıkları.
- **Kurulum:** `pip install manimgl` (ya da repo içinde `pip install -e .`)
- **Başlangıç:** `repolar/manim/README.md` → örnekler `example_scenes.py` → dokümantasyon https://3b1b.github.io/manim/
- **Kullanım:** `manimgl <dosya>.py <SahneAdı> -w` (videoyu dosyaya yazar; `-s` son kareyi gösterir). 3Blue1Brown'un video kodları: https://github.com/3b1b/videos (eski videolar güncel sürümle uyumsuz olabilir).
- **Lisans:** MIT.

### pixelfx
- **Kaynak:** https://github.com/patch-gg/pixelfx
- **Klasör:** `repolar/pixelfx`
- **Ne yapar:** 244 piksel art efekt ve animasyon; her biri küçük bir kod dosyası (`src/fx/<kategori>/<ad>.js`). Ateş, patlama, büyü, hava durumu, UI, toplanabilir eşyalar, canlılar, geçişler; 12 tam saldırı hareketi (karakter hazırlanır, vurur, isabette donar, toparlanır). Renk paleti değiştirilebilir, aynalanabilir.
- **Çıktılar:** tarayıcı oyununda doğrudan kod (canvas, Phaser, PixiJS, Kaplay, three.js; bağımlılık yok), herhangi bir motor için sprite sheet (PNG + Aseprite tarzı JSON: Godot, Unity, GameMaker…), GIF ve MP4.
- **Ne zaman:** piksel art efekt, oyun VFX'i, sprite sheet, retro/8-bit animasyon, kısa piksel geçiş ya da efekt klibi (sosyal medya, sunum). / pixel art effect, game VFX, sprite sheet, retro animation.
- **Ne zaman değil:** gerçekçi ya da vektör animasyon, uzun hikâyeli film (→ lemo-opuscar), matematik anlatımı (→ manim).
- **İhtiyaç:** Node 18+; MP4 çıktısı için ffmpeg.
- **Başlangıç:** ajanlar için `repolar/pixelfx/skills/pixelfx/SKILL.md` (reponun kendi Claude skill'i), sonra `README.md`; efekt listesi `docs/CATALOG.md`; yeni efekt yazma kuralları `docs/AUTHORING.md`; galeri: https://patch-gg.github.io/pixelfx/
- **Kullanım:** `node tools/render.mjs fire/torch --gif` (ya da `--mp4`, `--sheet`); renk: `--opts '{"palette": ["#102","#215","#43a","#8cf","#cff","#fff"]}'`; yeni efekt: `node tools/new.mjs <kategori>/<ad>` → `render.mjs` → `check.mjs`.
- **Lisans:** MIT (kod ve efektler, ticari kullanım dahil). İstisna: `gallery/fonts` içindeki Patch Pixel fontu MIT kapsamında değil (`NOTICE.md`).

### video-shotcraft
- **Kaynak:** https://github.com/Vincentwei1021/video-shotcraft
- **Klasör:** `repolar/video-shotcraft`
- **Ne yapar:** Bir ürünün / web sitesinin / uygulamanın gerçek sayfa ekran görüntülerinden sinematik tanıtım filmi yapar. Remotion (React ile video) kullanır; video üretici yapay zeka değil, her kare kodla çizilir. 124 hazır "çekim kartı" (150 çekim, 10 kategori), hazır "Ink Press" tanıtım şablonu, müziğe göre kurgu (beat sync), Freesound'dan ses efekti seçimi, kare kare kontrol. Teslimden sonra tarayıcıda CapCut benzeri düzenleyici (Motion Workbench) açar; isteğe bağlı JianYing (CapCut CN) taslağı ve sosyal medyaya yayın.
- **Çıktı:** MP4 1920×1080, 30 fps, müzik ve ses efektli + filmin tam Remotion kaynak kodu.
- **Ne zaman:** ürün / uygulama / site / proje tanıtım videosu, lansman filmi, GitHub reposu için tanıtım, arayüz ekranlarıyla anlatılan video, tek bir sinematik çekim (ör. ürün kartı yakın planı). / product promo, launch film, app or website demo video, single shot effect.
- **Ne zaman değil:** hikâyeli, stilli kısa film (→ lemo-opuscar), matematik anlatımı (→ manim), piksel art efekt (→ pixelfx). Hazır videoya sadece ses efekti eklemek ise bu repo onu da yapar.
- **İhtiyaç:** Node.js + npm, ffmpeg/ffprobe; uv sadece müzik vuruş analizi için; puppeteer sayfa yakalama için (kendisi kurar). Freesound için API anahtarı gerekmez. Başsız Linux'ta: `--concurrency=1` ve `--browser-executable=<chrome-headless-shell yolu>` (README "Headless Linux / CI notes").
- **Başlangıç:** ajanlar için `repolar/video-shotcraft/SKILL.md` (çoğu Çince) → iş akışı `references/pipeline.md`; şablon `template/TEMPLATE.md`; çekim kartları `references/shots/`. İnsan için Türkçe README: `README_TR.md`. Galeri: https://vincentwei1021.github.io/video-shotcraft/
- **Lisans:** Apache-2.0.

### claude-animated-shorts (skill adı: `cartoon-3d-short`)
- **Kaynak:** https://github.com/mromidev/claude-animated-shorts
- **Klasör:** `repolar/claude-animated-shorts`
- **Ne yapar:** 55–70 saniyelik **dikey animasyon hikâye shortları** üretir: renkli 3D bir dünyada mürekkep çizgili 2D karakterler, boyanmış kasaba, lens bulanıklığı, kayan kamera, seslendirme, sentezlenmiş marş müziği ve ses efektleri. Remotion içinde three.js ile kendi bilgisayarında render edilir; video üreten yapay zeka yok. Örnek film: "The Bridge That Fell for a Song" (67 sn, 1831 Broughton köprüsü).
- **İçinde:** `SKILL.md` (tüm iş akışı, kurallar, düzeltmeler), `templates/bridge/` (örnek filmin tam kaynağı), `templates/audio/` (SFX, müzik, ducking ve ses seviyesi), `templates/scripts/` (still, karşılaştırma sayfası, kare kare kontrol), `references/` (20 viral shorttan ölçülmüş stil kitabı, 7 rapor, 38 referans kare).
- **Ne zaman:** Reels / Shorts / TikTok için dikey, karakterli, anlatıcılı hikâye videosu; tarih ya da bilim hikâyesi; "çizgi film gibi 3D short". / vertical animated story short, cartoon history or science short.
- **Ne zaman değil:** yatay ya da 7–15 sn'lik kısa klip (→ lemo-opuscar, pixelfx), ekran görüntüsüyle ürün tanıtımı (→ video-shotcraft), elle timeline düzenleme (→ HyperFrames Studio).
- **İhtiyaç:** Remotion + `@remotion/three`, Node, Python 3, ffmpeg. `REMOTION_TMP`'yi geniş bir diske ayarla: her Remotion paketi `public/` klasörünü (~1,3 GB) geçici klasöre kopyalıyor. Seslendirme için bir TTS adımı var (`SKILL.md`).
- **Başlangıç:** `repolar/claude-animated-shorts/SKILL.md` → `references/STYLE_BIBLE.md`. Claude Code skill olarak kurulum: klasörü `~/.claude/skills/cartoon-3d-short/` altına koy, sonra "Use the cartoon short skill and make a short about …".
- **Kural:** hikâye, karakterler ve ses her zaman kendinin olmalı; referanslar sadece görünüm için.
- **Lisans:** kod ve dokümanlar MIT. Referans kareler yalnızca stil çalışması için eklenmiş.

### awesome-opus5-5-videos (prompt kütüphanesi, araç değil)
- **Kaynak:** https://github.com/yihui-dev/awesome-opus5-5-videos · galeri (orijinal + yeniden yapım yan yana): https://skillry.dev/ai-videos/opus-5-5
- **Klasör:** `repolar/awesome-opus5-5-videos`
- **Ne yapar:** Claude Opus 5.5'e kodla (HTML, Canvas, SVG, Three.js, GLSL, GSAP) yazdırılmış viral videoların **703 prompt'u**; her biri yaratıcısının orijinal paylaşımına bağlı. Kategoriler: motion graphics 369, 3D sahne 117, açıklayıcı 116, oyun / etkileşimli 101. En sık teknikler: canvas, svg, threejs, shader, gsap; 15'i piksel art.
- **Ne zaman:** fikir ve ilham; "şuna benzer bir video yap" için hazır prompt bulmak; yeni bir video için prompt yazmadan önce iyi örneklere bakmak. Bulunan prompt'u çalıştırmak için başka bir araç gerekir (HyperFrames, lemo-opuscar, pixelfx vb.).
- **Ne zaman değil:** render ya da düzenleme; bu repoda çalışan kod yok, sadece prompt'lar.
- **Ajan için arama:** `data/videos.json` (alanlar: `slug`, `category` = motion / 3d / explainer / interactive, `tech_tags`, `prompt`, `prompt_partial`, `post_url`). Örnek: `jq '.[] | select(.category=="explainer") | .prompt' data/videos.json`. Tek tek dosyalar: `prompts/<slug>.md`.
- **Dikkat:** prompt'lar ve videolar yaratıcılarına ait; bazıları yalnızca kısmi prompt (`prompt_partial: true`). Bazı prompt'lar başkalarının markalı karakterlerini ya da dünyalarını anıyor: fikir olarak kullan, o karakterleri kopyalama.
- **Lisans:** liste MIT; içerik yaratıcılarına ait.

---

## Blender (3D animasyon ve hareket yakalama, `repolar/blender/` altında)

Üçü bir zincir oluşturur: **hareketi bir videodan ya da kameradan yakala → Blender'daki karaktere aktar.** Blender ajanla yönetilecekse resmi **Blender MCP** eklentisi: https://www.blender.org/lab/mcp-server/

### mixamo-llm-mocap
- **Kaynak:** https://github.com/squall01337/mixamo-llm-mocap
- **Klasör:** `repolar/blender/mixamo-llm-mocap`
- **Ne yapar:** Sabit kamerayla çekilmiş **herhangi bir videoyu** (gerçek çekim ya da yapay zekayla üretilmiş video) bir Mixamo karakterinin temiz FK animasyonuna çevirir. Kıyafet ya da sensör yok, elle keyframe yok. Bir ya da iki kişi (ör. dövüş sahnesi). Bilekler ve omurga dönüşleri, ayak teması, parmaklar videodan okunur; kalite kontrol ve yan yana karşılaştırma videosu üretir. Baştan sona **yapay zeka ajanının çalıştırabileceği** şekilde yazılmış.
- **Ne zaman:** "bu videodaki hareketi 3D karaktere aktar", kendi çekiminden ya da AI videodan animasyon, Mixamo karakteriyle kısa 3D sahne. / video to 3D animation, markerless mocap from a single video, retarget to Mixamo.
- **Ne zaman değil:** canlı (gerçek zamanlı) yakalama (→ rokoko), çok kameralı ölçümlü yakalama (→ freemocap).
- **İhtiyaç:** Blender 5.1+, **NVIDIA GPU ~8 GB VRAM** (RTX 4080'de geliştirilmiş), GVHMR poz tahmin modeli (ayrı repo, ~5 GB checkpoint), SMPL-X vücut modeli (ücretsiz araştırma kaydı ile), Mixamo karakteri (mixamo.com, FBX, T-poz; dağıtılamaz). Windows'ta denenmiş kurulum tarifi var.
- **Başlangıç:** `README.md` → `docs/INSTALL.md` → `docs/PIPELINE.md`, `docs/PITFALLS.md`; AI video ile kaynak üretmek için `docs/PROMPTING.md`.
- **Lisans:** kod MIT. SMPL-X ve GVHMR'nin kendi lisansları var (SMPL-X araştırma lisansı); ticari işte onlara bak.

### freemocap
- **Kaynak:** https://github.com/freemocap/freemocap · https://freemocap.org
- **Klasör:** `repolar/blender/freemocap`
- **Ne yapar:** Ücretsiz, açık kaynak, **araştırma düzeyinde hareket yakalama** sistemi. Sıradan webcam'lerle (bir ya da birkaç kamera) kıyafetsiz, işaretsiz tam vücut yakalama; arayüzlü uygulama, Blender'a aktarım.
- **Ne zaman:** kendi hareketini kameralarla kaydedip 3D iskelete çevirmek, birden çok açıdan daha doğru ölçüm, eğitim / araştırma, biyomekanik.
- **Ne zaman değil:** tek bir hazır videodan karakter animasyonu (→ mixamo-llm-mocap), Rokoko donanımıyla canlı akış (→ rokoko).
- **İhtiyaç:** Python 3.9–3.11 (3.11 önerilir). Kurulum: `pip install freemocap[cuda]` (NVIDIA) ya da `pip install freemocap[cpu]` (GPU yoksa), sonra `freemocap` komutuyla arayüz açılır. Kaynak koddan kurulum `uv` ve Node.js ister. Proje kendini "geliştirme aşamasında" olarak tanımlıyor.
- **Başlangıç:** `README.md` (QUICKSTART bölümü), `freemocap-docs/`.
- **Lisans:** AGPL-3.0 (değiştirip dağıtırsan ya da ağ üzerinden sunarsan kaynak kodunu açman gerekir).

### rokoko-studio-live-blender
- **Kaynak:** https://github.com/Rokoko/rokoko-studio-live-blender
- **Klasör:** `repolar/blender/rokoko-studio-live-blender`
- **Ne yapar:** Rokoko'nun resmi Blender eklentisi. **Rokoko Studio'dan Blender'a gerçek zamanlı hareket verisi akışı**: tam vücut, yüz (52 blendshape), parmaklar (SmartGloves), kamera ve prop; 5 oyuncuya kadar. Blender'dan Studio'yu uzaktan kontrol, farklı karakter iskeletleri arasında retarget.
- **Ne zaman:** Rokoko Studio ile kayıt ya da canlı yakalama yapılıyorsa; hazır animasyonu başka bir karakter iskeletine aktarmak (retarget) için de işe yarar.
- **Ne zaman değil:** Rokoko Studio kullanılmıyorsa canlı akış kısmı çalışmaz (→ freemocap, mixamo-llm-mocap).
- **İhtiyaç:** Blender 2.80+, Rokoko Studio 2.4.8+ (canlı akış için), ilk kurulumda internet. Karakter T-pozda olmalı.
- **Kurulum:** repo zip'ini indir → Blender `Edit > Preferences > Add-ons > Install...` → "Rokoko Studio Live"ı aç → 3D görünümde `N` → **Rokoko** sekmesi.
- **Başlangıç:** `README.md`; destek: https://support.rokoko.com
- **Lisans:** LGPL-3.0.

---

## Araçlar (submodule yok, kendi kendine kurulur)

### HyperFrames (HeyGen)
- **Kaynak:** https://github.com/heygen-com/hyperframes · dokümantasyon https://hyperframes.heygen.com
- **Ne yapar:** HTML, CSS, JavaScript, medya ve GSAP animasyonlarını deterministik MP4'e çeviren açık kaynak video çerçevesi. Remotion'a benzer ama React yerine düz HTML. Üç kullanım: (1) **HyperFrames Studio** masaüstü uygulaması (Mac/Windows/Linux, ücretsiz plan): önizleme + zaman çizelgesi + ses katmanları, yazarak / göstererek / çizerek düzenleme, içinde bilgisayardaki ajan çalışır (Claude Code, Codex, OpenCode…); (2) kodlama ajanı skill'leri; (3) Claude sohbet bağlayıcısı "HyperFrames by HeyGen".
- **Ne zaman:** bir videoyu Claude'la üretip **görerek elle düzenlemek** (stüdyo, timeline, ses ayarı); scenes.design sahne prompt'ları; HTML/GSAP animasyonunu videoya çevirmek; kendi çekimlerine altyazı, müzik, metin; ürün demosu, lansman, açıklayıcı video.
- **Ne zaman değil:** React/Remotion projesi (→ video-shotcraft), matematik anlatımı (→ manim).
- **İhtiyaç:** CLI için Node.js 22.19+ ve FFmpeg. Studio uygulaması ücretsiz HeyGen hesabıyla giriş ister. Ücretsiz plan: yerel export sınırsız, AI seslendirme / altyazı / müzik / efekt, ayda 3 AI video klip; bulut export yok. Pro ($25/ay) üst modeller + kredi. Ajan ücreti ajanın kendi hesabından (Claude Code → Claude aboneliği).
- **Kullanım (CLI):** `npx hyperframes init <ad>` → `npx hyperframes preview` (tarayıcıda editör: canvas, timeline, keyframe) → `npx hyperframes render`. Ajan skill'leri: `npx hyperframes skills update`. Projeyi Studio'ya vermek: `npx hyperframes open` (şimdilik Mac) ya da uygulamada **File > Open Folder** / **Import projects**; geri dönüşte `npx hyperframes catch-up`.
- **Başlangıç:** repodaki `AGENTS.md`, `docs/quickstart.mdx`, `docs/studio-app/`.
- **Lisans:** Apache-2.0 (ticari kullanım dahil).
- **İlgili:** https://scenes.design (HyperFrames için hazır sahne prompt'ları).

### Remotion
- **Kaynak:** https://github.com/remotion-dev/remotion · dokümantasyon https://www.remotion.dev/docs (1.200+ sayfa)
- **Ne yapar:** React ile programatik video. Üç kullanım: ajanla (fikirden videoya), etkileşimli (Remotion Studio: tarayıcıda önizleme + timeline), kodla. Toplu render (Lambda, Vercel, kendi sunucun), tarayıcıda oynatıcı (Player), kendi video editörünü yapma (Editor Starter). Hazır şablonlar, geçişler, efektler, altyazı, ses efektleri, renk düzeltme.
- **Ne zaman:** React/TypeScript ile video projesi; aynı şablondan çok sayıda video (veriyle kişiselleştirme); video-shotcraft ya da claude-animated-shorts projelerini açıp düzenlemek (ikisi de Remotion üzerine kurulu ve onu kendileri kurar).
- **Ne zaman değil:** React istemeyen düz HTML video (→ HyperFrames), hazır stilli kısa film (→ lemo-opuscar).
- **İhtiyaç:** Node.js. İlk render'da kendi başsız Chrome'unu indirir.
- **Kullanım:** yeni proje `npx create-video@latest` → önizleme `npx remotion studio` → render `npx remotion render`. Ajan skill'leri: https://www.remotion.dev/docs/agents/skills (`npx skills add remotion-dev/skills`).
- **Lisans (dikkat):** açık kaynak değil, "source-available". **Ücretsiz:** bireyler, en fazla 3 çalışanlı şirketler, kâr amacı gütmeyenler, deneme aşaması; ticari video üretimi dahil. Daha büyük kâr amaçlı şirketler için ücretli Company License gerekir. Remotion'dan türetilmiş bir aracı satmak, kiralamak ya da lisanslamak yasak. Remotion 5.0'da lisans biraz değişecek. Ayrıntı: https://github.com/remotion-dev/remotion/blob/main/LICENSE.md

---

## Temel araçlar (altyapı: diğer repolar bunlara dayanır)

### FFmpeg
- **Kaynak:** https://github.com/FFmpeg/FFmpeg · https://ffmpeg.org
- **Ne yapar:** Video ve sesi dönüştürme, kesme, birleştirme, sıkıştırma, ses ayrıştırma, kare çıkarma, altyazı gömme. Neredeyse her video aracının altında çalışan motor.
- **Ne zaman:** format çevirme (mov → mp4), video kesme, videodan ses ya da kare çıkarma, boyut küçültme, dikey (9:16) çevirme, ses seviyesi normalleştirme. Ayrıca **lemo-opuscar (7+ ister), HyperFrames, Remotion, video-shotcraft, claude-animated-shorts, pixelfx (MP4), whisper ve yt-dlp** için gereksinim.
- **Kurulum (Windows):** `winget install Gyan.FFmpeg` → yeni terminalde `ffmpeg -version`. Kaynaktan derlemeye gerek yok; repo sadece kaynak kodu.
- **Lisans:** LGPL-2.1+ (bazı derlemeler GPL bileşenleri içerir).

### yt-dlp
- **Kaynak:** https://github.com/yt-dlp/yt-dlp
- **Ne yapar:** Binlerce siteden ses ve video indiren komut satırı aracı; en iyi kaliteyi otomatik seçer, format süzme, meta veri, eklenti desteği.
- **Ne zaman:** referans ya da ilham videosunu yerelde incelemek, kendi yüklediğin bir videonun kopyasını almak, bir videodan sadece ses ya da altyazı almak.
- **Dikkat:** başkasının videosunu indirmek platformun kurallarına ve telif hakkına takılabilir. Kendi içeriğin, izin verilen ya da serbest lisanslı içerik için kullan; indirilen videoyu kendi işinde yeniden yayımlama.
- **Kurulum:** `winget install yt-dlp` ya da `pip install -U yt-dlp`. Video ve sesi birleştirmek için FFmpeg gerekir. Güncelleme: `yt-dlp -U`.
- **Kullanım:** `yt-dlp <link>`; sadece ses: `yt-dlp -x --audio-format mp3 <link>`.
- **Lisans:** Unlicense (kamu malı).

### Whisper (OpenAI)
- **Kaynak:** https://github.com/openai/whisper
- **Ne yapar:** Konuşma tanıma: sesi ya da videoyu yazıya döker (Türkçe dahil çok dilli), İngilizceye çeviri, dil tespiti. Altyazı dosyası (srt, vtt) üretir. Farklı boyutlarda modeller: küçükler hızlı, büyükler daha doğru; `turbo` hızlıdır ama çeviri yapmaz.
- **Ne zaman:** Reels / Shorts için altyazı, ders kaydı ya da podcast dökümü, video içinde aranacak metin, HyperFrames / video-shotcraft altyazıları için kelime zamanlaması.
- **Kurulum:** Python + PyTorch + FFmpeg; `pip install -U openai-whisper`. NVIDIA GPU varsa çok hızlanır, CPU'da büyük modeller yavaştır.
- **Kullanım:** `whisper video.mp4 --language Turkish --model turbo --output_format srt`.
- **Lisans:** MIT.

### GSAP (GreenSock)
- **Kaynak:** https://github.com/greensock/GSAP · https://gsap.com
- **Ne yapar:** Web için yüksek performanslı JavaScript animasyon kütüphanesi: CSS, SVG, canvas ve JavaScript'in eriştiği her şeyi canlandırır; zaman çizelgesi (timeline), ScrollTrigger gibi eklentiler.
- **Ne zaman:** HTML ile yazılan her video ve animasyon: **HyperFrames kompozisyonlarının animasyon dili GSAP**, scenes.design sahneleri ve awesome-opus5-5-videos'taki prompt'ların çoğu GSAP kullanır. Ayrıca web sitesi, sunum ve artifact animasyonları.
- **Kurulum:** `npm install gsap` ya da CDN (`https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js`). Bağımlılık yok.
- **Lisans:** tüm eklentileri dahil tamamen ücretsiz (GSAP'ın kendi standart lisansı; ticari kullanım serbest).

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

# راية القبيلة: غزوة الخيول | Tribal Banner: Horse Raid

**DEVELOPED BY MURTAZA / MURTAZA GAME STUDIO**
المطور مرتضى / Developer Mortada

لعبة غزوة خيول ثلاثية الأبعاد في المتصفح (Three.js/WebGL): امتطِ حصانك في واحة صحراوية وقت الغروب — كثبان، نخيل متمايل، خيام قبيلة ونار مخيم، بركة ماء وصخور — واجمع **12 راية قبيلة** متناثرة وارجع بها إلى مخيم قبيلتك قبل انتهاء الوقت (150 ثانية). خمسة فرسان من القبيلة المنافسة يطاردونك بذكاء اصطناعي، وصدمتهم تنقص صحتك وتُسقط راية من يدك؛ صدّهم بسيفك، واشرب من قِرَب الماء لتتشافى، واعدُ بسرعة (تيربو) بعداد طاقة، واجمع الرايات بتتابع لكومبو حتى ×5.

A 3D horse-raid browser game (Three.js/WebGL): ride across a sunset oasis — dunes, swaying palms, tribal tents and a campfire, a pond and rocks — gather **12 tribal banners** and bring them back to your camp before the 150-second timer ends. Five rival riders hunt you with AI; a crash costs health and knocks a banner from your hands. Fight them off with your sword, drink from water skins to heal, gallop with an energy meter, and chain pickups for a combo up to ×5.

## طريقة اللعب | How to play

- 🕹️ **الركوب:** عصا لمس تناظرية على الآيفون، أو WASD/الأسهم، أو إمساك الماوس للتوجيه نحو المؤشر.
  **Ride:** analog touch joystick on iPhone, WASD/arrows, or hold the mouse to steer toward the cursor.
- ⚔️ **السيف:** زر السيف الكبير (112px) أو مسافة — يضرب الفرسان القريبين، ضربتان تُسقطان الفارس.
  **Sword:** big sword button (112px) or Space — strikes nearby rivals; two hits down a rider.
- 💨 **العدو:** زر العدو أو Shift — سرعة قصوى تستهلك الطاقة وتتجدد عند التمهل.
  **Gallop:** gallop button or Shift — top speed that drains energy, which regenerates.
- 🎥 **C** لتبديل الكاميرا (مطاردة/عالية/قريبة) · **P** للإيقاف المؤقت · زر اللغة عربي/English · زر كتم الصوت.
  **C** cycles 3 cameras (chase/high/close) · **P** pauses · language toggle Arabic/English · mute button.
- 🚩 اجمع الرايات الذهبية المتوهجة (تظهر على الرادار)، ثم ارجع داخل حلقة المخيم الذهبية للفوز. 💧 قِرَب الماء تشفي +30.
  Gather the glowing golden banners (shown on the live radar), then return inside the golden camp ring to win. Water skins heal +30.
- النقاط: راية 100×الكومبو، ضربة سيف +40، إسقاط فارس +120، ماء +25، ومكافأة وقت وصحة عند الفوز. أفضل نتيجة محفوظة على جهازك.
  Scoring: banner 100×combo, sword hit +40, rival down +120, water +25, plus time/health win bonus. Best score saved locally.

## الروابط | Links

- 🎮 العب الآن | Play: _(placeholder — يُضاف رابط النشر هنا | publish link to be added)_
- 💻 الكود | Source: _(placeholder — مستودع GitHub المقترح: `tribal-banner-horse-raid`)_
- 🕹️ itch.io: _(placeholder)_
- 🏟️ MURTAZA GAME STUDIO: https://murtaza-omr.github.io/murtaza-game-studio/

## التقنية | Tech

- ملف واحد `index.html` — Three.js r128 من CDN، مجسمات إجرائية حقيقية (حصان بأرجل عدْو متحركة، فارس براية متموجة، نخيل وخيام)، فيزياء حركة وتصادم، ذكاء فرسان منافسين، صوت WebAudio بطبقات (حوافر، صفير سيف، رياح صحراء)، HUD زجاجي متحرك ورادار حي، غروب ديناميكي، جودة تكيفية وحدّ pixel-ratio للهاتف.
- Single-file `index.html` — Three.js r128 via CDN, real procedural 3D geometry (galloping horse, banner rider, palms, tents), movement/collision physics, rival-rider AI, layered WebAudio (hoofbeats, sword whoosh, desert wind), animated glass HUD with live radar, dynamic sunset, adaptive quality with pixel-ratio cap.
- اختبار | Tests: `node test-logic.js` (منطق نقي مستخرج من اللعبة + بوت يفوز بعدة بذور) و`node test-browser.js` (متصفح headless بمقاس آيفون 390×844).
  `node test-logic.js` (pure logic extracted from the game + winning bot on several seeds) and `node test-browser.js` (headless browser, iPhone-size 390×844).

## التواصل | Contact

📸 Instagram: [@hd34](https://instagram.com/hd34) · 📞 +17633422732 · +447576061496

© المطور مرتضى / Developer Mortada — MURTAZA GAME STUDIO

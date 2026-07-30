# ClipCraft AI — Setup Guide

## Ye kya hai
Ek Android app jo AI se short video clips banata hai. Web app (HTML/JS)
+ Cloudflare Worker backend + GitHub Actions se auto-build hone wala APK —
sab kuch tumhare current mobile-only workflow ke saath compatible.

## ⚠️ Zaroori reality check — 30s se 2min wale video
Kling, Veo, Runway — koi bhi text-to-video API ek single generation mein
**5-10 second se zyada** ka clip nahi banata. Ye API ki hard limit hai, koi
bhi "app" isse bypass nahi kar sakta.

Iska matlab: agar tumhe 30s-2min ka "video" chahiye, toh do options hain:

1. **MVP (abhi jo bana hai)**: Sirf 5s/10s single clips generate karo.
   Users inhe seedha reels/status ke liye use kar sakte hain.
2. **Phase 2 (baad mein add karo)**: Multiple clips generate karke unhe
   "stitch" (jodo) karke ek lamba video banao. Isके liye ek video-editing
   API chahiye hoga (jaise Shotstack.io — cloud-based, no ffmpeg install
   zaroori) jo clips ko concatenate kare. Ye ek alag integration hai, MVP
   ke baad add karna.

Is se cost bhi seedha juda hai — agar 2-min video ke liye 12-24 alag
clips generate karne padein, toh cost bhi utni hi guni ho jayegi. Isliye
free users ko pehle sirf single clip tak limit rakhna hi safe hai.

## Architecture
```
[Android App / WebView]  →  [Cloudflare Worker]  →  [Kling AI API]
    (www/index.html)          (video-worker.js)
```

- **App**: `www/index.html` — UI, prompt input, duration picker, history
- **Backend**: `worker/video-worker.js` — real rate-limiter (KV storage),
  calls Kling, polls for the finished video, returns the URL
- **APK build**: `.github/workflows/build-apk.yml` — GitHub khud APK
  bana ke deta hai, tumhe Android Studio kabhi nahi chahiye

## Setup steps (mobile se bhi ho sakta hai)

### 1. Magic Hour API key lo (FREE)
- magichour.ai pe free account banao — koi credit card nahi chahiye
- Developer dashboard se API key generate karo
- Signup pe one-time free credits milte hain + roz additional free
  credits — MVP test karne ke liye kaafi hain, koi payment nahi
- ⚠️ Free tier personal/non-commercial testing ke liye hai — jab app
  real users ke saath launch karoge, tab Magic Hour ke current terms
  dobara check karna paid plan ki zaroorat padegi ya nahi

### 2. Cloudflare Worker deploy karo
- workers.cloudflare.com pe jaao, mobile browser se bhi ho jata hai
- "Create Worker" → naam do → `worker/video-worker.js` ka pura code
  paste kar do editor mein → Deploy
- Settings → Variables → KV Namespace Binding: naya KV namespace banao,
  naam do `RATE_LIMIT_KV`, isko Worker se bind karo
- Settings → Variables → Secrets: `MAGIC_HOUR_API_KEY` naam se apni
  Magic Hour key add karo
- Deploy ke baad tumhe ek URL milega jaisa
  `https://clipcraft-ai.<your-subdomain>.workers.dev`

### 3. App ko backend se connect karo
- `www/index.html` mein line dhoondo:
  ```js
  const BACKEND_URL = "https://your-worker-subdomain.workers.dev";
  ```
  Isko apne actual Worker URL se replace karo

### 4. GitHub pe push karo
- Jaise FileMagicPro ke saath karte ho, waise hi is poore folder ko
  GitHub repo mein push karo (mobile GitHub interface se)
- Push hote hi GitHub Actions khud APK banayega —
  Repo → Actions tab → latest run → "Artifacts" → APK download karo

### 5. Install & test
- APK ko phone pe download karke install karo (unknown sources allow
  karna padega settings mein)
- App khol ke video generate try karo

## Play Store pe daalne se pehle
- $25 one-time Google Play developer account fee lagegi
- App ko "release" build (signed) banana padega, debug build nahi
- Privacy policy page chahiye hoga (jaisa FileMagicPro pe already hai)
- Ye alag step hai, pehle APK test karke dekh lo sab kaam kar raha hai

## Cost control — bahut zaroori (free tier pe bhi)
Abhi jo `DAILY_FREE_LIMIT = 3` hai Worker mein, wahi tumhara real limit
control hai. Client-side (app) wali limit sirf UI ke liye hai, koi bhi
usko bypass kar sakta hai — asli protection Worker ke KV-based limit se
hi hoti hai.

Magic Hour ke free credits bhi limited hain (ek-baar wale + daily wale) —
agar traffic badhne lage, credits dashboard (magichour.ai) pe regularly
check karte raho. Jab free credits kam padne lagein, tabhi paid plan
($10-15/month se shuru) ya usage-based pricing consider karna — tab tak
free tier pe hi rehna best hai.

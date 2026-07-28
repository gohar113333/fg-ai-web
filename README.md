# FG AI — Web Chat (Vercel Deploy Guide)

Ye project 2 hisson me hai:
- `public/index.html` — chat UI (jo browser me chalti hai)
- `api/chat.js` — Vercel serverless function (jo OpenAI key ko secretly hold karta hai)

**Aapki OpenAI API key kabhi bhi `public/index.html` ya kisi bhi browser-visible
file me nahi jaati.** Wo sirf Vercel ke server-side environment variable me
rehti hai — kisi visitor ko nazar nahi aa sakti.

---

## Deploy karne ka tareeqa (Vercel — free)

### Option A: Website se (sabse asaan, no coding tools chahiye)
1. https://vercel.com par jaein aur free account banayein (GitHub se sign in kar sakte hain).
2. Is poore `fg-ai-web` folder ko ek GitHub repo me push karein
   (ya "Deploy" > "Upload" option se seedha zip/folder upload karein, agar available ho).
3. Vercel dashboard me apna project select karein →
   **Settings → Environment Variables** me jaake ye add karein:
   - Key: `OPENAI_API_KEY`
   - Value: `sk-...` (aapki asal OpenAI key — https://platform.openai.com/api-keys se milti hai)
4. **Deploy** button dabayein. Kuch second me aapki website live ho jayegi
   (jaise `https://fg-ai-web.vercel.app`).

### Option B: Terminal se (agar Node.js install hai)
```bash
npm install -g vercel
cd fg-ai-web
vercel login
vercel
```
Deploy hone ke baad ye command chalayein key set karne ke liye:
```bash
vercel env add OPENAI_API_KEY
```
(paste your key when prompted), phir:
```bash
vercel --prod
```

---

## Local test karna (apne computer par)
```bash
npm install -g vercel
cd fg-ai-web
vercel dev
```
Ye `http://localhost:3000` par site chalayega. Local `.env` file me bhi
`OPENAI_API_KEY=sk-...` daal sakte hain (ye file kabhi upload/commit na karein).

---

## Zaroori: apni API key kahin bhi is chat me ya code me na pasteN
Key **sirf Vercel ke Environment Variables** section me daalein. Isse
kabhi bhi kisi HTML/JS file me hardcode na karein — warna visitors
"View Source" se chura sakte hain.

## Model badalna ho
`api/chat.js` me `model: 'gpt-4o-mini'` line ko chahe jo OpenAI model
chahiye us se replace kar dein (e.g. `gpt-4o`, `gpt-4-turbo`).

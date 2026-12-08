# Birthday Surprise 🎁

Interactive birthday surprise page — dark room → light switch → balloons → cake (blow with mic or tap) → fireworks + song → gift letter → flip cards.
One `index.html`, works on every device.

## Customize (`index.html` → `CONFIG`)
- `name` — যাকে wish করবেন
- `from` — আপনার নাম
- `age`, `birthday` — optional
- `letter` — চিঠির লেখা
- `reasons` — flip card এর লেখা
- `photos` — optional ছবি (`assets/` এ রাখুন)
- `music` — খালি থাকলে built-in "Happy Birthday" টিউন বাজবে; চাইলে `assets/song.mp3`

> Mic দিয়ে মোমবাতি নেভানো শুধু https লিংকে কাজ করে (GitHub Pages ঠিক আছে)।

## Live on GitHub Pages
```bash
git init && git add . && git commit -m "Birthday surprise"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```
Repo → Settings → Pages → Branch `main` / `(root)` → Save.

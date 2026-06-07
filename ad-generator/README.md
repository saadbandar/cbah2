# مولّد الإعلانات — نشر المشروع

## الملفات المضمّنة
- `src/` — كود React/TypeScript
- `attached_assets/` — الصور والأصول المستخدمة
- `public/fonts/` — خطوط Cairo وInter
- `package.json` — التبعيات
- `vite.config.ts` — إعدادات البناء
- `vercel.json` — إعدادات Vercel للـ SPA routing

## النشر على Vercel (مجاني دائماً)

### الطريقة الأسهل — Vercel CLI
```bash
npm install -g vercel
vercel
```

### عبر GitHub
1. ارفع هذا المجلد كـ repository على GitHub
2. اذهب إلى [vercel.com](https://vercel.com) واربطه بالـ repo
3. الإعدادات تلقائية من `vercel.json`

## تشغيل محلي
```bash
npm install
npm run dev
```
ثم افتح `http://localhost:5173`

## بناء للإنتاج
```bash
npm run build
npm run preview
```

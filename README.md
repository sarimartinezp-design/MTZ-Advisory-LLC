 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/README.md b/README.md
new file mode 100644
index 0000000000000000000000000000000000000000..5228e47e8688cf3ca8cc444f4650923ec704122d
--- /dev/null
+++ b/README.md
@@ -0,0 +1,57 @@
+# MTZ Advisory, LLC Website
+
+Premium static website for **MTZ Advisory, LLC** built with **Next.js + Tailwind CSS** and designed for senior executives and private equity audiences.
+
+## Stack
+
+- Next.js 14 (App Router)
+- Tailwind CSS
+- Static export (`output: "export"`)
+
+## Local Development
+
+```bash
+npm install
+npm run dev
+```
+
+Open `http://localhost:3000`.
+
+## Production Build (Static Export)
+
+```bash
+npm run build
+```
+
+Static files are generated in `out/` and ready for deployment.
+
+## Deploy to Vercel
+
+1. Push this repository to GitHub.
+2. Import project in Vercel.
+3. Framework preset: **Next.js**.
+4. Build command: `npm run build`.
+5. Output directory: `out`.
+6. Deploy.
+
+## Content Editing
+
+All main site copy is stored in JSON files under `data/`:
+
+- `data/siteContent.json`
+- `data/services.json`
+- `data/experience.json`
+- `data/approach.json`
+
+Update these files to change content without modifying page components.
+
+## Contact Form
+
+The contact form posts to Formspree. Set your endpoint in:
+
+- `data/siteContent.json` → `contact.formspreeEndpoint`
+
+## Accessibility + SEO
+
+- Semantic headings, labels, contrast-focused palette, keyboard focus styles
+- Per-page SEO metadata, Open Graph tags, `robots.ts`, and `sitemap.ts`
 
EOF
)

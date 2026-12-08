# UM × ACCA Accelerate Portal

Static website for **Universiti Malaya (UM) Bachelor of Accounting (Accelerate)** students to download Accelerate Eligibility Letters, follow the ACCA registration guide, and submit their Accelerate details via Google Form.

## 1. Add Your PDFs to `letters/`

Place your 5 PDF files inside the `letters/` folder with these exact filenames:

- `letters/UM-Accelerate-2026-MX8.pdf` (Graduation: 31/12/2026, Code: `MX8`)
- `letters/UM-Accelerate-2027-MX9.pdf` (Graduation: 31/12/2027, Code: `MX9`)
- `letters/UM-Accelerate-2028-MX0.pdf` (Graduation: 31/12/2028, Code: `MX0`)
- `letters/UM-Accelerate-2029-MY2.pdf` (Graduation: 31/12/2029, Code: `MY2`)
- `letters/ACCA-Registration-Guide.pdf` (15-page ACCA Registration Guide)

## 2. Connect Your Google Form

1. Open your Google Form and click **Send** (top right).
2. Click the **`<>` (Embed HTML)** tab and copy the `src` URL (it looks like `https://docs.google.com/forms/d/e/.../viewform?embedded=true`).
3. Open `index.html`, find `#form-placeholder`, remove the placeholder `<div>`, and uncomment the `<iframe>` with your Google Form URL.

## 3. Publish to GitHub Pages (Free)

1. Create a new public repository on GitHub (for example: `acca-um-accelerate`).
2. Push this folder to GitHub:
   ```bash
   git add .
   git commit -m "Initial UM ACCA Accelerate portal"
   git branch -M main
   git remote add origin https://github.com/<YOUR-USERNAME>/acca-um-accelerate.git
   git push -u origin main
   ```
3. In your GitHub repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
5. Wait ~1 minute and your site will be live at `https://<YOUR-USERNAME>.github.io/acca-um-accelerate/`.

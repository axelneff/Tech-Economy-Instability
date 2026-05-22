# The Fragile Monolith

A long-form editorial on economic precarity, AI-driven workforce transformation, and the future of work.

**Author:** Axel Neff - Entrepreneur in Residence  
**Published:** May 2026

---

## About This Article

An investigation into the architecture of economic precarity - from the 650K+ tech layoffs of 2022-2025 to the emerging reality of AI agent management. Written from firsthand experience managing teams at Indeed and now leading AI agents at a venture studio.

### Sections
- The Layoff Tsunami (650K+ jobs lost)
- The 100x Engineer Myth
- The Hidden Cost of Compute
- Water, Power, and the Limits of Growth
- Generational Implications (Gen Alpha & Beta)
- The End of the Single Career
- Essential Skills for the Future
- A Gilded Despair

### Design
- Dark editorial aesthetic with aged gold accents
- Cinematic video backgrounds (hero + interlude)
- Parallax canyon diptych
- GSAP scroll-driven animations
- 16 hyperlinked references

---

## Deploy to GitHub Pages

### Option 1: User Site (`yourname.github.io`)

1. **Create a new repository** on GitHub named exactly:  
   `yourusername.github.io`  
   (Replace `yourusername` with your actual GitHub username)

2. **Clone it locally:**
   ```bash
   git clone https://github.com/yourusername/yourusername.github.io.git
   cd yourusername.github.io
   ```

3. **Copy these files** into the repo folder (everything at root level):
   ```
   index.html
   assets/
   images/
   videos/
   README.md
   ```

4. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Initial deploy: Tech Economy Instability article"
   git push origin main
   ```

5. **Wait 1-2 minutes**, then visit:  
   `https://yourusername.github.io`

### Option 2: Project Site (`yourname.github.io/Tech-Economy-Instability`)

1. Create a repo named exactly: `Tech-Economy-Instability`
2. Copy all files to the repo
3. Go to **Settings -> Pages** in your GitHub repo
4. Set **Source** to "Deploy from a branch" -> select `main` -> `/ (root)`
5. Your site will be at:  
   `https://yourusername.github.io/Tech-Economy-Instability`

---

## Custom Domain (Optional)

To use a custom domain (e.g., `axelneff.com`):

1. Add a file named `CNAME` to the repo root containing your domain:
   ```
   axelneff.com
   ```
2. Configure DNS with your provider (A records pointing to GitHub's IPs)
3. Enable HTTPS in GitHub Pages settings

---

## File Structure

```
.
├── index.html              # Main entry point
├── assets/
│   ├── index-*.js          # Bundled JavaScript
│   └── index-*.css         # Bundled CSS
├── images/
│   ├── canyon-left.jpg     # Diptych left panel
│   └── canyon-right.jpg    # Diptych right panel
├── videos/
│   ├── hero-building.mp4   # Hero background video
│   └── jellyfish-abyss.mp4 # Interlude video
└── README.md
```

---

## Tech Stack

- React 18 + TypeScript + Vite
- Tailwind CSS
- GSAP (scroll animations)
- Static export (no server required)

---

*Built for the web. Designed to provoke thought.*

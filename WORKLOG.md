# Work Log — Artist Presentation

## 2026-07-11 (evening)

### Restructured — Three Series
Reorganized entire presentation around three series:

| Series | Title | Slides |
|--------|-------|--------|
| **Series I** | 压缩的现代性 Compressed Modernity | Divider → Between Tree and Concrete → 洛桑展览 (placeholder) → 即将做的表演 ★ (placeholder) |
| **Series II** | 机器学习 × 建筑 ML × Architecture | Divider → Brutal Pix2pix → Brutal StreamDiffusion → 音画互动演出 (placeholder) |
| **Series III** | Live Coding Performance | Timeline + 9 YouTube videos |

### New Slide Types
- **Series Divider**: Large centered title with series number, Chinese + English subtitle, thematic description
- **Placeholder**: Dashed border image area, "即将更新" badge, HTML comment hints for filling in content
- **Highlighted Placeholder** (Slide 5): Purple accent border, "★ 本次分享重点" badge

### Total: 12 slides (0–11)

---

## 2026-07-11 (afternoon)

### Initial Build
- Created `index.html` — single-file slide presentation (7 slides)
- Dark brutalist aesthetic, purple (`#a855f7`) accent color
- Full-screen slide navigation: keyboard (`←` `→` `Space`), mouse wheel, touch swipe, dot nav
- Responsive layout (mobile + desktop)

### Content
| Slide | Type | Content |
|-------|------|---------|
| 1 | Hero | orangespy, tagline, links |
| 2 | About | Full artist bio — sound, vision, embodied interaction |
| 3 | Project | Between Tree and Concrete — SuperCollider sound installation |
| 4 | Project | Brutal Pix2pix — GAN brutalist building generation |
| 5 | Project | Brutal StreamDiffusion — real-time diffusion |
| 6 | Performances | Timeline 2023–2026 (15+ gigs) + 9 YouTube video embeds |
| 7 | End | Thank you / contact |

### Design Decisions
- **Accent color**: Purple `#a855f7` (switched from original orange)
- **Removed projects**: Capture the Moment, Familect Line (per request)
- **Video source**: YouTube IDs from `constants.tsx` → youtube-nocookie embeds
- **Images**: All from existing Vercel Blob storage (no new uploads)

### To Do
- [ ] Add project detail pages or modal overlays
- [ ] Consider adding audio samples for sound projects
- [ ] Add contact info / social links to end slide

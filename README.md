<p align="center">
  <img src="https://raw.githubusercontent.com/adirai30/adirai30/main/lighit.svg" alt="Aditya Rai profile banner" width="100%"/>
</p>
import numpy as np
from PIL import Image, ImageFilter, ImageEnhance

SRC = "/mnt/user-data/uploads/1797686812505_WhatsApp_Image_2026-12-19_at_6_56_42_PM.jpeg"
GW, GH = 300, 340
PX = 1.2
PX_X, PX_Y = 40, 150
MODE = __import__("sys").argv[1] if len(__import__("sys").argv) > 1 else "light"

# 1) head + shoulders crop
im = Image.open(SRC).convert("L").crop((150, 300, 1130, 1412)).resize((GW, GH), Image.LANCZOS)
a0 = np.asarray(im, dtype=np.float32)
# 2) percentile stretch + gamma lift (photo is underexposed)
lo, hi = np.percentile(a0, 1), np.percentile(a0, 99)
a0 = np.clip((a0 - lo) / max(hi - lo, 1), 0, 1)
a0 = (a0 ** 0.7) * 255
im2 = Image.fromarray(a0.astype(np.uint8))
im2 = ImageEnhance.Contrast(im2).enhance(1.3)
im2 = im2.filter(ImageFilter.UnsharpMask(radius=3, percent=140, threshold=0))

# 3) Floyd-Steinberg, serpentine -> ink = 1 where photo is dark
a = np.asarray(im2, dtype=np.float32).copy()
ink = np.zeros((GH, GW), dtype=bool)
for y in range(GH):
    ltr = (y % 2 == 0)
    xs = range(GW) if ltr else range(GW - 1, -1, -1)
    d = 1 if ltr else -1
    for x in xs:
        old = a[y, x]
        new = 255.0 if old > 127 else 0.0
        ink[y, x] = (new == 0)
        err = old - new
        if 0 <= x + d < GW: a[y, x + d] += err * 7 / 16
        if y + 1 < GH:
            if 0 <= x - d < GW: a[y + 1, x - d] += err * 3 / 16
            a[y + 1, x] += err * 5 / 16
            if 0 <= x + d < GW: a[y + 1, x + d] += err * 1 / 16
np.save("/home/claude/banner/ink.npy", ink)
print("ink fraction", round(ink.mean(), 3))

def ink_path(color):
    d = []
    for y in range(GH):
        x = 0
        while x < GW:
            if ink[y, x]:
                s = x
                while x < GW and ink[y, x]: x += 1
                d.append(f"M{PX_X + s*PX:.1f} {PX_Y + y*PX:.1f}h{(x-s)*PX:.1f}v{PX:.1f}h-{(x-s)*PX:.1f}z")
            else:
                x += 1
    return f'<path fill="{color}" shape-rendering="crispEdges" d="{"".join(d)}"/>'

THEMES = {
    "dark":  dict(bg="#0A101F", chrome="#22D3EE", portrait="#A78BFA", text="#E5E7EB", muted="#6B7280", ink="#A78BFA"),
    "light": dict(bg="#F8FAFC", chrome="#0891B2", portrait="#7C3AED", text="#0F172A", muted="#64748B", ink="#7C3AED"),
}
ACCENT = "#10B981"
CHAR = 8.2

def build(mode):
    t = THEMES[mode]
    L = []
    y = [170]
    def text(x, yy, s, size=14, fill=None, **kw):
        s = s.replace("&", "&amp;")
        extra = " ".join(f'{k.replace("_","-")}="{v}"' for k, v in kw.items())
        L.append(f'<text x="{x}" y="{yy}" font-family="monospace" font-size="{size}" fill="{fill or t["text"]}" {extra}>{s}</text>')
    def header(s):
        text(520, y[0], s, 13, t["chrome"], font_weight="bold"); y[0] += 23
    def row(label, value):
        lw, vw = len(label) * CHAR, len(value) * CHAR
        text(520, y[0], label, 14, t["muted"], textLength=f"{lw:.0f}", lengthAdjust="spacingAndGlyphs")
        start, end = 520 + lw + 10, 1140 - vw - 10
        n = int((end - start) / 8.4)
        text(f"{start:.0f}", y[0], "." * n, 14, t["muted"])
        text(1140, y[0], value, 14, t["text"], text_anchor="end", textLength=f"{vw:.0f}", lengthAdjust="spacingAndGlyphs")
        y[0] += 23
    header("SYSTEM.INFO")
    for l, v in [("Subject","Aditya Rai"),("Role","Aspiring DevOps & Cloud Engineer"),("Origin","South Delhi, India"),("Education","B.Com, University of Delhi"),("Status","Building + Learning + Shipping"),("ToolChain","Git · GitHub · Linux")]:
        row(l, v)
    y[0] += 8; header("// CORE")
    for l, v in [("Core.Lang","Python"),("Core.Frontend","TBD"),("Core.Backend","TBD"),("Core.Database","TBD"),("Core.Infra","AWS · Docker · Kubernetes")]:
        row(l, v)
    y[0] += 8; header("// GRID")
    for l, v in [("Grid.Mail","adityarai334110019@gmail.com"),("Grid.Portfolio","coming soon"),("Grid.LinkedIn","aditya-rai30--aws"),("Grid.GitHub","adirai30")]:
        row(l, v)

    head = f'''<svg xmlns="http://www.w3.org/2000/svg" width="1180" height="610" viewBox="0 0 1180 610">
<rect width="1180" height="610" rx="12" fill="{t['bg']}"/>
<rect width="1180" height="34" rx="12" fill="{t['chrome']}" fill-opacity="0.15"/>
<circle cx="22" cy="17" r="6" fill="#EF4444"/><circle cx="42" cy="17" r="6" fill="#F59E0B"/><circle cx="62" cy="17" r="6" fill="#10B981"/>
<text x="590" y="22" font-family="monospace" font-size="13" fill="{t['muted']}" text-anchor="middle">profile.sh --live</text>
<text x="40" y="132" font-family="monospace" font-size="12" fill="{t['chrome']}" font-weight="bold">VISUAL.MAP</text>
<rect x="{PX_X-6}" y="{PX_Y-6}" width="{GW*PX+12}" height="{GH*PX+12}" fill="none" stroke="{t['chrome']}" stroke-opacity="0.4"/>
<circle cx="1110" cy="50" r="5" fill="#EF4444"/>
<text x="1122" y="54" font-family="monospace" font-size="12" fill="#EF4444" font-weight="bold">LIVE</text>
<rect x="520" y="48" width="230" height="30" rx="15" fill="{ACCENT}"/>
<text x="625" y="68" font-family="monospace" font-size="14" fill="#0A101F" font-weight="bold" text-anchor="middle">@adirai30</text>
'''
    return head + ink_path(t["ink"]) + "\n" + "\n".join(L) + "\n</svg>"

for m in THEMES:
    open(f"/home/claude/banner/{m}.svg", "w").write(build(m))
import cairosvg
cairosvg.svg2png(url="/home/claude/banner/light.svg", write_to="/home/claude/banner/preview_light.png")
cairosvg.svg2png(url="/home/claude/banner/dark.svg", write_to="/home/claude/banner/preview_dark.png")
print("rendered")

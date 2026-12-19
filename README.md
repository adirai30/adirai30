<p align="center">
  <img src="https://raw.githubusercontent.com/adirai30/adirai30/main/lighit.svg" alt="Aditya Rai profile banner" width="100%"/>
</p>
import numpy as np, cairosvg
ink = np.load("/home/claude/banner/ink.npy")
GH, GW = ink.shape
PX = 1.2; OX, OY = 40, 150
EMAIL = "adityarai334110019@gmail.com"

def ink_path():
    d = []
    for y in range(GH):
        x = 0
        while x < GW:
            if ink[y, x]:
                s = x
                while x < GW and ink[y, x]: x += 1
                d.append(f"M{OX+s*PX:.1f} {OY+y*PX:.1f}h{(x-s)*PX:.1f}v{PX:.1f}h-{(x-s)*PX:.1f}z")
            else: x += 1
    return "".join(d)

FX0, FY0, FW, FH = OX-8, OY-8, GW*PX+16, GH*PX+16
rows = [
  ("Subject","Aditya Rai"),("Role","Aspiring DevOps &amp; Cloud Engineer"),("Origin","South Delhi, India"),
 ("Education","B.Com, University of Delhi"),("Status","Building + Learning + Shipping"),("ToolChain","Git · GitHub · Linux"),
 ("gap",""),("hdr","// CORE"),
 ("Core.Lang","Python"),("Core.Frontend","TBD"),("Core.Backend","TBD"),("Core.Database","TBD"),("Core.Infra","AWS · Docker · Kubernetes"),
 ("gap",""),("hdr","// GRID"),
 ("Grid.Mail",EMAIL),("Grid.Portfolio","coming soon"),("Grid.LinkedIn","aditya-rai30--aws"),("Grid.GitHub","adirai30"),
]
CH = 8.2
def panel():
    out=[]; y=112; idx=0
    for k,v in rows:
        if k=="gap": y+=8; continue
        if k=="hdr":
            out.append(f'<text x="520" y="{y}" font-size="13" fill="#0891B2" font-weight="bold" letter-spacing="1.5">{v}</text>')
            y+=23; continue
        lw=len(k)*CH; vw=len(v)*CH
        out.append(f'<text x="520" y="{y}" font-size="14" fill="#64748B" textLength="{lw:.0f}" lengthAdjust="spacingAndGlyphs">{k}</text>')
        s=520+lw+10; e=1140-vw-10; n=int((e-s)/8.4)
        out.append(f'<text x="{s:.0f}" y="{y}" font-size="14" fill="#94A3B8">{"."*n}</text>')
        out.append(f'<text x="1140" y="{y}" font-size="14" fill="#0F172A" text-anchor="end" textLength="{vw:.0f}" lengthAdjust="spacingAndGlyphs">{v}</text>')
        y+=23; idx+=1
    grouped=[]
    for n,item in enumerate(out):
        d = 0.3 + 0.07*n
        grouped.append(f'<g opacity="0"><animate attributeName="opacity" from="0" to="1" dur="0.4s" begin="{d:.2f}s" fill="freeze"/>{item}</g>')
    return "".join(grouped)

svg = f'''<svg xmlns="http://www.w3.org/2000/svg" width="1180" height="610" viewBox="0 0 1180 610" font-family="ui-monospace,SFMono-Regular,Menlo,Consolas,'Liberation Mono',monospace" role="img" aria-label="Aditya Rai — profile.sh --live">
<defs>
<linearGradient id="accent" x1="0" y1="0" x2="1" y2="0">
 <stop offset="0" stop-color="#2563EB"><animate attributeName="stop-color" values="#2563EB;#06B6D4;#10B981;#2563EB" dur="10s" repeatCount="indefinite"/></stop>
 <stop offset="0.5" stop-color="#06B6D4"><animate attributeName="stop-color" values="#06B6D4;#10B981;#2563EB;#06B6D4" dur="10s" repeatCount="indefinite"/></stop>
 <stop offset="1" stop-color="#10B981"><animate attributeName="stop-color" values="#10B981;#2563EB;#06B6D4;#10B981" dur="10s" repeatCount="indefinite"/></stop>
</linearGradient>
<linearGradient id="portrait" x1="0" y1="0" x2="0" y2="{GH*PX:.0f}" gradientUnits="userSpaceOnUse">
 <stop offset="0" stop-color="#1D4ED8"/><stop offset="0.45" stop-color="#7C3AED"/><stop offset="1" stop-color="#0891B2"/>
 <animateTransform attributeName="gradientTransform" type="translate" values="0 -120; 0 120; 0 -120" dur="9s" repeatCount="indefinite"/>
</linearGradient>
<linearGradient id="panelGrad" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#F8FAFC"/><stop offset="1" stop-color="#EEF2F7"/></linearGradient>
</defs>
<rect x="1" y="1" width="1178" height="608" rx="14" fill="url(#panelGrad)" stroke="url(#accent)" stroke-width="2"/>
<path d="M1 34 V15 Q1 1 15 1 H1165 Q1179 1 1179 15 V34 Z" fill="#F1F5F9"/>
<line x1="1" y1="34.5" x2="1179" y2="34.5" stroke="#E2E8F0"/>
<circle cx="22" cy="17" r="6" fill="#ff5f56"/><circle cx="42" cy="17" r="6" fill="#ffbd2e"/><circle cx="62" cy="17" r="6" fill="#27c93f"/>
<text x="590" y="21" font-size="13" fill="#475569" text-anchor="middle">{EMAIL} - % ./profile.sh --live</text>
<text x="40" y="74" font-size="11" fill="#94A3B8" letter-spacing="3">VISUAL.MAP</text>
<g stroke="#06B6D4" stroke-width="1.2" fill="none" opacity="0.7">
 <rect x="{FX0}" y="{FY0}" width="{FW:.0f}" height="{FH:.0f}" rx="6"/>
</g>
<g stroke="#06B6D4" stroke-width="2.5">
 <path d="M{FX0} {FY0+12} V{FY0} H{FX0+12}"/><path d="M{FX0+FW-12:.0f} {FY0} H{FX0+FW:.0f} V{FY0+12}"/>
 <path d="M{FX0} {FY0+FH-12:.0f} V{FY0+FH:.0f} H{FX0+12}"/><path d="M{FX0+FW-12:.0f} {FY0+FH:.0f} H{FX0+FW:.0f} V{FY0+FH-12:.0f}"/>
</g>
<g opacity="0"><animate attributeName="opacity" from="0" to="1" dur="1.2s" begin="0.2s" fill="freeze"/><path fill="url(#portrait)" shape-rendering="crispEdges" d="{ink_path()}"/></g>
<text x="520" y="78" font-size="13" fill="#0891B2" letter-spacing="1.5" font-weight="bold">SYSTEM.INFO</text>
<line x1="640" y1="74" x2="1060" y2="74" stroke="#CBD5E1"/>
<circle cx="1112" cy="70" r="5" fill="#DC2626"><animate attributeName="opacity" values="1;0.3;1" dur="1.6s" repeatCount="indefinite"/></circle>
<text x="1122" y="74" font-size="12" fill="#DC2626" font-weight="bold">LIVE</text>
{panel()}
</svg>'''
open("/home/claude/banner/light_v2.svg","w").write(svg)
cairosvg.svg2png(bytestring=svg.encode(), write_to="/home/claude/banner/light_v2.png")
print("size KB", round(len(svg)/1024))

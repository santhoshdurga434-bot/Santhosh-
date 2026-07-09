from zipfile import ZipFile
from pathlib import Path

base=Path('/mnt/data/durga_santhosh_mobile_services')
base.mkdir(exist_ok=True)
index="""<!DOCTYPE html><html><head><meta charset="utf-8"><title>Durga Santhosh Mobile Services</title></head>
<body><h1>Durga Santhosh Mobile Services</h1>
<p><strong>Independent Mobile Retailer (Not an official Jio website)</strong></p>
<ul>
<li><a href="phone.html">Bharat Phone - ₹999</a></li>
<li><a href="sim.html">5G SIM Service</a></li>
<li><a href="replacement.html">SIM Replacement</a></li>
<li><a href="mnp.html">MNP Service</a></li>
<li><a href="airfiber.html">AirFiber Service</a></li>
</ul>
<p>All Mobile Recharges Available</p>
<p>Contact: 9032034966</p>
</body></html>"""
(base/"index.html").write_text(index,encoding="utf-8")
for name,title in [("phone","Bharat Phone"),("sim","5G SIM"),("replacement","SIM Replacement"),("mnp","MNP"),("airfiber","AirFiber")]:
    (base/f"{name}.html").write_text(f"<html><body><h2>{title}</h2><p>Sample details page.</p><a href='index.html'>Home</a></body></html>",encoding="utf-8")
zip_path="/mnt/data/Durga_Santhosh_Mobile_Services_Sample.zip"
with ZipFile(zip_path,"w") as z:
    for f in base.iterdir():
        z.write(f,f.name)
print(zip_path)


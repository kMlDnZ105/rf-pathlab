# RF-PathLab

Browser-based RF line-of-sight, Fresnel zone, diffraction and link budget simulator.
Tarayıcıda çalışan görüş hattı, Fresnel, kırınım ve link bütçesi simülatörü.

## Kullanım / Usage
Open the page and drop a `.kml` (two points), `.csv` (`km,elev_m`, dot decimals) or a terrain profile `.png`.

## What it calculates / Ne hesaplıyor
- Free-space path loss, 1st Fresnel zone, Earth curvature (k = 4/3)
- Diffraction: Epstein-Peterson (used in the link budget), Bullington (ITU-R P.526 structure, shown for comparison)

## Limitations / Sınırlar
- **Results are estimates.** They have not been validated against field measurements. / **Sonuçlar tahmindir**, saha ölçümüyle doğrulanmamıştır.
- Elevation: Copernicus DEM ~90 m via Open-Meteo (free tier is for non-commercial use). Buildings and trees are not included.
- No ground reflection, rain, interference or antenna pattern modelling.
- PNG reading is experimental: check the values it reads.
- Follow your local frequency and power rules. / Yerel frekans ve güç sınırlarına uymak kullanıcının sorumluluğundadır.

## Libraries
Tailwind CSS, Tesseract.js (loaded from CDN). Map elevation data: Open-Meteo, Copernicus DEM.

## License
MIT

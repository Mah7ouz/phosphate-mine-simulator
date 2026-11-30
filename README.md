# محاكي منجم فوسفات | Phosphate Mine Simulator

محاكاة ثلاثية الأبعاد لمنجم فوسفات مفتوح، تشتغل في المتصفح من ملف HTML واحد، بدون تثبيت وبدون سيرفر.
المشهد توضيحي ومسرّع. الموقع والترتيب والأرقام بيانات افتراضية، مش قياسات حقيقية.

A single-file, in-browser 3D simulation of an open-pit phosphate mine, built for teaching. The scene is illustrative. Layout and numbers are virtual data, not real measurements.

**Live demo:** https://phosphate-mine.surge.sh/
**Author:** Mohamed Mahfouz (mining geologist), https://mah7ouz.github.io/mahfouz-geo/

![loading screen](docs/loading-screen.png)

![mine overview](docs/mine-overview.png)

## What is in it
- Pit with benches, ramps, and the stratigraphic column (virtual data) shown on tap.
- Haul trucks, excavators, drill rigs, a blast cycle, ore and waste routes, crusher and plant, camp.
- Day and night. At night the exploration drill stops and its lights go off; lighting is on the rim, at the plant, on the camp poles, and along the roads.
- A surveyor on the rim with a Total Station.
- Orbit, fly, and walk modes. Works on phones.

## Run it
Open `index.html` in a browser. That is all. To serve it locally: `python3 -m http.server` and open http://localhost:8000.

## Files
- `index.html`: the whole simulator (three.js is inlined).
- `LESSON.md`: how it was built and what we learned (Arabic).
- `docs/`: screenshots.

## License and credits
- Code: MIT (see `LICENSE`).
- three.js (inlined): MIT, Copyright 2010-2021 three.js authors.
- Textures inside the file are small derived ground, rock and sky patches made by the author. The logo is the author's own design.
- No third-party models, photos, or logos are used.
- The repository contains no original site photos or videos.

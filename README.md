# AKSK dhe rrjeti i CSIRT-eve

Hartë interaktive e strukturës së Autoritetit Kombëtar për Sigurinë Kibernetike dhe e rrjetit të CSIRT-eve, sipas Ligjit 25/2024 "Për sigurinë kibernetike", i ndryshuar me Ligjin 147/2026, datë 10.12.2026.

## Çfarë përmban

- **Struktura:** Drejtori i Përgjithshëm, 9 drejtoritë dhe sektorët e tyre, të lidhura me nenet e ligjit dhe aktet zbatuese (VKM dhe urdhra).
- **Rrjeti CSIRT:** 10 CSIRT sektoriale sipas organigramës së AKSK, një për çdo sektor të Drejtorisë së Koordinimit Sektorial; të 10 varen nga kjo drejtori. 7 funksionojnë pranë Autoritetit; Transporti dhe Uji funksionojnë fizikisht pranë Ministrisë së Transportit dhe Energjisë; Arsimi pranë Ministrisë së Arsimit. Ministritë janë vetëm vendndodhja. CSIRT-i qeveritar funksionon pranë AKSHI (projekt-VKM, pika 3). 7 sektorë të projekt-VKM që nuk kanë sektor në organigramë shfaqen veçmas, si "pa CSIRT të caktuar" (pika 6). Në hartë është edhe grupi i bashkëpunimit për inteligjencën kibernetike (neni 33/1).
- **Incidenti dhe Kriza:** rrjedha e raportimit dhe e përshkallëzimit, hap pas hapi.
- **Playbooks:** 12 playbook-ët e Urdhrit 458, datë 18.12.2024, sipas 11 fazave dhe 3 roleve.
- **Harta ligjore:** neni, akti zbatues, drejtoria përgjegjëse dhe statusi, përfshirë aktet e reja që kërkon neni 20 i Ligjit 147/2026.
- **Kundërvajtjet dhe gjobat:** neni 44 dhe neni 45.1, fjalë për fjalë.
- **Detyrat:** çdo strukturë ka skedën "Detyrat", me detyrat fjalë për fjalë nga ligji, nga VKM 783/2024 dhe nga projekt-VKM. VKM 783/2024 nuk i ndan detyrat sipas drejtorive; këtë e bën rregullorja e brendshme, që miratohet nga Kryeministri (pika III.10). Prandaj ndarja sipas drejtorive është propozim.

## Burimet

- Ligji 25/2024, teksti i përditësuar me Ligjin 147/2026 (ndryshimet u krahasuan me tekstin zyrtar të Ligjit 147/2026).
- VKM nr. 783, datë 18.12.2024, "Për organizimin dhe funksionimin e Autoritetit Kombëtar për Sigurinë Kibernetike" (teksti nga qti.al).
- Projekt-VKM "Për mënyrën e ngritjes së ekipeve të përgjigjes ndaj incidenteve të sigurisë kibernetike në nivel sektorial" dhe relacioni i tij. **Është ende projektakt.**

Tekstet ligjore në aplikacion janë fjalë për fjalë; `[…]` shënon pjesë të lëna jashtë. Në projekt-VKM janë korrigjuar vetëm gabimet e shtypit: "Autritetit", "pranë pranë", "qe" (që), "numrin operatorëve" (numrin e operatorëve) dhe "përpunimin dhe shpërndarja e kimikateve" (përpunimit dhe shpërndarjes së kimikateve). Referenca e gabuar "ligjin nr.24/2025" në pikat 2 dhe 4 nuk citohet.

## Versionet

- `v1.0-para-ligjit-147`: versioni para ndryshimeve të Ligjit 147/2026 dhe projekt-VKM.
- `v2.0-ligji-147`: përditësimi i parë, me 15 CSIRT pranë Autoritetit sipas shkronjave të projekt-VKM.
- `v2.1-10-csirt`: 10 CSIRT sipas organigramës së AKSK.
- `v2.2-detyrat`: skeda "Detyrat" për çdo strukturë.
- `v2.3-ministrite-vendndodhje`: të 10 CSIRT-et varen nga Koordinimi Sektorial; ministritë janë vetëm vendndodhja.
- `v2.4-koka-institucionale`: versioni aktual. Koka e re institucionale ka statusin e burimeve, kartat e numrave dhe filtrat e shpejtë në rresht më vete.
- Dega `ligji-147-2026` mban versionet e reja; `main` mbetet si më parë.

Për t'u kthyer te versioni i mëparshëm:

```bash
git switch main
```

ose, për të parë vetëm versionin e etiketuar:

```bash
git checkout v1.0-para-ligjit-147
```

## Si ta hapni

Faqja ngarkon `playbooks.json`, prandaj duhet hapur përmes një serveri dhe jo duke klikuar dy herë skedarin:

```bash
python3 -m http.server 8000
```

Pastaj hapni http://localhost:8000 në shfletues.

## Skedarët

- `index.html`: aplikacioni.
- `playbooks.json`: teksti i strukturuar i Aneksit 3 të Urdhrit 458.

Material i brendshëm pune. Lidhja e drejtorive me nenet e ligjit është propozim dhe duhet konfirmuar me rregulloren e brendshme të AKSK.

# AKSK dhe rrjeti i CSIRT-eve

Hartë interaktive e strukturës së Autoritetit Kombëtar për Sigurinë Kibernetike dhe e rrjetit të CSIRT-eve, sipas Ligjit 25/2024 "Për sigurinë kibernetike", i ndryshuar me Ligjin 147/2026, datë 10.12.2026.

## Çfarë përmban

- **Struktura:** Drejtori i Përgjithshëm, 9 drejtoritë dhe sektorët e tyre, të lidhura me nenet e ligjit dhe aktet zbatuese (VKM dhe urdhra).
- **Rrjeti CSIRT:** CSIRT-et sektoriale sipas projekt-VKM për ngritjen e tyre: 15 pranë Autoritetit, 4 pranë ministrive përgjegjëse dhe CSIRT-i qeveritar pranë AKSHI, me operatorët poshtë tyre. Grupi i bashkëpunimit për inteligjencën kibernetike (neni 33/1).
- **Incidenti dhe Kriza:** rrjedha e raportimit dhe e përshkallëzimit, hap pas hapi.
- **Playbooks:** 12 playbook-ët e Urdhrit 458, datë 18.12.2024, sipas 11 fazave dhe 3 roleve.
- **Harta ligjore:** neni, akti zbatues, drejtoria përgjegjëse dhe statusi, përfshirë aktet e reja që kërkon neni 20 i Ligjit 147/2026.
- **Kundërvajtjet dhe gjobat:** neni 44 dhe neni 45.1, fjalë për fjalë.

## Burimet

- Ligji 25/2024, teksti i përditësuar me Ligjin 147/2026 (ndryshimet u krahasuan me tekstin zyrtar të Ligjit 147/2026).
- Projekt-VKM "Për mënyrën e ngritjes së ekipeve të përgjigjes ndaj incidenteve të sigurisë kibernetike në nivel sektorial" dhe relacioni i tij. **Është ende projektakt.**

Tekstet ligjore në aplikacion janë fjalë për fjalë; `[…]` shënon pjesë të lëna jashtë. Në projekt-VKM janë korrigjuar vetëm gabimet e shtypit: "Autritetit", "pranë pranë", "qe" (që), "numrin operatorëve" (numrin e operatorëve) dhe "përpunimin dhe shpërndarja e kimikateve" (përpunimit dhe shpërndarjes së kimikateve). Referenca e gabuar "ligjin nr.24/2025" në pikat 2 dhe 4 nuk citohet.

## Versionet

- `v1.0-para-ligjit-147`: versioni para ndryshimeve të Ligjit 147/2026 dhe projekt-VKM.
- Dega `ligji-147-2026`: versioni i përditësuar.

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

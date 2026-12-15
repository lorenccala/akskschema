# AKSK dhe rrjeti i CSIRT-eve

Hartë interaktive e strukturës së Autoritetit Kombëtar për Sigurinë Kibernetike dhe e rrjetit të CSIRT-eve, sipas Ligjit 25/2024 "Për sigurinë kibernetike".

## Çfarë përmban

- **Struktura:** Drejtori i Përgjithshëm, 9 drejtoritë dhe sektorët e tyre, të lidhura me nenet e ligjit dhe aktet zbatuese (VKM dhe urdhra).
- **Rrjeti CSIRT:** CSIRT-et sektoriale të koordinuara nga Drejtoria e Koordinimit Sektorial dhe ato pranë institucioneve të linjës, me operatorët poshtë tyre.
- **Incidenti dhe Kriza:** rrjedha e raportimit dhe e përshkallëzimit, hap pas hapi.
- **Playbooks:** 12 playbook-ët e Urdhrit 458, datë 18.12.2024, sipas 11 fazave dhe 3 roleve.
- **Harta ligjore:** neni, akti zbatues dhe drejtoria përgjegjëse.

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

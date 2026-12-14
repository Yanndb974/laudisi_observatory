# Observatoire Laudisi

Laudisi watches French rolling news. It records, transcribes and analyses the French
news channels around the clock — BFMTV, CNews, franceinfo and LCI nationally, seventeen
regional channels (10 BFM local stations and 7 France 3 stations), and four more for
comparison (France 2, France 24, BFM Business, LCP – Public Sénat) — and puts the spoken
word, who is speaking, and the text on screen onto one shared timeline.

The idea is to look at continuous news as it actually goes out, minute by minute, rather
than through the summaries and transcripts that come afterwards. So far it has been useful
for three questions: how much of the agenda the channels share, where they diverge once the
topic is held constant, and how the day is structured hour by hour.

Recording started in March 2026. The national channels can be compared with one another
from 1 October 2026, when they were first all recorded and processed the same way.

## How it fits together

```mermaid
flowchart TD
    N["4 national channels<br/>BFMTV · CNews · franceinfo · LCI"] --> CAP
    RG["17 regional channels<br/>BFM · France 3"] --> CAP
    CP["4 comparison channels<br/>France 2 · France 24 · BFM Business · LCP"] --> CAP

    CAP["Recording, 24/7"] --> A["Sound"]
    CAP --> K["Images, every 5 to 10 s"]

    A --> R["Transcription<br/>+ who speaks when"]
    A --> V["Voice register<br/>+ voice gender"]
    A --> FP["Ads, jingles, reruns,<br/>programmes shared between channels"]
    K --> O["On-screen text<br/>banners and captions"]
    K --> X[Faces]
    R --> E["People, places,<br/>organisations named"]

    R --> DB
    V --> DB
    FP --> DB
    O --> DB
    X --> DB
    E --> DB

    DB["One timeline per channel<br/>speech · speakers · banners · ads · faces"]

    DB --> T["Topics, angles<br/>and tone"]
    DB --> M["Speaking time, gender,<br/>agenda shared across channels"]
    DB --> Q["Research exports<br/>+ quality checks"]

    style N stroke-width:2px
    style RG stroke:#666,stroke-width:2px,stroke-dasharray:5 5
    style CP stroke:#999,stroke-dasharray:3 3
    style X stroke:#b5651d,stroke-width:2px,stroke-dasharray:5 5
    style DB fill:#f1ede6
```

Faces and voice prints are held in the database but stay out of anything published.

## What's here

Just this description and the diagram. The code, the models and the recordings aren't in
this repository.

## Talks

- 10 December 2026 — Semaine Data-SHS 2026, ENS Paris-Saclay.
- 3 December 2026 — AI & NLP Workshop, ACSS-PSL Institute (online).
- 30 November 2026 — Study day on measuring gender diversity in media content, Grenoble:
  « Montrées plus qu'entendues ? », on the gap between being seen on screen and being given
  the floor.
- 9 September 2026 — Computational Humanities Research Group seminar, King's College London
  (online), where it was presented for the first time.

## Get in touch

If you work on something adjacent, or you're curious about the data, I'd be glad to hear
from you.

## Citing it

Metadata is in [`CITATION.cff`](CITATION.cff). In short:

> de Boisvilliers, Y. (2026). *Observatoire Laudisi: a continuous multimodal observatory of
> French rolling-news television.* https://github.com/Yanndb974/laudisi_observatory

---

## En bref

Laudisi enregistre, transcrit et analyse en continu l'information en continu en France :
BFMTV, CNews, franceinfo et LCI au niveau national, dix-sept chaînes régionales (10
antennes BFM locales et 7 antennes France 3) et quatre chaînes de comparaison (France 2,
France 24, BFM Business, LCP – Public Sénat). La parole, les locuteurs et les textes
affichés à l'écran sont replacés sur une même ligne de temps, de façon à observer
l'information telle qu'elle est diffusée. Les enregistrements ont commencé en mars 2026 ;
les chaînes nationales se comparent entre elles à partir du 1er octobre 2026.

Ce dépôt ne contient que cette présentation et le schéma ; ni le code, ni les modèles, ni
les enregistrements n'y figurent.

© 2026 Yann de Boisvilliers — voir [`LICENSE`](LICENSE).

---

## Contact

[✉️ yann.deboisvilliers@psl.eu](mailto:yann.deboisvilliers@psl.eu)

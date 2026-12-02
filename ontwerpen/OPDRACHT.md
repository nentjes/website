# Ontwerpopdracht — 5 richtingen voor www.nentjes.nl

> Dezelfde opdracht voor **Codex** én **Antigravity/Google**. Doel: elk **5 duidelijk
> verschillende ontwerprichtingen (look & feel)** voor de homepage. **Dezelfde inhoud en
> structuur in alle ontwerpen** — alléén de visuele stijl verschilt. Daarna kiezen Roel en
> Claude samen één richting (of combinatie) om uit te bouwen.

## Merk (vast fundament, niet wijzigen)

- **Eén merk: Roel Nentjes** (gezicht/vertrouwenspersoon). **NIMCO** (Nentjes Interim
  Management en Consultancy) is het bedrijf eronder — subtiel in de footer, niet als tweede
  merk vooraan.
- **Kernzin (hero):** *Ik maak complexe werelden zichtbaar op één plaat — en zeg wat er niet
  op de tekening staat.*
- **Subzin:** *Structuurdenker, vragensteller en maker. Van een helder ICT-landschap tot AI
  en VR waar je zelf in kunt stappen.*
- **Positionering:** architect-first. De architectuurplaat (hele ICT-landschap op één A0) is
  de held, plus de "rode olifant": wat niet op de tekening staat maar wél speelt. Daarnaast
  interim ICT-manager en maker van eigen producten.
- **Toon:** eerlijk, menselijk, **scherp én warm**. Geen gladde sales. De site mag een
  **filter** zijn: meelopers haken af, de juiste mensen voelen zich herkend.
- **Vorm:** klein, overzichtelijk, **áfmaakbaar**. Eén helder verhaal, geen corporate ballast.

## Vaste structuur (identiek in alle 5)

1. **Hero** — kernzin + subzin + één primaire CTA ("Vraag een architectuurplaat aan" /
   "Neem contact op").
2. **Wat ik doe — 3 blokken:**
   - **a. Overzicht & Architectuur** — hele ICT-landschap op één plaat + het eerlijke gesprek
     (de olifant).
   - **b. AI & VR beleven** — StepIntoYourDrawing (stap je eigen (kinder)tekening in via VR;
     gebruik bestaand promotiemateriaal van kindertekening.com); AI-presentaties/demo's voor
     scholen, clubs en organisaties.
   - **c. Wat ik zelf bouw** (portfolio maker-powered-by-AI):
     - **2Route** — praktische, werkende website (`https://2route.nl/nl/`).
     - **Autestme** — eigen crypto-altcoin **AUTEST** + smart contracts waarmee AI-agents de
       coin kunnen verdienen. Bewust nerd-project — techniek tonen, bewijst durf en diepgang.
     - **Computable Innovatieprijs-agent** — werkt vanaf de factuur terug naar het contract en
       checkt of alle documentatie op orde is. De clou: vanaf contracten weet je nooit of je
       álles hebt (je kent alleen wat je hébt); vanaf de factuur wéét je het wél.
3. **De plaat in actie** — IST → SOLL (de twee TRM-platen) als bewijs: van rood/oranje
   landschap naar groen doellandschap.
4. **Wie is Roel** — prominent, kort, menselijk, ontwapenend. Structuurdenker en maker,
   voorkantmens, geduld + directheid.
5. **Contact** — laagdrempelig, geen harde sales.
6. **Footer** — onderdeel van NIMCO · NL/EN-schakelaar.

## Assets

De platen staan in de repo onder `public/architectuur/` (zie `public/architectuur/README.md`).
Pad vanaf de site-root: `/architectuur/<bestand>`.

- **TRM-platen** IST + SOLL, geanonimiseerd, publiceerbaar:
  `public/architectuur/trm-ist.webp` (rood/oranje, huidig) en
  `public/architectuur/trm-soll.webp` (groen, doel). Toon ze als reis IST → SOLL.
- **VVT-architectuurplaat** (voorbeeld, geanonimiseerd):
  `public/architectuur/architectuurplaat-vvt.webp`.
- **StepIntoYourDrawing / kindertekening.com** — bestaand promotiemateriaal.
- **2Route** — bestaande praktische website.
- **Promovideo** (bestaand).
- ⚠️ **Portret van Roel:** nog géén foto beschikbaar. Reserveer een **prominente plek +
  fotokader** voor "Wie is Roel" (en evt. foto-met-Roel in werkplaats/VR); vul tijdelijk met
  een **placeholder**. **Géén AI-gegenereerd gezicht.** Roel staat wél centraal op de site;
  foto's volgen later.

## Technische kaders

- Stack: vinext (Next.js op Vite) → Cloudflare Worker, repo `nentjes/website`, branch
  `nentjes-v2-preview`. Voor de ontwerpfase mogen het losse mockups zijn.
- Tweetalig **NL/EN**, **mobiel-first**, snel en toegankelijk.

## Oplevering (per tool, Codex én Antigravity apart)

- **5 verschillende look & feel-richtingen**; zelfde inhoud, andere stijl.
- Elk als **zelfstandige werkende `index.html`** (1 pagina, self-contained) óf **scherpe
  paginabrede afbeelding** (desktop + mobiel).
- **Varieer bewust** op: kleur (licht/donker/werkplaatsgroen/antraciet/papier-warm),
  typografie (serif vs. strakke sans), beeldgebruik (foto-/plaat-zwaar/minimaal), sfeer
  (technisch-architect/warm-menselijk/speels AI-VR).
- **Per ontwerp één zin:** waarom deze richting bij Roel past.
- **Lever in je eigen map:** Codex → `ontwerpen/codex/ontwerp-1..5/`, Antigravity →
  `ontwerpen/antigravity/ontwerp-1..5/`. **Niet in `page.tsx`** — zo overschrijven jullie
  elkaar niet, en kan Claude de 10 ontwerpen straks naast elkaar leggen.

## Deze fase: alleen ontwerpen

- **Geen www-flip, geen deploy.** De live site blijft ongemoeid.
- Dit is puur de ontwerpfase. Pas ná de keuze bouwen we één richting uit op de branch.

## Beoordelingscriteria (Claude kiest mee)

1. Voelt het **scherp én warm**, en **architect-first**?
2. Is de **plaat/olifant** de held, niet een los plaatje?
3. Voelt het **klein en afmaakbaar**, geen corporate ballast?
4. Werkt het als **filter** (juiste mensen herkennen zich)?
5. **Mobiel** sterk, NL/EN netjes?

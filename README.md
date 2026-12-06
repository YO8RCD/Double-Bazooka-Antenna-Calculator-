# Calculator Antenă Double Bazooka

Calculator web interactiv pentru dimensionarea antenei dipol **Double Bazooka**, realizat de **YO8RCD**. Aplicația este gândită în principal pentru benzile de unde scurte (**160m – 10m**), dar permite introducerea oricărei frecvențe personalizate (inclusiv valori mai mari, în VHF/UHF) și a factorului de viteză (**VF**) al cablului coaxial folosit.

## Funcționalități

* **Selecție rapidă pe benzi HF:** presetări pentru 160m, 80m, 60m, 40m, 30m WARC, 20m, 17m WARC, 15m, 12m WARC și 10m, plus mod de frecvență personalizată.
* **Cablu coaxial și factor de viteză (VF):** opțiuni uzuale (`RG-58 / RG-213 / RG-8`, `RG-8X / Mini-8`, `RG-6 / H-155 / Belden 9913`, `LMR-240 / LMR-400`, `RG-6 Tri-Shield / Spumă gaz`) și introducere manuală a `VF`-ului.
* **Calcul automat al dimensiunilor:**
  * Lungimea tronsonului coaxial (`L1` pe braț)
  * Lungimea extensiei de sârmă de la capăt (`L2` pe braț)
  * Lungimea totală a unui braț (`L1 + L2`)
  * Lungimea totală a antenei (cap la cap) și necesarul total de cablu coaxial (`2 × L1`)
* **Schemă SVG dinamică:** actualizează automat cotele `L1` și `L2` în diagramă și evidențiază conexiunile de alimentare și scurtcircuitele de la capetele tronsoanelor coaxiale.

## Cum folosești fișierul

1. Descarcă sau copiază fișierul `index.html` din acest repository.
2. Deschide `index.html` direct în orice browser web modern sau publică repository-ul prin **GitHub Pages** (`Settings` → `Pages` → alege ramura `main` și folderul `/ (root)`).

## Note constructive

* Valorile afișate reprezintă un punct de plecare practic pentru construcție.
* Este recomandat să lași capetele de sârmă `L2` cu aproximativ **5–10% mai lungi** inițial, iar acordajul final al SWR-ului să îl faci simetric, măsurând cu un analizor de antenă sau **NanoVNA**.
* Pe frecvențe mai înalte (VHF/UHF), dimensiunile devin mici, iar toleranțele la lipituri, conectori și factorul real de viteză al cablului au un impact proporțional mai mare.

## Autor

**YO8RCD**

# MB Minhaus — statinis pavyzdys (index.html)

Šitas aplankas turi tik vieną failą — `index.html`. Tai greita, savarankiška demonstracinė versija (Tailwind ir Three.js įkeliami iš CDN), kurią galima diegti į Vercel TIESIOGIAI, be jokio `npm install` ar build proceso.

## Kaip įkelti į Vercel (be kodo, per naršyklę)

1. Eikite į [vercel.com/new](https://vercel.com/new)
2. Pasirinkite **"Deploy without Git"** arba nuvilkite (drag & drop) šitą aplanką / zip failą tiesiai į Vercel puslapį
3. Vercel automatiškai atpažins, kad tai statinis puslapis (nes yra `index.html`), ir jokių papildomų nustatymų nereikės
4. Paspauskite **Deploy** — po kelių sekundžių gausite gyvą nuorodą (pvz. `minhaus-demo.vercel.app`)

## Kaip įkelti per Vercel CLI

```bash
npm i -g vercel
cd minhaus-static
vercel --prod
```

## Svarbu žinoti

Šis failas yra **greitos peržiūros demonstracija**, o ne pilnas gamybinis (production) projektas:
- Tailwind CSS ir Three.js kraunami iš CDN (reikalingas interneto ryšys, nėra optimizuoti/suspausti kaip tikrame build'e)
- Kontaktų forma tik parodo sėkmės pranešimą, realiai nieko nesiunčia
- Nėra React Router — tai vienas puslapis su vidinėmis nuorodomis (anchor links)

Pilnai funkcionaliai, optimizuotai ir SEO paruoštai versijai naudokite `minhaus-website.zip` (React + Vite projektą) — ten yra visi 8 puslapiai, tikra kontaktų forma paruošta prijungti, ir viskas sukompiliuota tinkamai gamybai.

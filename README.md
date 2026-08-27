# Favorite Games

Osobní stránka o oblíbených hrách (GTA V, Marvel Rivals, Valorant, osu!).

## 1. Použité technologie

- **HTML5:** Sémantické značky, přístupnost (ARIA), strukturovaná data JSON-LD.
- **CSS3:** Vlastní responsive layout bez CSS frameworků (Flexbox, CSS Grid, CSS proměnné, animace, `@media` dotazy).
- **Vanilla JavaScript (ES6+):** Čistý skript bez externích knihoven (`IntersectionObserver` API, `requestAnimationFrame`, obsluha DOM).
- **IDE & Vývojové nástroje:** Visual Studio Code (rozšíření Live Server, Git).

---

## 2. Adresářová struktura

```text
/
├── index.html        # Hlavní HTML5 dokument s integrovaným CSS a JS
├── og-image.jpg      # Náhledový obrázek pro Open Graph / sociální sítě
├── sitemap.xml       # Soubor mapy stránek pro vyhledávače
└── README.md         # Dokumentace projektu
```

## 3. Technický rozbor optimalizace

### A. Výkon (Performance)

- **Teoretický popis:** Cílem optimalizace výkonu je minimalizace HTTP požadavků a eliminace blokování vykreslování. Kód obsahuje fallback pro postupné načítání obrázků a úsporné CSS animace akcelerované přes GPU (`transform`, `opacity`).
- **Výstřižek kódu (Lazy-loading fallback):**

```js
if (!('loading' in HTMLImageElement.prototype)) {
  const imgs = document.querySelectorAll('img[loading="lazy"]');
  const imgObs = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.src = e.target.dataset.src || e.target.src;
        imgObs.unobserve(e.target);
      }
    });
  });
  imgs.forEach(img => imgObs.observe(img));
}
```

- **Vysvětlení:** Skript nativně kontroluje podporu `loading="lazy"`. V případě starších prohlížečů aktivuje `IntersectionObserver`, který načte obrázky až při scrollování do jejich blízkosti.

### B. SEO (Search Engine Optimization)

- **Teoretický popis:** Stránka využívá plnou sémantickou strukturu (`<nav>`, `<section>`, `<article>`, `<footer>`), kompletní meta tagy a validní JSON-LD strukturovaná data podle Schema.org.
- **Výstřižek kódu (JSON-LD strukturovaná data):**

```json
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "name": "Favorite Games",
  "description": "Osobní stránka o oblíbených hrách",
  "url": "https://tvoje-jmeno.github.io/"
}
```

- **Vysvětlení:** Vyhledávací roboti díky tomuto zápisu přesně identifikují typ obsahu, autorství i hlavní zaměření webu.

### C. Přístupnost (Accessibility / WCAG)

- **Teoretický popis:** Web je plně ovladatelný klávesnicí, obsahuje přeskokový odkaz na hlavní obsah (`.skip-link`), ARIA atributy pro čtečky obrazovky a respektuje uživatelské nastavení pro omezení pohybu.
- **Výstřižek kódu (vypnutí animací při `prefers-reduced-motion`):**

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { transition: none !important; animation: none !important; }
  .reveal { opacity: 1; transform: none; }
}
```

- **Vysvětlení:** Pokud má uživatel v systému zapnutou preferenci omezení pohybových efektů, systém automaticky vypne veškeré přechody a animace.

### D. Sociální sítě (Open Graph & Twitter Cards)

- **Teoretický popis:** Implementace Open Graph protokolu a Twitter Cards pro správné zobrazování náhledových karet při sdílení odkazu na Discordu, Telegramu nebo sociálních sítích.
- **Výstřižek kódu:**

```html
<meta property="og:type" content="website">
<meta property="og:title" content="Favorite Games – Můj herní svět">
<meta property="og:description" content="GTA V, Marvel Rivals, Valorant a osu! – moje oblíbené hry.">
<meta property="og:image" content="https://tvoje-jmeno.github.io/og-image.jpg">
<meta name="twitter:card" content="summary_large_image">
```

- **Vysvětlení:** Meta tagy zajišťují automatické načtení titulku, popisu a velkého náhledového obrázku.

### E. UI/UX (Design a responzivita)

- **Teoretický popis:** Vlastní dark-mode design postavený na CSS proměnných. Layout využívá příkaz `@media` pro přizpůsobení mobilním zařízením a dotykovému ovládání.
- **Výstřižek kódu (mobilní logika navigace):**

```css
@media (max-width: 768px) {
  .nav-links { display: none; flex-direction: column; position: fixed; top: 60px; left: 0; right: 0; background: var(--surface); border-bottom: 1px solid var(--border); padding: 1.5rem 5%; gap: 1.2rem; }
  .nav-links.open { display: flex; }
  .burger { display: flex; }
}
```

- **Vysvětlení:** Na obrazovkách pod 768px se horizontální menu skryje a nahradí vysouvacím panelem s hamburger tlačítkem.

### F. AI Integrace

- **Teoretický popis:** AI byla v rámci vývoje použita výhradně jako pomocný nástroj pro konzultace, korektury textů a rychlou kontrolu dodržení standardů přístupnosti (WCAG). Celý kód i vizuální koncept byly vytvořeny ručně.
- **Přínos AI:**
    1. Konzultace vhodných kontrastních poměrů barvy textu a pozadí podle WCAG.
    2. Korpusová korektura průvodních textů a popisků her.
    3. Křížová kontrola validnosti JSON-LD zápisu.

## 4. AI Deník (Použité prompty)

1. **Prompt pro kontrolu přístupnosti:**

   *"Jaké ARIA atributy a vlastnosti jsou doporučené pro hamburger menu, aby bylo plně přístupné pro čtečky obrazovky?"*

2. **Prompt pro textový obsah:**

   *"Pomoz mi zkrátit a stylisticky upravit popisky pro hry GTA V a Valorant, aby měly přibližně dvě věty a působily moderně."*

3. **Prompt pro kontrolu JSON-LD:**

   *"Zkontroluj, zda je tato struktura schema.org WebPage syntakticky správně pro vložení do hlavičky HTML."*

## 5. Instalace a spuštění

Pro lokální spuštění projektu:

1. Klonujte repozitář:

   ```bash
   git clone https://github.com/tvoje-jmeno/nazev-repozitare.git
   ```

2. Otevřete složku ve **Visual Studio Code**.
3. Spusťte soubor `index.html` přes rozšíření **Live Server**.

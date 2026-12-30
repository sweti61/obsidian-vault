# CI-Farb- und Designsystem

**Mediation und systemische Beratung – Sweti Beltschew**  
Stand: 30.12.2026  
Version: 1.0 – Empfehlung zur Weiterentwicklung

## 1. Zielsetzung

Die bestehende Corporate Identity (CI) wird zu einem medienübergreifenden Farbsystem weiterentwickelt. Die bisherigen Referenzfarben und ihre semantische Bedeutung bleiben erhalten. Ergänzt werden funktionale Abstufungen für Websites, digitale Benutzeroberflächen, Präsentationen und Social Media.

Die Gestaltung soll ruhig, zugänglich, professionell und zurückhaltend wirken. Die Farbwahl unterstützt die Orientierung, ohne Inhalte oder persönliche Anliegen durch starke visuelle Reize zu überlagern.

## 2. Bestehende Referenzfarben

### 2.1 Neutralfarben (Primärfarben)

| Name | HEX | Funktion |
|---|---|---|
| Warm Beige | `#F9F7F4` | Grundflächen, Weißraum |
| Warm Gray Light | `#E6E3DF` | Aquarellflächen, Schatten, dezente Trennung |
| Warm Gray Dark | `#5A5856` | Linien, Icons, sekundäre Texte |
| Black Soft | `#1A1A1A` | Fließtexte, Überschriften |

### 2.2 Semantische Akzentfarben

| Name | HEX | Bedeutung |
|---|---|---|
| Blau | `#9FBFE9` | Klarheit, Prozesse |
| Grün | `#AAC8A7` | Dialog, Entwicklung |
| Orange | `#EBC49F` | Wärme, Übergänge |

Die Akzentfarben dienen insbesondere der Aquarellbildsprache. Ihre Bedeutung ist eine CI-interne Zuordnung und keine allgemeingültige farbpsychologische Aussage.

### 2.3 Bisherige YouTube-Farben

| Name | HEX | Funktion |
|---|---|---|
| Warm Beige | `#F5F0E8` | Thumbnail-Hintergrund |
| Dark Blue | `#2C4A6E` | Titel, grafische Elemente |

Beide Farben bleiben erhalten. Das dunkle Blau wird zusätzlich als funktionale Variante der blauen Farbfamilie vorgeschlagen. Das zweite Beige bleibt eine medienspezifische Hintergrundvariante.

## 3. Gestalterische und mathematische Bewertung

Die Neutralfarben bilden eine warme Grundskala. Blau und Orange liegen im HSB-Farbkreis annähernd gegenüber; Grün ergänzt diese Kombination mit geringerer Sättigung.

| HSB-Parameter | Blau | Grün | Orange |
|---|---:|---:|---:|
| Farbton | 214,1° | 114,5° | 29,2° |
| Sättigung | 31,8 % | 16,5 % | 32,3 % |
| Helligkeit | 91,4 % | 78,4 % | 92,2 % |

Die vorhandene Palette benötigt kein Redesign. Für digitale Oberflächen fehlen jedoch definierte Zwischenstufen, kontrastreiche Akzentvarianten und verbindliche Anwendungsregeln.

## 4. Empfohlene Erweiterung

### 4.1 Funktionale Akzentfarbskalen

Die folgenden HEX-Werte sind konkrete Gestaltungsvorschläge aus der bisherigen Diskussion. Sie sind noch keine mathematisch kalibrierten OKLCH-Skalen. Stufe 300 entspricht jeweils der unveränderten CI-Referenzfarbe.

| Stufe | Blau | Grün | Orange | Verwendung |
|---|---|---|---|---|
| 100 | `#EFF5FC` | `#F0F6EF` | `#FCF5EE` | Helle Informations- und Hintergrundflächen |
| 200 | `#D5E4F6` | `#D9E7D7` | `#F5E3D1` | Dezente Hervorhebungen, dekorative Rahmen |
| 300 | `#9FBFE9` | `#AAC8A7` | `#EBC49F` | Originalfarben, Aquarellillustrationen |
| 400 | `#5279AB` | `#648661` | `#B18154` | Grafische Elemente, Icons bei ausreichendem Kontrast |
| 500 | `#2C4A6E` | `#3C583A` | `#79502E` | Links, Schaltflächen, kontrastreiche Akzente |

### 4.2 Ergänzende Neutralfarben

Für Oberflächen mit höherer Informationsdichte werden zwei zusätzliche Graustufen vorgeschlagen. Sie ersetzen keine bestehenden CI-Farben.

| Name | HEX | Funktion |
|---|---|---|
| Warm Gray Medium Light | `#BDB9B5` | Dekorative Trennlinien und Flächen |
| Warm Gray Medium | `#85817D` | Sekundäre grafische Elemente bei ausreichendem Kontrast |

### 4.3 Statusfarben

Statusfarben werden getrennt von den semantischen CI-Akzenten geführt. Grün für Dialog bedeutet beispielsweise nicht automatisch Erfolg; Orange für Übergänge bedeutet nicht automatisch Warnung.

Bei Bedarf werden eigene funktionale Rollen für Erfolg, Information, Warnung und Fehler definiert. Konkrete Werte bleiben bis zur Festlegung der jeweiligen Anwendung offen. Statusinformationen müssen zusätzlich durch Text oder Symbole verständlich sein.

## 5. Anwendungsregeln

| Element | Empfohlene Farbe bzw. Rolle |
|---|---|
| Seitenhintergrund | Warm Beige |
| Fließtext und Hauptüberschrift | Black Soft |
| Sekundärer Text | Warm Gray Dark |
| Primäre Handlungsaufforderung (CTA) | Blau 500 mit weißem Text |
| Textlink | Blau 500, zusätzlich erkennbare Unterstreichung |
| Informationsbox | Stufe 100, dunkler Text |
| Dekorative Trennung | Warm Gray Light oder Stufe 200 |
| Aquarellillustration | Akzentfarben der Stufe 300 |
| YouTube-Thumbnail | Bestehendes YouTube-Beige und Dark Blue |

Die Akzentfarben werden sparsam und entsprechend ihrer Bedeutung eingesetzt. Nicht jede Seite benötigt alle drei Farbfamilien. Primäre Handlungsaufforderungen erhalten eine konsistente Gestaltung; ihre Farbe wechselt nicht abhängig vom jeweiligen Thema.

Für die bisherige Strichmännchen- und Aquarellbildsprache bleiben warme Grundflächen, dezente Farbflächen und dunkle Linien maßgeblich. Die funktionalen dunklen Varianten sind vorwiegend für Weboberflächen vorgesehen, nicht als Ersatz der Aquarellfarben.

## 6. Mathematische Weiterentwicklung mit OKLCH

Für zukünftige Farbvarianten wird OKLCH gegenüber HSB/HSV bevorzugt. OKLCH unterscheidet wahrnehmungsbezogene Helligkeit (L), Chroma (C) und Farbton (H). Damit lassen sich visuell gleichmäßigere Abstufungen entwickeln.

Vorgehen:

1. Bestehende HEX-Referenzfarben nach OKLCH konvertieren.
2. Den Farbton innerhalb einer Farbfamilie möglichst konstant halten.
3. Helligkeit und Chroma entsprechend der funktionalen Rolle abstufen.
4. Farben auf den sRGB-Farbraum begrenzen; bei Bedarf Chroma reduzieren.
5. HEX-Werte für die praktische Verwendung erzeugen und Kontraste prüfen.
6. Die Palette anhand konkreter Anwendungen visuell beurteilen.

Der Goldene Winkel (137,5°) und der Faktor 0,382 können als experimentelle Heuristik eingesetzt werden. Sie sind keine verbindlichen Gestaltungsregeln und garantieren weder Farbharmonie noch Barrierefreiheit. Die bestehenden semantischen Akzentfarben werden deshalb nicht anhand des Goldenen Winkels neu berechnet.

## 7. Barrierefreiheit

Für Webanwendungen gelten als Ziel die Kontrastanforderungen der WCAG 2.2 auf Stufe AA:

- Normaler Text: mindestens 4,5:1.
- Großer Text: mindestens 3:1.
- Erforderliche visuelle Informationen an Bedienelementen und relevanten grafischen Objekten: mindestens 3:1 gegenüber angrenzenden Farben.
- Farbe darf nicht das einzige Mittel zur Informationsvermittlung sein.

Die folgenden ausgewählten Kontrastwerte wurden anhand der sRGB-Relativluminanz berechnet. Sie gelten für deckende Vollfarben, nicht für transparente Aquarellflächen oder Fotos.

| Vordergrund | Hintergrund | Kontrast | AA normaler Text |
|---|---|---:|---|
| `#1A1A1A` | `#F9F7F4` | 16.28:1 | Ja |
| `#5A5856` | `#F9F7F4` | 6.62:1 | Ja |
| `#FFFFFF` | `#2C4A6E` | 9.08:1 | Ja |
| `#FFFFFF` | `#3C583A` | 7.93:1 | Ja |
| `#FFFFFF` | `#79502E` | 7.00:1 | Ja |
| `#9FBFE9` | `#F9F7F4` | 1.77:1 | Nein |
| `#AAC8A7` | `#F9F7F4` | 1.70:1 | Nein |
| `#EBC49F` | `#F9F7F4` | 1.52:1 | Nein |
| `#2C4A6E` | `#F9F7F4` | 8.50:1 | Ja |

Eine vollständige WCAG-Prüfung muss am konkreten Seitenlayout erfolgen, einschließlich Hover-, Fokus- und Fehlerzuständen.

Referenz: [WCAG 2.2 – W3C](https://www.w3.org/TR/WCAG22/).

## 8. Technische Umsetzung in Hugo und CSS

Die Farben werden zentral als CSS Custom Properties definiert. Semantische Rollen referenzieren die Farbwerte, statt HEX-Codes in einzelnen Templates zu wiederholen.

```css
:root {
  --ci-beige: #F9F7F4;
  --ci-gray-light: #E6E3DF;
  --ci-gray-medium-light: #BDB9B5;
  --ci-gray-medium: #85817D;
  --ci-gray-dark: #5A5856;
  --ci-black: #1A1A1A;

  --ci-blue-100: #EFF5FC;
  --ci-blue-200: #D5E4F6;
  --ci-blue-300: #9FBFE9;
  --ci-blue-400: #5279AB;
  --ci-blue-500: #2C4A6E;

  --ci-green-100: #F0F6EF;
  --ci-green-200: #D9E7D7;
  --ci-green-300: #AAC8A7;
  --ci-green-400: #648661;
  --ci-green-500: #3C583A;

  --ci-orange-100: #FCF5EE;
  --ci-orange-200: #F5E3D1;
  --ci-orange-300: #EBC49F;
  --ci-orange-400: #B18154;
  --ci-orange-500: #79502E;

  --ci-youtube-beige: #F5F0E8;
  --ci-youtube-blue: var(--ci-blue-500);

  --color-background: var(--ci-beige);
  --color-text: var(--ci-black);
  --color-text-secondary: var(--ci-gray-dark);
  --color-link: var(--ci-blue-500);
  --color-action: var(--ci-blue-500);
  --color-on-action: #FFFFFF;
  --color-border-decorative: var(--ci-gray-light);
  --color-focus: var(--ci-blue-500);
}
```

Die Definitionen sind ein Umsetzungsvorschlag, keine Änderung an den bestehenden Hugo-Websites. Vor einer Integration sind die vorhandenen Stylesheets und Komponenten zu prüfen.

## 9. Geltungsbereich und nächste Entscheidungen

Dieses Dokument definiert den farbbezogenen Teil eines Designsystems. Typografie, Abstände, Raster, Komponenten, Bildformate und Interaktionszustände sind weitere Bestandteile eines vollständigen Designsystems und werden hier nicht verbindlich festgelegt.

- Bestehende Referenzfarben unverändert übernehmen.
- Vorgeschlagene Abstufungen visuell prüfen und gegebenenfalls in OKLCH kalibrieren.
- Funktionale Rollen anhand realer Seiten und Komponenten validieren.
- Statusfarben erst bei konkretem Bedarf definieren.
- Nach Freigabe die Farbwerte zentral in Hugo, Canva und weiteren Gestaltungsvorlagen pflegen.

**Leitentscheidung:** Die CI wird systematisiert, nicht neu gestaltet. Mathematische Verfahren unterstützen die bestehende gestalterische und semantische Logik.

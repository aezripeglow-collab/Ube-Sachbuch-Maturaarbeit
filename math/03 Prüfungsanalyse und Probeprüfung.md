# Prüfungsanalyse und Probeprüfung (7.12.2026)

Zurück zu [[00 Start]] · Fortschritt: [[02 Lernfortschritt]]

## Analyse alter Prüfungen von T. Turini
Quelle: Prüfung «Test 15.6.26» (Differentialrechnung 1, G3f) eines Mitschülers, Fotos in `Unterlagen/`. Daneben eine Vektorgeometrie-Prüfung vom 22.9.26 (anderes Thema, nur fürs Format angeschaut).

- **Aufbau:** Online-Teil mit Multiple Choice (14 P.) + schriftlicher Teil (17 P.), zusammen 31 P., 45 Min.
- **Hilfsmittel:** im Juni Taschenrechner erlaubt; beim Kurztest im November keiner → für 8.12. unklar.
- **Multiple Choice:** 2 P. pro Aufgabe, jeder Fehler −1 P. Es können **mehrere** Antworten richtig sein.
- **Lösungsweg zählt:** «Results without a comprehensible solution path … will not be taken into account.» Saubere Notation verlangt.
- **Aufgabentypen schriftlich:**
  1. Theorie: Bedeutung von $f'(x_0)=\lim_{\Delta x\to0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}$ algebraisch und geometrisch erklären (Sekante → Tangente), mit Skizze
  2. Ableitung **mit der Limes-Definition**, Tangente skizzieren und Gleichung bestimmen
  3. Ableiten mit Regeln und **so weit wie möglich vereinfachen**
- **Wo der Mitschüler Punkte verlor:** Faktor vor der Wurzel vergessen ($4\cdot\frac12=2$), Minus vor Klammer ($-(5x^4+3)\cdot6x=-30x^5-18x$), Summen im Bruch gekürzt (verboten!), Ausmultiplizieren bei der Limes-Rechnung.
- **Lernziele im Skript** verlangen auch Beweise: $(\sin x)'$, $(e^x)'$, $(b^x)'$, $(\ln x)'$.

## Probeprüfung (28 P.)
**Teil A: Multiple Choice** (je 2 P., mehrere richtige möglich)
- A1: $(\sin x)'''=$ □ $\sin x$ □ $-\sin x$ □ $\cos x$ □ $-\cos x$
- A2: $f'(x_0)=0$ und $f''(x_0)>0$ bedeutet: □ Hochpunkt □ Tiefpunkt □ Wendepunkt □ $f$ steigt bei $x_0$
- A3: $(\ln(3x))'=$ □ $\frac1{3x}$ □ $\frac1x$ □ $\frac3{3x}$ □ $\frac3x$

**Teil B: schriftlich**
- B1 (3 P.): Erkläre $f'(x_0)=\lim_{\Delta x\to0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}$ algebraisch und geometrisch.
- B2 (5 P.): Bestimme $f'(x)$ für $f(x)=x^2-3x$ mit der Limes-Definition.
- B3 (6 P.): Ableiten und vereinfachen: a) $3\sqrt{x^2+1}$ b) $\frac{2x^3-1}{x^2}$ c) $x\cdot e^{-x^2}$
- B4 (4 P.): Tangente an $f(x)=x\ln x$ bei $x_0=e$
- B5 (4 P.): $f(x)=ax^3+bx^2$ hat einen Wendepunkt in $(1,2)$. Bestimme $a$ und $b$.

## Lösungen
- A1: $-\cos x$ · A2: Tiefpunkt · A3: $\frac1x$ **und** $\frac3{3x}$
- B1: Bruch = Steigung der Sekante durch $(x_0,f(x_0))$ und $(x_0+\Delta x,f(x_0+\Delta x))$ (mittlere Änderungsrate). Für $\Delta x\to0$ rutscht der zweite Punkt zum ersten, die Sekante wird zur Tangente → $f'(x_0)$ = Steigung der Tangente (momentane Änderungsrate).
- B2: $\frac{(x+\Delta x)^2-3(x+\Delta x)-(x^2-3x)}{\Delta x}=\frac{2x\Delta x+\Delta x^2-3\Delta x}{\Delta x}=2x+\Delta x-3\to2x-3$
- B3: a) $\frac{3x}{\sqrt{x^2+1}}$ b) $\frac{6x^4-(2x^3-1)\cdot2x}{x^4}=\frac{2x^4+2x}{x^4}=2+\frac2{x^3}$ c) $e^{-x^2}(1-2x^2)$
- B4: $f(e)=e$, $f'(x)=\ln x+1$, $f'(e)=2$, $t(x)=2x-e$
- B5: $f(1)=a+b=2$, $f''(x)=6ax+2b$, $f''(1)=6a+2b=0$ → $a=-1$, $b=3$

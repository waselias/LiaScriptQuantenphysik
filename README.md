<!--
author:   Fachbereich Physik
version:  0.1.0
language: de
narrator: Deutsch Female
comment:  Lernpfad Quantenphysik für den Grundkurs Physik, Jahrgangsstufe 12.
          Kapitel 1: Der Fotoeffekt (60 min, selbstständige Erarbeitung).
          Weitere Kapitel werden als neue "##"-Abschnitte am Ende angefügt.
          Zeitstrahl: https://waselias.github.io/LiaScriptQuantenphysik/zeitstrahl/ (GitHub Pages).


@style
.zeit {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 12px;
  background: #e8e4ff;
  color: #2b2160;
  font-size: 0.9em;
}
.merke {
  border-left: 5px solid #6a4cff;
  background: #f3f0ff;
  padding: 0.6em 1em;
  color: #1d1740;
}
.lp-fig { margin: 0.8em 0; }
@end























-->

# Quantenphysik – Lernpfad GK 12

> Ist Licht eine Welle oder ein Strom aus Teilchen? Und was sind eigentlich Elektronen?

In diesem Lernpfad erarbeitest du dir die Quantenphysik Schritt für Schritt selbst. Jedes Kapitel enthält eine Geschichte, Experimente bzw. Simulationen, Aufgaben mit sofortiger Rückmeldung und einen Abschnitt für dein Lerntagebuch.

**Inhalt**

| Kapitel | Thema                                       | Status   |
| ------- | ------------------------------------------- | -------- |
| 1       | Der Fotoeffekt – Licht schlägt Elektronen heraus | verfügbar |
| 2       | Das Plancksche Wirkungsquantum messen        | folgt    |
| 3       | Der Impuls des Photons – Sonnensegel         | folgt    |
| 4       | Materiewellen – Elektronenbeugung            | folgt    |
| 5       | Einzelne Quanten am Doppelspalt              | folgt    |
| 6       | Komplementarität und Ausblick                | folgt    |

Am Ende jedes Kapitels wächst unser **Zeitstrahl der Quantenphysik** um die Entdeckungen, die du gerade kennengelernt hast.

**So arbeitest du**

* Arbeite allein oder zu zweit, in deinem eigenen Tempo.
* Klicke dich mit den Pfeilen oder der Inhaltsübersicht links durch die Abschnitte.
* Ein Lautsprecher-Symbol oben rechts liest die Erzähltexte vor.
* Kästen mit **Lerntagebuch** füllst du aus und überträgst die Antwort am Ende in dein Heft.
* Bei vielen Aufgaben kannst du über das Hinweis-Symbol Tipps aufklappen. Nach dem Prüfen erscheint eine Erklärung.

<!-- Hinweis für Lehrkräfte: Neue Kapitel als "## Kapitel X: ..." am Ende der Datei anfügen,
     Unterabschnitte als "###". Die Tabelle oben dann aktualisieren. -->


## Kapitel 1: Der Fotoeffekt

<span class="zeit">60 min</span>

**Deine Ziele für diese Stunde.** Am Ende kannst du …

1. den äußeren lichtelektrischen Effekt (Fotoeffekt) beschreiben,
2. erklären, warum das Wellenmodell des Lichts den Fotoeffekt nicht erklären kann,
3. den Fotoeffekt mit Einsteins Photonenmodell deuten und die Energiebilanz aufstellen,
4. Anwendungen des Fotoeffekts nennen.

**Zeitplan**

| Abschnitt                              | Zeit      |
| -------------------------------------- | --------- |
| 1.0 Vorwissen: Licht als Welle         | vor der Stunde |
| 1.1 Ein Rätsel aus der Dunkelheit      | 5 min     |
| 1.2 Die Entdeckung (1887–1902)         | 10 min    |
| 1.3 Was sagt das Wellenmodell voraus?  | 8 min     |
| 1.4 Experiment: Hypothesen prüfen      | 17 min    |
| 1.5 Einsteins kühne Idee (1905)        | 10 min    |
| 1.6 Anwendungen                        | 5 min     |
| 1.7 Abschluss und Selbstcheck          | 5 min     |
| 1.8 Für Schnelle: Millikans Messung    | optional  |


### 1.0 Vorwissen: Licht als Welle

<span class="zeit">vor der Stunde · ca. 10 min</span>

--{{0}}--
Bevor es losgeht, frischen wir auf, was du schon über Licht weißt. Um 1900 war das Wellenmodell des Lichts hervorragend bestätigt. Genau deshalb war der Fotoeffekt so eine Überraschung.

Bevor es losgeht, frische auf, was du schon über Licht weißt. Um 1900 war das **Wellenmodell des Lichts** hervorragend bestätigt – genau deshalb wird der Fotoeffekt so eine Überraschung.

**Licht ist eine elektromagnetische Welle.** James Clerk Maxwell sagte 1864 voraus, dass sich elektrische und magnetische Felder als Welle ausbreiten und dass Licht eine solche Welle ist. Heinrich Hertz wies elektromagnetische Wellen 1886–1888 im Experiment nach.

<div class="lp-fig"><svg viewBox="0 0 360 195" role="img" style="font-family:sans-serif;max-width:560px;width:100%"><line x1="30" y1="100" x2="340" y2="100" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><polygon points="345,100 336,95.5 336,104.5" fill="#555a70"/><text x="345" y="118" text-anchor="end" fill="#555a70" font-size="12" font-weight="400">Ort</text><path d="M30.0 100.0L31.5 96.5L33.0 93.0L34.5 89.5L36.0 86.1L37.5 82.8L39.0 79.6L40.5 76.5L42.0 73.5L43.5 70.8L45.0 68.2L46.5 65.8L48.0 63.6L49.5 61.6L51.0 59.9L52.5 58.4L54.0 57.2L55.5 56.2L57.0 55.6L58.5 55.1L60.0 55.0L61.5 55.1L63.0 55.6L64.5 56.2L66.0 57.2L67.5 58.4L69.0 59.9L70.5 61.6L72.0 63.6L73.5 65.8L75.0 68.2L76.5 70.8L78.0 73.5L79.5 76.5L81.0 79.6L82.5 82.8L84.0 86.1L85.5 89.5L87.0 93.0L88.5 96.5L90.0 100.0L91.5 103.5L93.0 107.0L94.5 110.5L96.0 113.9L97.5 117.2L99.0 120.4L100.5 123.5L102.0 126.5L103.5 129.2L105.0 131.8L106.5 134.2L108.0 136.4L109.5 138.4L111.0 140.1L112.5 141.6L114.0 142.8L115.5 143.8L117.0 144.4L118.5 144.9L120.0 145.0L121.5 144.9L123.0 144.4L124.5 143.8L126.0 142.8L127.5 141.6L129.0 140.1L130.5 138.4L132.0 136.4L133.5 134.2L135.0 131.8L136.5 129.2L138.0 126.5L139.5 123.5L141.0 120.4L142.5 117.2L144.0 113.9L145.5 110.5L147.0 107.0L148.5 103.5L150.0 100.0L151.5 96.5L153.0 93.0L154.5 89.5L156.0 86.1L157.5 82.8L159.0 79.6L160.5 76.5L162.0 73.5L163.5 70.8L165.0 68.2L166.5 65.8L168.0 63.6L169.5 61.6L171.0 59.9L172.5 58.4L174.0 57.2L175.5 56.2L177.0 55.6L178.5 55.1L180.0 55.0L181.5 55.1L183.0 55.6L184.5 56.2L186.0 57.2L187.5 58.4L189.0 59.9L190.5 61.6L192.0 63.6L193.5 65.8L195.0 68.2L196.5 70.8L198.0 73.5L199.5 76.5L201.0 79.6L202.5 82.8L204.0 86.1L205.5 89.5L207.0 93.0L208.5 96.5L210.0 100.0L211.5 103.5L213.0 107.0L214.5 110.5L216.0 113.9L217.5 117.2L219.0 120.4L220.5 123.5L222.0 126.5L223.5 129.2L225.0 131.8L226.5 134.2L228.0 136.4L229.5 138.4L231.0 140.1L232.5 141.6L234.0 142.8L235.5 143.8L237.0 144.4L238.5 144.9L240.0 145.0L241.5 144.9L243.0 144.4L244.5 143.8L246.0 142.8L247.5 141.6L249.0 140.1L250.5 138.4L252.0 136.4L253.5 134.2L255.0 131.8L256.5 129.2L258.0 126.5L259.5 123.5L261.0 120.4L262.5 117.2L264.0 113.9L265.5 110.5L267.0 107.0L268.5 103.5L270.0 100.0L271.5 96.5L273.0 93.0L274.5 89.5L276.0 86.1L277.5 82.8L279.0 79.6L280.5 76.5L282.0 73.5L283.5 70.8L285.0 68.2L286.5 65.8L288.0 63.6L289.5 61.6L291.0 59.9L292.5 58.4L294.0 57.2L295.5 56.2L297.0 55.6L298.5 55.1L300.0 55.0L301.5 55.1L303.0 55.6L304.5 56.2L306.0 57.2L307.5 58.4L309.0 59.9L310.5 61.6L312.0 63.6L313.5 65.8L315.0 68.2L316.5 70.8L318.0 73.5L319.5 76.5L321.0 79.6L322.5 82.8L324.0 86.1L325.5 89.5L327.0 93.0L328.5 96.5L330.0 100.0" fill="none" stroke="#5b3df5" stroke-width="2.5" /><line x1="60" y1="50" x2="180" y2="50" stroke="#1d1f2e" stroke-width="1" stroke-linecap="round" /><line x1="60" y1="44" x2="60" y2="56" stroke="#1d1f2e" stroke-width="1" stroke-linecap="round" /><line x1="180" y1="44" x2="180" y2="56" stroke="#1d1f2e" stroke-width="1" stroke-linecap="round" /><text x="120" y="42" text-anchor="middle" fill="#1d1f2e" font-size="13" font-weight="600">Wellenlänge λ</text><line x1="240" y1="100" x2="240" y2="145" stroke="#1d1f2e" stroke-width="1" stroke-linecap="round" stroke-dasharray="3 3"/><line x1="240" y1="100" x2="240" y2="141" stroke="#1d1f2e" stroke-width="1.2" stroke-linecap="round" /><polygon points="240,146 244.5,137 235.5,137" fill="#1d1f2e"/><line x1="240" y1="146" x2="240" y2="105" stroke="#1d1f2e" stroke-width="1.2" stroke-linecap="round" /><polygon points="240,100 235.5,109 244.5,109" fill="#1d1f2e"/><text x="250" y="128" text-anchor="start" fill="#1d1f2e" font-size="12" font-weight="400">Amplitude</text><text x="30" y="186" text-anchor="start" fill="#555a70" font-size="12" font-weight="400">Größere Amplitude → größere Intensität (Helligkeit)</text></svg></div>

* Die **Wellenlänge** $\lambda$ ist der Abstand zweier Wellenberge.
* Die **Frequenz** $f$ gibt an, wie viele Schwingungen pro Sekunde ablaufen (Einheit Hertz, 1 Hz = 1/s).
* Alle elektromagnetischen Wellen breiten sich im Vakuum mit Lichtgeschwindigkeit $c$ aus:

$$c = \lambda \cdot f \qquad c \approx 3 \cdot 10^8\,\text{m/s}$$

* Die **Amplitude** bestimmt die **Intensität** (Helligkeit): Je größer die Amplitude, desto mehr Energie transportiert die Welle pro Sekunde. Im Wellenmodell fließt diese Energie **kontinuierlich** – eine Welle kann beliebig wenig oder beliebig viel Energie abgeben.

**Das Spektrum**

<div class="lp-fig"><svg viewBox="0 0 370 185" role="img" style="font-family:sans-serif;max-width:560px;width:100%"><defs><linearGradient id="sp" x1="0" x2="1"><stop offset="0" stop-color="#7a00ff"/><stop offset=".17" stop-color="#3a3aff"/><stop offset=".33" stop-color="#00c0ff"/><stop offset=".5" stop-color="#00d040"/><stop offset=".67" stop-color="#ffe000"/><stop offset=".83" stop-color="#ff8000"/><stop offset="1" stop-color="#e00000"/></linearGradient></defs><rect x="20" y="40" width="80" height="50" fill="#b8a9e6"/><rect x="100" y="40" width="180" height="50" fill="url(#sp)"/><rect x="280" y="40" width="70" height="50" fill="#d9a6a6"/><text x="60" y="70" text-anchor="middle" fill="#1d1f2e" font-size="14" font-weight="700">UV</text><text x="315" y="70" text-anchor="middle" fill="#1d1f2e" font-size="14" font-weight="700">IR</text><text x="190" y="32" text-anchor="middle" fill="#1d1f2e" font-size="13" font-weight="600">sichtbares Licht</text><line x1="20" y1="90" x2="20" y2="98" stroke="#1d1f2e" stroke-width="1" stroke-linecap="round" /><text x="20" y="114" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">200</text><line x1="100" y1="90" x2="100" y2="98" stroke="#1d1f2e" stroke-width="1" stroke-linecap="round" /><text x="100" y="114" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">400</text><line x1="280" y1="90" x2="280" y2="98" stroke="#1d1f2e" stroke-width="1" stroke-linecap="round" /><text x="280" y="114" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">750</text><line x1="350" y1="90" x2="350" y2="98" stroke="#1d1f2e" stroke-width="1" stroke-linecap="round" /><text x="350" y="114" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">1000</text><text x="190" y="132" text-anchor="middle" fill="#555a70" font-size="12" font-weight="400">Wellenlänge λ in nm →</text><line x1="330" y1="156" x2="45" y2="156" stroke="#1d1f2e" stroke-width="1.5" stroke-linecap="round" /><polygon points="40,156 49,160.5 49,151.5" fill="#1d1f2e"/><text x="185" y="176" text-anchor="middle" fill="#555a70" font-size="12" font-weight="400">kürzere Wellenlänge = höhere Frequenz</text></svg></div>

Sichtbares Licht reicht von etwa 400 nm (violett) bis etwa 750 nm (rot). Kürzere Wellenlängen heißen **Ultraviolett (UV)**, längere **Infrarot (IR)**. Die Farbe des Lichts ist also durch seine Wellenlänge bzw. Frequenz festgelegt.

**Belege für die Wellennatur des Lichts**

<div class="lp-fig"><svg viewBox="0 0 360 205" role="img" style="font-family:sans-serif;max-width:560px;width:100%"><circle cx="30" cy="100" r="9" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="30" y="128" text-anchor="middle" fill="#555a70" font-size="12" font-weight="400">Laser</text><line x1="40" y1="100" x2="150" y2="92" stroke="#5b3df5" stroke-width="1" stroke-linecap="round" stroke-dasharray="4 4"/><line x1="40" y1="100" x2="150" y2="108" stroke="#5b3df5" stroke-width="1" stroke-linecap="round" stroke-dasharray="4 4"/><line x1="150" y1="20" x2="150" y2="88" stroke="#1d1f2e" stroke-width="4" stroke-linecap="round" /><line x1="150" y1="96" x2="150" y2="104" stroke="#1d1f2e" stroke-width="4" stroke-linecap="round" /><line x1="150" y1="112" x2="150" y2="180" stroke="#1d1f2e" stroke-width="4" stroke-linecap="round" /><text x="150" y="196" text-anchor="middle" fill="#555a70" font-size="12" font-weight="400">Doppelspalt</text><path d="M154 62 A30 30 0 0 1 154 122" fill="none" stroke="#5b3df5" stroke-opacity=".45" stroke-width="1.2"/><path d="M154 78 A30 30 0 0 1 154 138" fill="none" stroke="#5b3df5" stroke-opacity=".45" stroke-width="1.2"/><path d="M154 32 A60 60 0 0 1 154 152" fill="none" stroke="#5b3df5" stroke-opacity=".45" stroke-width="1.2"/><path d="M154 48 A60 60 0 0 1 154 168" fill="none" stroke="#5b3df5" stroke-opacity=".45" stroke-width="1.2"/><path d="M154 2 A90 90 0 0 1 154 182" fill="none" stroke="#5b3df5" stroke-opacity=".45" stroke-width="1.2"/><path d="M154 18 A90 90 0 0 1 154 198" fill="none" stroke="#5b3df5" stroke-opacity=".45" stroke-width="1.2"/><path d="M154 -28 A120 120 0 0 1 154 212" fill="none" stroke="#5b3df5" stroke-opacity=".45" stroke-width="1.2"/><path d="M154 -12 A120 120 0 0 1 154 228" fill="none" stroke="#5b3df5" stroke-opacity=".45" stroke-width="1.2"/><line x1="310" y1="20" x2="310" y2="180" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><path d="M309.9 20L310.0 22L310.0 24L309.8 26L309.5 28L308.9 30L308.3 32L307.7 34L307.5 36L307.7 38L308.4 40L309.2 42L309.9 44L309.9 46L308.8 48L306.5 50L303.4 52L300.2 54L298.0 56L297.5 58L299.2 60L302.7 62L306.7 64L309.6 66L309.6 68L305.8 70L298.6 72L289.7 74L281.6 76L277.1 78L277.9 80L284.0 82L293.4 84L303.0 86L309.1 88L309.1 90L302.4 92L290.8 94L277.8 96L267.8 98L264.0 100L267.8 102L277.8 104L290.8 106L302.4 108L309.1 110L309.1 112L303.0 114L293.4 116L284.0 118L277.9 120L277.1 122L281.6 124L289.7 126L298.6 128L305.8 130L309.6 132L309.6 134L306.7 136L302.7 138L299.2 140L297.5 142L298.0 144L300.2 146L303.4 148L306.5 150L308.8 152L309.9 154L309.9 156L309.2 158L308.4 160L307.7 162L307.5 164L307.7 166L308.3 168L308.9 170L309.5 172L309.8 174L310.0 176L310.0 178L309.9 180" fill="none" stroke="#5b3df5" stroke-width="2.5"/><text x="356" y="30" text-anchor="end" fill="#555a70" font-size="12" font-weight="400">Schirm</text><text x="352" y="196" text-anchor="end" fill="#555a70" font-size="12" font-weight="400">helle und dunkle Streifen</text></svg></div>

* **Interferenz:** Hinter einem Doppelspalt entstehen helle und dunkle Streifen (Thomas Young, um 1802). Wo Wellenberg auf Wellenberg trifft, wird es hell, wo Berg auf Tal trifft, dunkel. Mit kleinen Teilchen lässt sich das nicht erklären.
* **Beugung:** Licht läuft hinter einem schmalen Spalt oder an einem Gitter auch in den Schattenraum.
* **Polarisation:** Licht lässt sich mit Polarisationsfiltern „ausrichten“ – es ist eine Transversalwelle.

**Selbstcheck Vorwissen**

**1.** Welche Frequenz hat grünes Licht mit $\lambda = 500\,\text{nm}$? Gib das Ergebnis in $10^{14}\,\text{Hz}$ an.

<details><summary>Tipp anzeigen</summary><ul><li>Stelle c = λ · f nach f um: f = c / λ.</li><li>500 nm = 500 · 10⁻⁹ m.</li></ul></details>

[[6]]
<script>
let x = parseFloat("@input".replace(",", "."));
x >= 5.8 && x <= 6.2
</script>
*******************************************************
$f = \dfrac{c}{\lambda} = \dfrac{3 \cdot 10^8\,\text{m/s}}{500 \cdot 10^{-9}\,\text{m}} = 6 \cdot 10^{14}\,\text{Hz}$
*******************************************************

**2.** Die höchste Frequenz hat [[ rotes Licht | grünes Licht | ( violettes Licht ) ]].
*******************************************************
Violettes Licht hat die kürzeste Wellenlänge im sichtbaren Bereich – und wegen $f = c/\lambda$ die höchste Frequenz. UV-Licht liegt noch darüber.
*******************************************************

**3.** Welche Beobachtungen belegen die Wellennatur des Lichts? (Mehrere Antworten möglich)

- [[X]] Helle und dunkle Streifen hinter einem Doppelspalt
- [[X]] Beugung von Licht an einem Gitter
- [[X]] Polarisation von Licht
- [[ ]] Licht breitet sich geradlinig aus
*******************************************************
Interferenz, Beugung und Polarisation sind typische Welleneigenschaften. Die geradlinige Ausbreitung (scharfe Schatten) erklärt dagegen auch ein Teilchenmodell.
*******************************************************

**4.** Wovon hängt im Wellenmodell ab, wie viel Energie eine Lichtwelle pro Sekunde auf eine Fläche überträgt?

- [(X)] von der Amplitude, also der Intensität
- [( )] nur von der Farbe
- [( )] nur von der Wellenlänge
*******************************************************
Im Wellenmodell bestimmt die **Amplitude** die übertragene Energie: Helleres Licht bringt mehr Energie. Merke dir diese Aussage – du wirst sie in Abschnitt 1.3 brauchen.
*******************************************************

<!-- class="merke" -->
> **Wellenmodell des Lichts:** Licht ist eine elektromagnetische Welle mit Wellenlänge $\lambda$ und Frequenz $f$, es gilt $c = \lambda \cdot f$. Die Farbe hängt von der Frequenz ab, die Helligkeit von der Amplitude. Die Energie wird kontinuierlich übertragen.


### 1.1 Ein Rätsel aus der Dunkelheit

<span class="zeit">5 min</span>

--{{0}}--
Stell dir eine mondlose Nacht vor. Mit bloßem Auge siehst du fast nichts. Durch ein Nachtsichtgerät erscheint die Landschaft dagegen in hellem Grün. Woher kommt das Licht?

Mit bloßem Auge siehst du in einer mondlosen Nacht fast nichts. Durch ein **Nachtsichtgerät** erscheint dieselbe Landschaft dagegen hell und deutlich – meist in Grün.

<div class="lp-fig"><svg viewBox="0 0 380 190" role="img" style="font-family:sans-serif;max-width:560px;width:100%"><polygon points="20,24 22,28 26,30 22,32 20,36 18,32 14,30 18,28" fill="#a8780a"/><polygon points="40,54 42,58 46,60 42,62 40,66 38,62 34,60 38,58" fill="#a8780a"/><polygon points="16,84 18,88 22,90 18,92 16,96 14,92 10,90 14,88" fill="#a8780a"/><polygon points="44,114 46,118 50,120 46,122 44,126 42,122 38,120 42,118" fill="#a8780a"/><polygon points="24,144 26,148 30,150 26,152 24,156 22,152 18,150 22,148" fill="#a8780a"/><text x="32" y="176" text-anchor="middle" fill="#555a70" font-size="14" font-weight="400">Restlicht</text><path d="M56.0 60.0L56.5 63.5L59.2 62.7L62.5 60.3L64.0 61.7L64.2 66.1L65.7 67.6L69.0 65.2L71.7 64.3L72.2 67.8L72.7 71.4L75.4 70.5L78.7 68.1L80.2 69.6L80.4 73.9L81.9 75.4L85.3 73.0L87.9 72.1L88.4 75.7L88.9 79.2L91.6 78.3L94.9 76.0L96.4 77.4L96.6 81.8L98.1 83.2L101.5 80.9L104.1 80.0L104.6 83.5L105.1 87.1L107.8 86.2L111.1 83.8L112.6 85.3L112.8 89.6L114.3 91.1L117.7 88.7" fill="none" stroke="#5b3df5" stroke-width="1.5" stroke-linecap="round"/><path d="M56.0 120.0L58.7 122.4L60.1 120.0L61.2 116.0L63.3 116.1L66.2 119.4L68.3 119.5L69.3 115.5L70.8 113.1L73.4 115.5L76.1 117.9L77.6 115.5L78.6 111.5L80.7 111.6L83.6 114.9L85.7 115.0L86.7 111.0L88.2 108.6L90.9 111.0L93.5 113.4L95.0 111.0L96.0 107.0L98.1 107.1L101.0 110.4L103.1 110.5L104.2 106.5L105.6 104.1L108.3 106.5L111.0 108.9L112.4 106.5L113.4 102.5L115.6 102.6L118.5 105.9" fill="none" stroke="#5b3df5" stroke-width="1.5" stroke-linecap="round"/><rect x="120" y="70" width="160" height="56" rx="10" fill="none" stroke="#1d1f2e" stroke-width="2"/><rect x="126" y="76" width="10" height="44" rx="0" fill="#5b3df5" stroke="none" stroke-width="2"/><rect x="160" y="80" width="60" height="36" rx="0" fill="none" stroke="#555a70" stroke-width="1.5"/><line x1="166" y1="84" x2="166" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="171.5" y1="84" x2="171.5" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="177" y1="84" x2="177" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="182.5" y1="84" x2="182.5" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="188" y1="84" x2="188" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="193.5" y1="84" x2="193.5" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="199" y1="84" x2="199" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="204.5" y1="84" x2="204.5" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="210" y1="84" x2="210" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="215.5" y1="84" x2="215.5" y2="112" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><rect x="250" y="76" width="24" height="44" rx="0" fill="none" stroke="#1d1f2e" stroke-width="1.5"/><rect x="251" y="77" width="22" height="42" fill="#7bd88f"/><text x="131" y="146" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">Fotokathode</text><text x="190" y="164" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">Verstärker</text><text x="262" y="146" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">Schirm</text><line x1="286" y1="98" x2="321" y2="98" stroke="#1d1f2e" stroke-width="3" stroke-linecap="round" /><polygon points="326,98 317,93.5 317,102.5" fill="#1d1f2e"/><text x="330" y="94" text-anchor="start" fill="#1d1f2e" font-size="12" font-weight="400">helles</text><text x="330" y="108" text-anchor="start" fill="#1d1f2e" font-size="12" font-weight="400">Bild</text></svg></div>

Im Inneren trifft das schwache Licht auf eine Metallschicht, die **Fotokathode**. Dort passiert etwas, das Physikerinnen und Physiker um 1900 völlig ratlos machte. Am Ende dieser Stunde wirst du verstehen, was.

**Lerntagebuch: Deine erste Vermutung**

Was könnte an der Fotokathode passieren, damit aus wenig Licht ein helles Bild wird?

[[___ ___ ___]]

<!-- class="merke" -->
> Leitfrage dieser Stunde: **Was passiert, wenn Licht auf ein Metall trifft – und welches Modell des Lichts erklärt das?**


### 1.2 Die Entdeckung (1887–1902)

<span class="zeit">10 min</span>

--{{0}}--
Wir reisen zurück ins Jahr 1887. Heinrich Hertz experimentiert in Karlsruhe mit elektrischen Funken. Er will die elektromagnetischen Wellen nachweisen, die James Clerk Maxwell vorhergesagt hatte. Dabei fällt ihm etwas Merkwürdiges auf.

**1887 – Heinrich Hertz, Karlsruhe.** Hertz weist mit Funkenstrecken elektromagnetische Wellen nach und bestätigt damit das Wellenmodell des Lichts. Nebenbei bemerkt er: Ein Funke springt leichter über, wenn ultraviolettes Licht auf die Elektroden fällt. Er notiert das Phänomen, erklärt es aber nicht.

--{{1}}--
Ein Jahr später geht Wilhelm Hallwachs der Sache gezielt nach. Er verwendet eine blank geschmirgelte Zinkplatte, ein Elektroskop und eine Lampe mit viel ultraviolettem Licht.

**1888 – Wilhelm Hallwachs.** Hallwachs untersucht den Effekt mit einem einfachen Aufbau, den du gleich in einer Simulation selbst ausprobierst:

<div class="lp-fig"><svg viewBox="0 0 360 205" role="img" style="font-family:sans-serif;max-width:560px;width:100%"><rect x="30" y="60" width="50" height="40" rx="4" fill="#555a70" stroke="#1d1f2e" stroke-width="1.5"/><rect x="74" y="66" width="6" height="28" rx="0" fill="none" stroke="#1d1f2e" stroke-width="1"/><line x1="55" y1="100" x2="55" y2="180" stroke="#1d1f2e" stroke-width="2" stroke-linecap="round" /><line x1="35" y1="180" x2="75" y2="180" stroke="#1d1f2e" stroke-width="2" stroke-linecap="round" /><text x="55" y="52" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">1 Lichtquelle</text><path d="M84.0 74.0L86.0 77.8L88.0 76.4L90.0 71.6L92.0 70.2L94.0 74.0L96.0 77.8L98.0 76.4L100.0 71.6L102.0 70.2L104.0 74.0L106.0 77.8L108.0 76.4L110.0 71.6L112.0 70.2L114.0 74.0L116.0 77.8L118.0 76.4L120.0 71.6L122.0 70.2L124.0 74.0L126.0 77.8L128.0 76.4L130.0 71.6L132.0 70.2L134.0 74.0L136.0 77.8L138.0 76.4L140.0 71.6L142.0 70.2L144.0 74.0L146.0 77.8L148.0 76.4L150.0 71.6L152.0 70.2L154.0 74.0L156.0 77.8L158.0 76.4L160.0 71.6L162.0 70.2L164.0 74.0L166.0 77.8L168.0 76.4L170.0 71.6L172.0 70.2L174.0 74.0L176.0 77.8L178.0 76.4L180.0 71.6L182.0 70.2L184.0 74.0L186.0 77.8L188.0 76.4L190.0 71.6L192.0 70.2L194.0 74.0L196.0 77.8L198.0 76.4L200.0 71.6L202.0 70.2L204.0 74.0L206.0 77.8L208.0 76.4L210.0 71.6L212.0 70.2L214.0 74.0L216.0 77.8L218.0 76.4L220.0 71.6L222.0 70.2L224.0 74.0L226.0 77.8L228.0 76.4L230.0 71.6L232.0 70.2L234.0 74.0L236.0 77.8" fill="none" stroke="#5b3df5" stroke-width="1.5" stroke-linecap="round"/><path d="M84.0 86.0L86.0 89.8L88.0 88.4L90.0 83.6L92.0 82.2L94.0 86.0L96.0 89.8L98.0 88.4L100.0 83.6L102.0 82.2L104.0 86.0L106.0 89.8L108.0 88.4L110.0 83.6L112.0 82.2L114.0 86.0L116.0 89.8L118.0 88.4L120.0 83.6L122.0 82.2L124.0 86.0L126.0 89.8L128.0 88.4L130.0 83.6L132.0 82.2L134.0 86.0L136.0 89.8L138.0 88.4L140.0 83.6L142.0 82.2L144.0 86.0L146.0 89.8L148.0 88.4L150.0 83.6L152.0 82.2L154.0 86.0L156.0 89.8L158.0 88.4L160.0 83.6L162.0 82.2L164.0 86.0L166.0 89.8L168.0 88.4L170.0 83.6L172.0 82.2L174.0 86.0L176.0 89.8L178.0 88.4L180.0 83.6L182.0 82.2L184.0 86.0L186.0 89.8L188.0 88.4L190.0 83.6L192.0 82.2L194.0 86.0L196.0 89.8L198.0 88.4L200.0 83.6L202.0 82.2L204.0 86.0L206.0 89.8L208.0 88.4L210.0 83.6L212.0 82.2L214.0 86.0L216.0 89.8L218.0 88.4L220.0 83.6L222.0 82.2L224.0 86.0L226.0 89.8L228.0 88.4L230.0 83.6L232.0 82.2L234.0 86.0L236.0 89.8" fill="none" stroke="#5b3df5" stroke-width="1.5" stroke-linecap="round"/><rect x="150" y="40" width="6" height="90" rx="0" fill="none" stroke="#555a70" stroke-width="1.5"/><rect x="150" y="40" width="6" height="90" fill="#9ecbe8" fill-opacity=".5"/><text x="153" y="150" text-anchor="middle" fill="#555a70" font-size="12" font-weight="400">2 Glasplatte</text><text x="153" y="164" text-anchor="middle" fill="#555a70" font-size="11" font-weight="400">(zuschaltbar)</text><rect x="240" y="30" width="8" height="90" rx="0" fill="#555a70" stroke="#1d1f2e" stroke-width="1"/><text x="244" y="22" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">3 Metallplatte</text><line x1="248" y1="70" x2="290" y2="70" stroke="#1d1f2e" stroke-width="1.5" stroke-linecap="round" /><line x1="290" y1="70" x2="290" y2="120" stroke="#1d1f2e" stroke-width="1.5" stroke-linecap="round" /><circle cx="290" cy="150" r="30" fill="none" stroke="#1d1f2e" stroke-width="2"/><line x1="290" y1="120" x2="290" y2="168" stroke="#5b3df5" stroke-width="2.5" stroke-linecap="round" /><line x1="290" y1="128" x2="306" y2="160" stroke="#5b3df5" stroke-width="2.5" stroke-linecap="round" /><circle cx="290" cy="150" r="2.5" fill="#1d1f2e" stroke="none" stroke-width="2"/><text x="336" y="104" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">4 Elektro-</text><text x="336" y="118" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">skop</text><circle cx="266" cy="52" r="7" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="266" y="56.5" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">−</text><line x1="252" y1="58" x2="257.3576165455737" y2="55.856953381770516" stroke="#5b3df5" stroke-width="1.2" stroke-linecap="round" /><polygon points="262,54 251.9724517384392,53.164370978203266 255.31496782562613,61.52066119617061" fill="#5b3df5"/><text x="178" y="196" text-anchor="middle" fill="#555a70" font-size="11" font-weight="400">Lichtquelle: Hg-Dampflampe oder Halogenlampe</text></svg></div>


--{{2}}--
Bevor du den Versuch siehst, triff eine Vorhersage. Physik lebt davon, dass man Ergebnisse vorher überlegt.

**Experiment 1: Hallwachs-Versuch in der Simulation**

??[Simulation: Versuch von Hallwachs](https://mintapps.org/html/mint-hallwachs.html)

Falls die Simulation hier nicht lädt: [Simulation in neuem Tab öffnen](https://mintapps.org/html/mint-hallwachs.html).

**Experimentierprotokoll:** Lade dir zuerst das Protokoll herunter und trage deine Vermutungen ein, bevor du mit der Simulation arbeitest. Deine Beobachtungen und Messwerte notierst du ebenfalls dort.

<a href="material/Protokoll_Hallwachs_Simulation.docx" download>Experimentierprotokoll Hallwachs-Versuch herunterladen (Word)</a>

**So bedienst du die Simulation:** Unter *Parameter* wählst du Lichtquelle und Metallplatte, stellst den Abstand Lampe – Platte ein und schaltest die Glasplatte zu. Mit **Negativ laden** bzw. **Positiv laden** lädst du die Platte samt Elektroskop auf, mit **Start** schaltest du die Lampe ein. Beobachte den Zeiger des Elektroskops. Der Schalter **Zeige Elektronen** macht sichtbar, was an der Platte passiert – schalte ihn erst ab Versuch b) ein.

Triff vor jedem Versuch zuerst deine Vorhersage und prüfe sie dann in der Simulation.

---

**a) Grundversuch.** Einstellung: Quecksilberdampflampe, *Zink, geschmirgelt*, 20 cm, keine Glasplatte. Klicke **Negativ laden**, dann **Start**.

- [( )] Der Zeiger bleibt unverändert.
- [(X)] Der Zeiger geht zurück – die Platte entlädt sich.
- [( )] Der Zeiger schlägt weiter aus.
*******************************************************
Das Licht löst **negative Ladungsträger** aus der Platte. Weil die Platte negativ ist, werden sie abgestoßen und fliegen weg. Die Platte verliert ihre Ladung. Schalte jetzt **Zeige Elektronen** ein und wiederhole den Versuch.
*******************************************************

**b) Positive Ladung.** Gleiche Einstellung, aber **Positiv laden**, dann **Start**.

<details><summary>Tipp anzeigen</summary><ul><li>Überlege: Was passiert mit negativen Teilchen, die eine positiv geladene Platte verlassen wollen?</li></ul></details>

- [(X)] Der Zeiger bleibt (fast) unverändert.
- [( )] Der Zeiger geht zurück – die Platte entlädt sich.
*******************************************************
Auch hier werden Elektronen herausgelöst – aber die positive Platte zieht sie sofort wieder an. Die Ladung bleibt erhalten. Licht löst also nur **negative** Ladung von der Platte.
*******************************************************

**c) Glasplatte.** Wieder **Negativ laden**, Quecksilberdampflampe. Schalte die **Glasplatte** zu und klicke **Start**.

- [( )] Die Platte entlädt sich genauso schnell.
- [( )] Die Platte entlädt sich etwas langsamer.
- [(X)] Die Entladung hört (fast) ganz auf.
*******************************************************
Glas lässt sichtbares Licht durch, **schluckt aber das ultraviolette Licht**. Ohne UV-Licht kein Effekt – obwohl es hinter der Glasplatte immer noch hell ist!
*******************************************************

**d) Halogenlampe.** Glasplatte aus, **Negativ laden**. Wähle als Lichtquelle die **Halogenlampe** und klicke **Start**. Eine Halogenlampe leuchtet sehr hell, ihr Licht enthält aber praktisch kein UV.

Was beobachtest du? Die Platte [[ entlädt sich schneller als mit der Hg-Lampe | ( entlädt sich nicht ) | lädt sich positiv auf ]].
*******************************************************
Selbst sehr helles sichtbares Licht löst aus Zink **keine** Elektronen. Es kommt also nicht auf die Helligkeit an, sondern auf die **Art** des Lichts. Merke dir diese Beobachtung – sie wird das Wellenmodell in Schwierigkeiten bringen.
*******************************************************

**e) Abstand.** Quecksilberdampflampe, *Zink, geschmirgelt*, **Negativ laden**. Vergleiche die Entladung bei kleinem und bei großem Abstand. Im Protokoll (Teil B) misst du dazu die Zeit, bis der Ausschlag auf die Hälfte zurückgegangen ist.

- [( )] Bei großem Abstand entlädt sich die Platte schneller.
- [(X)] Bei großem Abstand entlädt sich die Platte langsamer.
- [( )] Ab einem bestimmten Abstand findet überhaupt keine Entladung mehr statt.
*******************************************************
Je weiter die Lampe entfernt ist, desto weniger Licht trifft pro Sekunde auf die Platte und desto **weniger Elektronen** werden pro Sekunde herausgelöst. Die Entladung beginnt aber auch bei großem Abstand sofort.
*******************************************************

**f) Andere Metallplatten.** Quecksilberdampflampe, 20 cm, **Negativ laden**. Teste nacheinander *Zink, oxidiert* und *Stahl* und notiere, was du beobachtest.

*Zink, oxidiert:* [[ entlädt sich schnell | entlädt sich langsam | entlädt sich nicht ]]

*Stahl:* [[ entlädt sich schnell | entlädt sich langsam | entlädt sich nicht ]]

<details>
<summary><b>Deutung zu f) anzeigen</b></summary>

<p>Ob Licht Elektronen herauslösen kann, hängt auch von der <b>Oberfläche</b> ab. Eine Oxidschicht hält die Elektronen stärker fest als blankes Zink – deshalb schmirgelt man die Platte im echten Versuch vor jeder Messung. Auch Stahl (überwiegend Eisen) bindet seine Elektronen etwas stärker als Zink. Wie stark ein Metall seine Elektronen festhält, wirst du in Abschnitt 1.5 als <b>Austrittsarbeit</b> kennenlernen.</p>

</details>

**Lerntagebuch:** Fasse deine Beobachtungen aus a) bis f) in drei Sätzen zusammen.

[[___ ___ ___]]


--{{3}}--
1897 entdeckt Joseph John Thomson in England das Elektron. Kurz darauf zeigt er, dass die Teilchen aus der Zinkplatte genau solche Elektronen sind. Und 1902 untersucht Philipp Lenard in Kiel den Effekt so genau wie niemand zuvor.

**1897/1899 – J. J. Thomson, Cambridge.** Thomson entdeckt das **Elektron** und zeigt, dass die vom Licht herausgelösten Teilchen Elektronen sind. Man nennt sie seitdem **Fotoelektronen**.

**1902 – Philipp Lenard, Kiel.** Lenard misst in einer Vakuumröhre die **Anzahl** und die **Energie** der Fotoelektronen. Sein Ergebnis ist verblüffend: Die Energie der Elektronen hängt *nicht* davon ab, wie hell das Licht ist, sondern von seiner Farbe.

> Lenard erhielt 1905 den Nobelpreis für seine Arbeiten zu Kathodenstrahlen. Später wurde er ein erbitterter Gegner Einsteins und Anhänger einer nationalsozialistischen „Deutschen Physik“ – ein Beispiel dafür, dass auch große Forscher politisch schwer irren können.


<!-- class="merke" -->
> **Äußerer lichtelektrischer Effekt (Fotoeffekt):** Licht kann aus einer Metalloberfläche Elektronen herauslösen. Bei Zink gelingt das nur mit ultraviolettem Licht.


### 1.3 Was sagt das Wellenmodell voraus?

<span class="zeit">8 min</span>

--{{0}}--
Um 1900 sind sich fast alle Physikerinnen und Physiker sicher: Licht ist eine elektromagnetische Welle. Hertz hat es doch gerade bewiesen! Also muss auch der Fotoeffekt mit dem Wellenmodell erklärbar sein. Versetze dich in diese Zeit und überlege, was das Wellenmodell vorhersagt.

Um 1900 gilt als sicher: **Licht ist eine elektromagnetische Welle.** Interferenz und Beugung am Doppelspalt hast du ja selbst schon beobachtet.

Im Wellenmodell stellt man sich vor: Die Lichtwelle bringt die Elektronen im Metall zum Schwingen, wie Wellen ein Boot schaukeln. Wird die Schwingung heftig genug, löst sich das Elektron. Die Energie einer Welle steckt in ihrer **Amplitude** – je heller das Licht, desto mehr Energie trifft pro Sekunde ein.

**Leite die Vorhersagen des Wellenmodells ab.** Wähle jeweils das passende Wort.

1. Je größer die Intensität (Helligkeit) des Lichts, desto [[ kleiner | (größer) | gleich ]] sollte die Bewegungsenergie der herausgelösten Elektronen sein.

2. Auch mit rotem Licht sollten Elektronen herausgelöst werden, wenn das Licht nur [[ (hell genug) | kurz genug | blau genug ]] ist.

3. Bei sehr schwachem Licht sollte es eine [[ ( Wartezeit ) | Beschleunigung | Farbänderung ]] geben, bis ein Elektron genug Energie gesammelt hat.

**Rechenlabor: Wie lange müsste ein Elektron warten?**

Im Wellenmodell verteilt sich die Energie gleichmäßig über die Wellenfront. Ein Atom an der Oberfläche fängt nur den winzigen Teil auf, der auf seine Fläche (etwa $10^{-20}\,\text{m}^2$) fällt. Drücke auf ▶ und verändere danach die Werte.

```js
const P   = 1;                  // Leistung der Lampe in W
const r   = 1;                  // Abstand zur Platte in m
const A   = 1e-20;              // Querschnittsfläche eines Atoms in m²
const W_A = 4.3 * 1.602e-19;    // nötige Energie (Zink: 4,3 eV) in J

const I = P / (4 * Math.PI * r * r);   // Intensität in W/m²
const t = W_A / (I * A);               // Wartezeit in s

`Intensität: ${I.toFixed(3)} W/m²  |  Wartezeit: ${t.toFixed(0)} s ≈ ${(t/60).toFixed(1)} min`
```
<script>@input</script>

Wie viele Minuten müsste das Elektron bei einer 1-W-Lampe in 1 m Abstand ungefähr warten? (ganze Zahl)

<details><summary>Tipp anzeigen</summary><ul><li>Drücke im Rechenlabor auf ▶ und lies den Wert in Minuten ab.</li></ul></details>

[[14]]
<script>
let x = parseFloat("@input".replace(",", "."));
x >= 13 && x <= 16
</script>
*******************************************************
Rund **14 Minuten**! Im Experiment setzt der Fotoeffekt aber praktisch **sofort** ein – Messungen zeigen eine Verzögerung von weniger als einer milliardstel Sekunde.
*******************************************************

**Lerntagebuch:** Schreibe die drei Vorhersagen des Wellenmodells in eigenen Worten auf.

[[___ ___ ___ ___]]


### 1.4 Experiment: Hypothesen prüfen

<span class="zeit">17 min</span>

--{{0}}--
Jetzt wird geprüft. In der Simulation siehst du eine Vakuumröhre, wie Lenard sie benutzte. Links ist eine Metallplatte, auf die Licht fällt. Rechts eine zweite Platte, die die Elektronen auffängt. Das Strommessgerät zählt, wie viele Elektronen ankommen.

**Experiment 2: Fotoeffekt in der Simulation**

Die Simulation zeigt eine Vakuumröhre wie bei Lenard: Licht fällt auf eine Metallplatte, herausgelöste Elektronen fliegen zur Gegenplatte. Das Amperemeter misst, wie viele ankommen.

??[PhET: Fotoelektrischer Effekt](https://phet.colorado.edu/sims/cheerpj/photoelectric/latest/photoelectric.html?simulation=photoelectric&locale=de)

Falls die Simulation hier nicht lädt: [Simulation in neuem Tab öffnen](https://phet.colorado.edu/sims/cheerpj/photoelectric/latest/photoelectric.html?simulation=photoelectric&locale=de). Die Simulation braucht beim ersten Start etwas Zeit.

---

**Auftrag A – Intensität.** Wähle Natrium und eine Wellenlänge von etwa 400 nm. Verändere die Intensität von 0 % bis 100 %.

Was beobachtest du? (Mehrere Antworten möglich)

- [[X]] Mit größerer Intensität werden mehr Elektronen pro Sekunde herausgelöst.
- [[ ]] Mit größerer Intensität fliegen die Elektronen schneller.
- [[X]] Die Geschwindigkeit der Elektronen bleibt gleich.
- [[ ]] Bei kleiner Intensität setzt der Strom erst nach einer Weile ein.
*******************************************************
Die Intensität bestimmt nur die **Anzahl** der Elektronen (also die Stromstärke), nicht ihre Geschwindigkeit. Und der Effekt setzt sofort ein. **Vorhersagen 1 und 3 des Wellenmodells sind widerlegt.**
*******************************************************

**Auftrag B – Wellenlänge.** Stelle 100 % Intensität ein und vergrößere die Wellenlänge langsam von Ultraviolett bis Rot.

Ab welcher Wellenlänge treten bei Natrium **keine** Elektronen mehr aus? (in nm, ungefähr)

<details><summary>Tipp anzeigen</summary><ul><li>Gehe in kleinen Schritten vor und achte auf den Moment, in dem keine Elektronen mehr fliegen.</li><li>Der Wert liegt im grünen Bereich des Spektrums.</li></ul></details>

[[540]]
<script>
let x = parseFloat("@input".replace(",", "."));
x >= 500 && x <= 560
</script>
*******************************************************
Bei etwa **540 nm** (grün) ist Schluss – egal wie hell das Licht ist. Es gibt eine **Grenzwellenlänge** bzw. eine **Grenzfrequenz**. **Vorhersage 2 des Wellenmodells ist widerlegt.**
*******************************************************

**Auftrag C – Material.** Wiederhole Auftrag B mit Zink.

Was stellst du fest?

- [( )] Die Grenzwellenlänge ist für alle Metalle gleich.
- [(X)] Bei Zink braucht man kürzerwelliges Licht (UV) als bei Natrium.
- [( )] Bei Zink treten mit jeder Wellenlänge Elektronen aus.
*******************************************************
Jedes Metall hat eine eigene Grenzwellenlänge. Zink braucht UV-Licht – genau das hat die Glasscheibe im Hallwachs-Versuch blockiert!
*******************************************************

**Auftrag D – Farbe und Energie.** Stelle wieder Natrium ein. Vergleiche die Geschwindigkeit der Elektronen bei 450 nm (blau) und bei 300 nm (UV).

Bei 300 nm sind die Elektronen [[ ( schneller ) | langsamer | gleich schnell ]] als bei 450 nm.
*******************************************************
Je **kürzer die Wellenlänge** (je höher die Frequenz), desto **größer die Bewegungsenergie** der Elektronen.
*******************************************************

---

**Zusammenfassung: Wellenmodell gegen Experiment**

| Vorhersage des Wellenmodells                 | Beobachtung im Experiment                                     |
| -------------------------------------------- | ------------------------------------------------------------- |
| Helleres Licht → schnellere Elektronen       | Helleres Licht → **mehr** Elektronen, gleich schnell          |
| Jede Farbe wirkt, wenn sie hell genug ist    | Unterhalb einer **Grenzfrequenz** gar kein Effekt             |
| Bei schwachem Licht Wartezeit                | Effekt setzt **sofort** ein                                   |
| Energie hängt nicht von der Farbe ab         | Energie der Elektronen wächst mit der **Frequenz**            |

<!-- class="merke" -->
> Das Wellenmodell des Lichts **versagt** beim Fotoeffekt. Es braucht ein neues Modell.


### 1.5 Einsteins kühne Idee (1905)

<span class="zeit">10 min</span>

--{{0}}--
Bern, 1905. Ein 26-jähriger Angestellter des Patentamts reicht einen Aufsatz ein. Sein Name ist Albert Einstein. Er greift eine Idee von Max Planck auf, die selbst Planck nur für einen Rechentrick hielt.

**1900 – Max Planck, Berlin.** Planck untersucht die Strahlung heißer Körper. Eine passende Formel findet er nur mit einem Trick: Energie wird nicht stetig, sondern in kleinen **Paketen** abgegeben. Die Größe eines Pakets ist

$$E = h \cdot f \qquad h = 6{,}626 \cdot 10^{-34}\,\text{J}\cdot\text{s}$$

Dabei ist $f$ die Frequenz und $h$ eine neue Naturkonstante, das **Plancksche Wirkungsquantum**. Planck selbst glaubt nicht, dass das Licht wirklich aus Paketen besteht.

--{{1}}--
Einstein nimmt die Pakete ernst. Seine Idee: Licht selbst besteht aus Energieportionen. Wir nennen sie heute Photonen. Und jedes Photon gibt seine ganze Energie an genau ein Elektron ab.

**1905 – Albert Einstein, Bern.** Einstein schlägt vor: **Licht besteht aus Energieportionen**, heute **Photonen** genannt.

* Jedes Photon trägt die Energie $E_{Ph} = h \cdot f$.
* Ein Photon gibt seine **gesamte** Energie an **ein einziges** Elektron ab – ganz oder gar nicht.
* Um das Metall zu verlassen, muss das Elektron die **Austrittsarbeit** $W_A$ aufbringen. Sie hängt vom Metall ab.
* Was übrig bleibt, ist Bewegungsenergie.

<div class="lp-fig"><svg viewBox="0 0 360 200" role="img" style="font-family:sans-serif;max-width:560px;width:100%"><line x1="40" y1="180" x2="40" y2="25" stroke="#555a70" stroke-width="1.5" stroke-linecap="round" /><polygon points="40,20 35.5,29 44.5,29" fill="#555a70"/><text x="46" y="26" text-anchor="start" fill="#555a70" font-size="12" font-weight="400">Energie</text><rect x="90" y="60" width="80" height="40" rx="0" fill="none" stroke="#5b3df5" stroke-width="2"/><rect x="90" y="100" width="80" height="80" rx="0" fill="#555a70" stroke="none" stroke-width="2"/><text x="130" y="84" text-anchor="middle" fill="#1d1f2e" font-size="14" font-weight="600">E_kin</text><text x="130" y="145" text-anchor="middle" fill="#ffffff" font-size="14" font-weight="600">W_A</text><line x1="80" y1="60" x2="80" y2="180" stroke="#1d1f2e" stroke-width="1.5" stroke-linecap="round" /><line x1="76" y1="60" x2="84" y2="60" stroke="#1d1f2e" stroke-width="1.5" stroke-linecap="round" /><line x1="76" y1="180" x2="84" y2="180" stroke="#1d1f2e" stroke-width="1.5" stroke-linecap="round" /><text x="72" y="124" text-anchor="end" fill="#1d1f2e" font-size="15" font-weight="700">h·f</text><text x="186" y="78" text-anchor="start" fill="#1d1f2e" font-size="12" font-weight="400">Rest: Bewegungsenergie</text><text x="186" y="94" text-anchor="start" fill="#555a70" font-size="12" font-weight="400">des Elektrons</text><text x="186" y="136" text-anchor="start" fill="#1d1f2e" font-size="12" font-weight="400">Austrittsarbeit:</text><text x="186" y="152" text-anchor="start" fill="#555a70" font-size="12" font-weight="400">abhängig vom Metall</text><line x1="178" y1="80" x2="172" y2="80" stroke="#555a70" stroke-width="1" stroke-linecap="round" /><line x1="178" y1="140" x2="172" y2="140" stroke="#555a70" stroke-width="1" stroke-linecap="round" /></svg></div>

**Energiebilanz (Einstein-Gleichung):**

$$h \cdot f = W_A + E_{kin}$$


--{{2}}--
Jetzt prüfe selbst, ob Einsteins Modell alle Beobachtungen erklärt. Ordne jeder Beobachtung die passende Erklärung zu.

**Erklärt Einsteins Modell die Beobachtungen?** Wähle jeweils die passende Erklärung.

Helleres Licht löst mehr Elektronen aus, aber nicht schnellere, weil …
[[ jedes Photon mehr Energie hat | ( mehr Photonen pro Sekunde ankommen, jedes mit gleicher Energie ) | die Austrittsarbeit sinkt ]]

Unterhalb der Grenzfrequenz passiert nichts, weil …
[[ zu wenige Photonen ankommen | ( die Energie eines einzelnen Photons kleiner als W_A ist ) | das Licht reflektiert wird ]]

Der Effekt setzt sofort ein, weil …
[[ ( ein einzelnes Photon seine Energie auf einmal abgibt ) | das Elektron schon vorher schwingt | das Metall sich erwärmt ]]


**Rechenlabor: Photonenenergie.** Ändere die Wellenlänge und das Metall und drücke ▶.

```js
const lambda = 400e-9;   // Wellenlänge in m (400 nm) – ändere mich!
const W_A    = 2.3;      // Austrittsarbeit in eV (Natrium 2,3 · Zink 4,3)

const h = 6.626e-34, c = 3e8, e = 1.602e-19;
const f    = c / lambda;          // Frequenz in Hz
const E_Ph = h * f / e;           // Photonenenergie in eV
const E_kin = E_Ph - W_A;

E_kin > 0
  ? `f = ${f.toExponential(2)} Hz | E_Ph = ${E_Ph.toFixed(2)} eV | E_kin = ${E_kin.toFixed(2)} eV`
  : `f = ${f.toExponential(2)} Hz | E_Ph = ${E_Ph.toFixed(2)} eV | kein Elektron tritt aus!`
```
<script>@input</script>

**Aufgabe 1.** Welche Energie hat ein Photon mit 400 nm Wellenlänge? (in eV, eine Nachkommastelle)

<details><summary>Tipp anzeigen</summary><ul><li>E = h · f = h·c/λ, danach durch 1,602 · 10⁻¹⁹ teilen, um eV zu erhalten.</li></ul></details>

[[3,1]]
<script>
let x = parseFloat("@input".replace(",", "."));
x >= 3.0 && x <= 3.2
</script>
*******************************************************
$E = \dfrac{6{,}626\cdot 10^{-34}\,\text{Js} \cdot 3\cdot 10^{8}\,\text{m/s}}{400\cdot 10^{-9}\,\text{m}} \approx 4{,}97 \cdot 10^{-19}\,\text{J} \approx 3{,}1\,\text{eV}$
*******************************************************

**Aufgabe 2.** Dieses Photon trifft auf Natrium ($W_A = 2{,}3\,\text{eV}$). Welche Bewegungsenergie hat das Elektron höchstens? (in eV)

<details><summary>Tipp anzeigen</summary><ul><li>Nutze die Energiebilanz: E_kin = h · f - W_A.</li></ul></details>

[[0,8]]
<script>
let x = parseFloat("@input".replace(",", "."));
x >= 0.7 && x <= 0.9
</script>
*******************************************************
$E_{kin} = 3{,}1\,\text{eV} - 2{,}3\,\text{eV} = 0{,}8\,\text{eV}$
*******************************************************

**Aufgabe 3.** Berechne die Grenzwellenlänge von Zink ($W_A = 4{,}3\,\text{eV}$). (in nm, ganze Zahl)

<details><summary>Tipp anzeigen</summary><ul><li>An der Grenze ist E_kin = 0, also h · f_G = W_A.</li><li>λ_G = h·c/W_A – rechne W_A vorher in Joule um.</li></ul></details>

[[288]]
<script>
let x = parseFloat("@input".replace(",", "."));
x >= 280 && x <= 295
</script>
*******************************************************
$\lambda_G = \dfrac{h \cdot c}{W_A} = \dfrac{6{,}626\cdot10^{-34} \cdot 3\cdot10^{8}}{4{,}3 \cdot 1{,}602\cdot10^{-19}}\,\text{m} \approx 288\,\text{nm}$ – also ultraviolett. Das erklärt den Hallwachs-Versuch: Glasplatte und Halogenlampe liefern kein UV-Licht, also auch keine Fotoelektronen.
*******************************************************


--{{4}}--
Einsteins Idee war so radikal, dass ihr zunächst kaum jemand glaubte. Erst Robert Millikans sorgfältige Messungen bis 1916 bestätigten sie. 1921 erhielt Einstein den Nobelpreis – ausdrücklich für die Erklärung des Fotoeffekts, nicht für die Relativitätstheorie.

**Wie ging es weiter?** Einsteins Lichtquanten wurden zunächst kaum akzeptiert – zu gut war das Wellenmodell bei Interferenz und Beugung bestätigt. Der Amerikaner **Robert Millikan** wollte die Idee widerlegen und maß jahrelang. 1916 musste er feststellen: Einsteins Gleichung stimmt exakt. **1921** erhielt Einstein den **Nobelpreis für Physik** – für die Deutung des Fotoeffekts.

<!-- class="merke" -->
> **Photonenmodell des Lichts:** Licht gibt seine Energie in Portionen $E = h \cdot f$ ab (Photonen). Beim Fotoeffekt überträgt ein Photon seine ganze Energie auf ein Elektron:
>
> $$h \cdot f = W_A + E_{kin} \qquad f_G = \frac{W_A}{h}$$
>
> Die **Intensität** bestimmt die **Anzahl** der Photonen, die **Frequenz** die **Energie** eines Photons.



### 1.6 Anwendungen

<span class="zeit">5 min</span>

--{{0}}--
Zurück zum Nachtsichtgerät vom Anfang. Jetzt kannst du verstehen, wie es funktioniert. Und du wirst sehen, dass der Fotoeffekt in vielen weiteren Geräten steckt.

**Zurück zum Nachtsichtgerät**

<div class="lp-fig"><svg viewBox="0 0 360 195" role="img" style="font-family:sans-serif;max-width:560px;width:100%"><path d="M10.0 70.0L11.4 73.3L13.7 71.8L16.4 68.7L18.2 69.7L19.4 73.9L21.2 75.0L23.9 71.9L26.3 70.4L27.6 73.7L29.0 77.0L31.3 75.5L34.0 72.4L35.8 73.4L37.0 77.6L38.8 78.7L41.5 75.5L43.9 74.0L45.2 77.3L46.6 80.6L48.9 79.2L51.6 76.0L53.5 77.1L54.6 81.3L56.5 82.3" fill="none" stroke="#5b3df5" stroke-width="1.5" stroke-linecap="round"/><path d="M10.0 100.0L12.1 102.9L14.0 100.9L15.9 97.2L17.9 97.7L20.1 101.5L22.1 102.1L23.9 98.4L25.9 96.4L28.0 99.3L30.1 102.1L32.0 100.1L33.9 96.4L35.9 97.0L38.1 100.8L40.1 101.3L41.9 97.6L43.8 95.6L46.0 98.5L48.1 101.4L50.0 99.4L51.9 95.7L53.9 96.2L56.0 100.0L58.1 100.6" fill="none" stroke="#5b3df5" stroke-width="1.5" stroke-linecap="round"/><text x="30" y="130" text-anchor="middle" fill="#555a70" font-size="11" font-weight="400">Photonen</text><rect x="60" y="50" width="10" height="80" rx="0" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="65" y="146" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">Foto-</text><text x="65" y="160" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">kathode</text><circle cx="94" cy="78" r="7" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="94" y="82.5" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">−</text><circle cx="94" cy="104" r="7" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="94" y="108.5" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">−</text><line x1="102" y1="90" x2="123" y2="90" stroke="#1d1f2e" stroke-width="1.5" stroke-linecap="round" /><polygon points="128,90 119,85.5 119,94.5" fill="#1d1f2e"/><rect x="132" y="50" width="80" height="80" rx="0" fill="none" stroke="#1d1f2e" stroke-width="1.5"/><line x1="140" y1="56" x2="146" y2="124" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><line x1="149" y1="56" x2="155" y2="124" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><line x1="158" y1="56" x2="164" y2="124" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><line x1="167" y1="56" x2="173" y2="124" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><line x1="176" y1="56" x2="182" y2="124" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><line x1="185" y1="56" x2="191" y2="124" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><line x1="194" y1="56" x2="200" y2="124" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><line x1="203" y1="56" x2="209" y2="124" stroke="#555a70" stroke-width="1.2" stroke-linecap="round" /><text x="172" y="146" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">Mikrokanal-</text><text x="172" y="160" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">platte</text><circle cx="232" cy="62" r="7" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="232" y="66.5" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">−</text><circle cx="232" cy="76" r="7" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="232" y="80.5" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">−</text><circle cx="232" cy="90" r="7" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="232" y="94.5" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">−</text><circle cx="232" cy="104" r="7" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="232" y="108.5" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">−</text><circle cx="232" cy="118" r="7" fill="#5b3df5" stroke="none" stroke-width="2"/><text x="232" y="122.5" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">−</text><rect x="252" y="50" width="12" height="80" fill="#7bd88f" stroke="#1d1f2e" stroke-width="1.5"/><text x="258" y="146" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">Leucht-</text><text x="258" y="160" text-anchor="middle" fill="#1d1f2e" font-size="12" font-weight="400">schirm</text><line x1="270" y1="90" x2="301" y2="90" stroke="#1d1f2e" stroke-width="2.5" stroke-linecap="round" /><polygon points="306,90 297,85.5 297,94.5" fill="#1d1f2e"/><ellipse cx="326" cy="90" rx="16" ry="10" fill="none" stroke="#1d1f2e" stroke-width="2"/><circle cx="324" cy="90" r="5" fill="#1d1f2e"/><text x="172" y="186" text-anchor="middle" fill="#555a70" font-size="11" font-weight="400">ein Elektron löst eine Lawine weiterer Elektronen aus</text></svg></div>

1. Photonen lösen an der **Fotokathode** Elektronen aus (äußerer Fotoeffekt).
2. In der **Mikrokanalplatte** schlägt jedes Elektron weitere Elektronen heraus – eine Elektronenlawine.
3. Die Elektronen treffen auf einen **Leuchtschirm** und erzeugen ein helles Bild.

Die Kathode hat eine sehr **kleine Austrittsarbeit** (etwa 1,4 eV).

Bis zu welcher Wellenlänge reagiert eine solche Kathode? 

- [( )] etwa 290 nm (UV)
- [( )] etwa 540 nm (grün)
- [(X)] etwa 890 nm (nahes Infrarot)
*******************************************************
$\lambda_G = \dfrac{h \cdot c}{W_A} \approx 890\,\text{nm}$. Das Gerät nutzt also auch unsichtbares infrarotes Restlicht des Nachthimmels. Eine Zinkkathode wäre nachts nutzlos.
*******************************************************

**Weitere Anwendungen**

| Gerät                          | Wo?                                          | Effekt                 |
| ------------------------------ | -------------------------------------------- | ---------------------- |
| Fotomultiplier (Sekundärelektronenvervielfacher) | Neutrino-Detektoren, medizinische Bildgebung (PET) | äußerer Fotoeffekt |
| Fotoelektronenspektroskopie    | Materialforschung: Welche Atome sitzen an einer Oberfläche? | äußerer Fotoeffekt |
| Solarzelle                     | Photovoltaik                                 | innerer Fotoeffekt     |
| Kamerasensor, Lichtschranke    | Smartphone, Aufzugtür                        | innerer Fotoeffekt     |

> **Innerer Fotoeffekt:** In Halbleitern lösen Photonen Elektronen nicht aus dem Material heraus, sondern machen sie *im* Material beweglich. Auch dafür braucht jedes Photon eine Mindestenergie – deshalb kann eine Silizium-Solarzelle Infrarotlicht oberhalb von etwa 1100 nm nicht nutzen.


### 1.7 Abschluss und Selbstcheck

<span class="zeit">5 min</span>

**Unser Zeitstrahl wächst**

Das sind die Meilensteine, die du in Kapitel 1 kennengelernt hast – neue Einträge sind hervorgehoben. Fahre mit der Maus über das Band oder klicke eine Linie bzw. einen Eintrag an: Erklärung und Skizze öffnen sich. In jedem weiteren Kapitel kommen neue Einträge hinzu.

<iframe src="https://waselias.github.io/LiaScriptQuantenphysik/zeitstrahl/index.html?kapitel=1" style="width: 100%; height: 760px; border: 0; border-radius: 8px;" title="Zeitstrahl der Quantenphysik"></iframe>

Falls der Zeitstrahl hier nicht angezeigt wird: [Zeitstrahl in neuem Tab öffnen](https://waselias.github.io/LiaScriptQuantenphysik/zeitstrahl/index.html?kapitel=1)

<!-- Für spätere Kapitel diesen Block kopieren und kapitel=1 durch die Kapitelnummer ersetzen.
     Welche Einträge zu welchem Kapitel gehören, steht in zeitstrahl/index.html (const KAP). -->

**Selbstcheck**

Welche Aussagen sind richtig? (Mehrere Antworten möglich)

- [[X]] Die Energie eines Photons hängt nur von der Frequenz des Lichts ab.
- [[ ]] Mit sehr hellem rotem Licht kann man aus jedem Metall Elektronen lösen.
- [[X]] Verdoppelt man die Intensität, verdoppelt sich die Anzahl der Fotoelektronen.
- [[ ]] Die Austrittsarbeit ist für alle Metalle gleich.
- [[X]] Das Wellenmodell kann die Grenzfrequenz nicht erklären.
*******************************************************
Wenn du hier alles richtig hast: stark! Bei Fehlern gehe noch einmal zu Abschnitt 1.4 und 1.5 zurück.
*******************************************************

**Wie sicher fühlst du dich?**

[(sicher)(eher sicher)(unsicher)]
[                                ] Ich kann den Fotoeffekt beschreiben.
[                                ] Ich kann erklären, warum das Wellenmodell versagt.
[                                ] Ich kann die Energiebilanz aufstellen und damit rechnen.

**Lerntagebuch: Zurück zur Leitfrage**

Erkläre in 3–4 Sätzen, was an der Fotokathode eines Nachtsichtgeräts passiert. Verwende die Begriffe *Photon*, *Austrittsarbeit* und *Grenzfrequenz*.

[[___ ___ ___ ___ ___]]

**Hausaufgabe**

Übertrage den Merkkasten aus 1.5 und die Tabelle „Wellenmodell gegen Experiment“ aus 1.4 in dein Heft.


### 1.8 Für Schnelle: Millikans Messung

<span class="zeit">optional</span>

--{{0}}--
Wie hat Millikan Einsteins Gleichung geprüft? Er hat die Energie der Elektronen gemessen, indem er sie gegen eine elektrische Spannung anlaufen ließ. Genau diese Messung machst du in einer der nächsten Stunden selbst.

**Die Gegenfeldmethode.** Millikan ließ die Fotoelektronen gegen eine elektrische Spannung $U_G$ anlaufen. Er erhöhte sie so lange, bis kein Elektron mehr die Gegenplatte erreichte. Dann gilt $e \cdot U_G = E_{kin}$, und aus der Einstein-Gleichung wird

$$U_G = \frac{h}{e} \cdot f - \frac{W_A}{e}$$

Trägt man $U_G$ über $f$ auf, erhält man eine **Gerade mit der Steigung $h/e$**.

**Beispieldaten** (realistische Übungswerte, keine echte Messung):

| Hg-Linie  | $\lambda$ in nm | $U_G$ in V |
| --------- | --------------- | ---------- |
| UV        | 365             | 1,48       |
| violett   | 405             | 1,17       |
| blau      | 436             | 0,93       |
| grün      | 546             | 0,38       |
| gelb      | 578             | 0,24       |

```js
// Beispieldaten: Wellenlängen in nm und Gegenspannungen in V
const lambda = [365, 405, 436, 546, 578];
const U      = [1.48, 1.17, 0.93, 0.38, 0.24];
const c = 3e8, e = 1.602e-19;

const f = lambda.map(l => c / (l * 1e-9));
// lineare Regression U = m·f + b
const n = f.length;
const mf = f.reduce((a, x) => a + x, 0) / n;
const mU = U.reduce((a, x) => a + x, 0) / n;
let sxy = 0, sxx = 0;
for (let i = 0; i < n; i++) { sxy += (f[i] - mf) * (U[i] - mU); sxx += (f[i] - mf) ** 2; }
const m = sxy / sxx;
const b = mU - m * mf;

`Steigung h/e = ${m.toExponential(3)} V·s  |  h = ${(m * e).toExponential(3)} J·s  |  W_A = ${(-b).toFixed(2)} eV`
```
<script>@input</script>

Welchen Wert für $h$ liefern die Beispieldaten? (Angabe in $10^{-34}\,\text{J·s}$, eine Nachkommastelle)

<details><summary>Tipp anzeigen</summary><ul><li>Drücke im Rechenfeld auf ▶ und lies den Wert für h ab.</li></ul></details>

[[6,6]]
<script>
let x = parseFloat("@input".replace(",", "."));
x >= 6.3 && x <= 6.9
</script>
*******************************************************
Etwa $6{,}6 \cdot 10^{-34}\,\text{J·s}$ – sehr nah am Literaturwert $6{,}626 \cdot 10^{-34}\,\text{J·s}$. Die Austrittsarbeit des Kathodenmaterials liegt bei etwa 1,9 eV.
*******************************************************

**Ausblick.** In Kapitel 2 misst du selbst mit einer echten Fotozelle und den Linien einer Quecksilberdampflampe.

<!-- ============================================================
     Hier folgen weitere Kapitel, z. B.:
     ## Kapitel 2: Das Plancksche Wirkungsquantum messen
     ### 2.1 ...
     ============================================================ -->

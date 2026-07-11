<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Leseverstehen - KI ersetzt erste Burojobs</title>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: #ffffff; color: #111827; font-size: 15px; line-height: 1.6; }
.topbar { position: sticky; top: 0; z-index: 50; background: #ffffff; border-bottom: 1px solid #e5e7eb; padding: 0 20px; height: 54px; display: flex; align-items: center; justify-content: space-between; gap: 12px; }
.topbar-left { display: flex; align-items: center; gap: 10px; min-width: 0; flex: 1; }
.chip { background: #2563eb; color: #fff; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; padding: 3px 8px; border-radius: 4px; flex-shrink: 0; }
.topbar-title { font-size: 14px; font-weight: 600; color: #374151; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.progress-wrap { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
.progress-track { width: 100px; height: 4px; background: #e5e7eb; border-radius: 99px; overflow: hidden; }
.progress-fill { height: 100%; background: #2563eb; border-radius: 99px; width: 0%; transition: width 0.3s; }
.progress-text { font-size: 12px; font-weight: 600; color: #9ca3af; white-space: nowrap; }
.page { max-width: 720px; margin: 0 auto; padding: 28px 20px 60px; }
.text-block { border: 1px solid #e5e7eb; border-radius: 12px; padding: 24px; margin-bottom: 32px; background: #f9fafb; }
.text-tag { font-size: 11px; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; color: #2563eb; display: block; margin-bottom: 10px; }
.article-title { font-size: 22px; font-weight: 700; line-height: 1.25; color: #111827; margin-bottom: 6px; }
.article-source { font-size: 12px; color: #9ca3af; margin-bottom: 18px; padding-bottom: 16px; border-bottom: 1px solid #e5e7eb; }
.article-body p { margin-bottom: 14px; color: #374151; font-size: 14px; line-height: 1.75; }
.article-body p:last-child { margin-bottom: 0; }
.divider { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; color: #9ca3af; font-size: 11px; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; }
.divider::after { content: ''; flex: 1; height: 1px; background: #e5e7eb; }
.hint { background: #eff6ff; border: 1px solid #bfdbfe; border-radius: 8px; padding: 12px 16px; font-size: 13px; color: #1d4ed8; margin-bottom: 24px; line-height: 1.5; }
.q-card { border: 1px solid #e5e7eb; border-radius: 12px; padding: 20px; margin-bottom: 16px; background: #ffffff; transition: border-color 0.2s; }
.q-card.has-answer { border-color: #93c5fd; }
.q-num { font-size: 11px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: #2563eb; margin-bottom: 6px; }
.q-text { font-size: 15px; font-weight: 600; color: #111827; margin-bottom: 14px; line-height: 1.4; }
.options { display: flex; flex-direction: column; gap: 8px; }
.opt { display: flex; align-items: center; gap: 10px; width: 100%; padding: 10px 14px; background: #ffffff; border: 1.5px solid #e5e7eb; border-radius: 8px; cursor: pointer; text-align: left; font-family: inherit; font-size: 14px; color: #374151; line-height: 1.4; transition: background 0.15s, border-color 0.15s; -webkit-tap-highlight-color: transparent; }
.opt:hover { background: #eff6ff; border-color: #2563eb; }
.opt.selected { background: #eff6ff; border-color: #2563eb; }
.opt.r-correct { background: #f0fdf4; border-color: #16a34a; cursor: default; }
.opt.r-wrong   { background: #fef2f2; border-color: #dc2626; cursor: default; }
.opt.r-missed  { background: #fefce8; border-color: #d97706; cursor: default; }
.opt.r-dim     { opacity: 0.45; cursor: default; }
.opt-letter { width: 28px; height: 28px; min-width: 28px; border-radius: 6px; background: #f3f4f6; display: flex; align-items: center; justify-content: center; font-size: 12px; font-weight: 700; color: #6b7280; flex-shrink: 0; transition: background 0.15s, color 0.15s; }
.opt.selected  .opt-letter { background: #2563eb; color: #fff; }
.opt.r-correct .opt-letter { background: #16a34a; color: #fff; }
.opt.r-wrong   .opt-letter { background: #dc2626; color: #fff; }
.opt.r-missed  .opt-letter { background: #d97706; color: #fff; }
.opt-text { flex: 1; }
.opt-icon { font-size: 14px; flex-shrink: 0; width: 16px; text-align: center; }
.q-fb { margin-top: 10px; font-size: 13px; font-weight: 600; display: none; }
.q-fb.show    { display: block; }
.q-fb.ok      { color: #16a34a; }
.q-fb.partial { color: #d97706; }
.q-fb.bad     { color: #dc2626; }
.actions { display: flex; gap: 10px; margin-top: 28px; padding-top: 24px; border-top: 1px solid #e5e7eb; flex-wrap: wrap; }
.btn { font-family: inherit; font-size: 14px; font-weight: 600; padding: 10px 22px; border-radius: 8px; border: none; cursor: pointer; transition: opacity 0.15s, transform 0.1s; -webkit-tap-highlight-color: transparent; }
.btn:active { transform: scale(0.97); }
.btn:disabled { opacity: 0.35; cursor: default; }
.btn-blue { background: #2563eb; color: #ffffff; }
.btn-gray { background: #f3f4f6; color: #374151; border: 1px solid #e5e7eb; }
.legend { display: none; flex-wrap: wrap; gap: 8px 20px; margin-top: 20px; font-size: 12px; color: #6b7280; }
.legend.show { display: flex; }
.legend-item { display: flex; align-items: center; gap: 6px; }
.dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }

.student-card { border: 1px solid #e5e7eb; border-radius: 12px; padding: 18px; margin-bottom: 20px; background: #ffffff; }
.student-title { font-size: 14px; font-weight: 700; color: #111827; margin-bottom: 12px; }
.student-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.field-label { display: block; font-size: 12px; font-weight: 600; color: #374151; margin-bottom: 5px; }
.field-input { width: 100%; padding: 10px 12px; border: 1.5px solid #d1d5db; border-radius: 8px; font: inherit; font-size: 14px; color: #111827; background: #ffffff; outline: none; }
.field-input:focus { border-color: #2563eb; box-shadow: 0 0 0 3px rgba(37,99,235,0.10); }
.privacy-note { margin-top: 10px; font-size: 11px; line-height: 1.45; color: #6b7280; }
.send-status { display: none; width: 100%; margin-top: 10px; font-size: 13px; font-weight: 600; }
.send-status.show { display: block; }
.send-status.ok { color: #16a34a; }
.send-status.warn { color: #d97706; }
.send-status.bad { color: #dc2626; }
@media (max-width: 600px) { .student-grid { grid-template-columns: 1fr; } }

@media (max-width: 480px) { .btn { width: 100%; text-align: center; } .actions { flex-direction: column; } .progress-track { width: 70px; } .article-title { font-size: 18px; } }
</style>
</head>
<body>

<div class="topbar">
  <div class="topbar-left">
    <span class="chip">B2/C1</span>
    <span class="topbar-title">Leseverstehen &mdash; K&uuml;nstliche Intelligenz ersetzt erste B&uuml;rojobs</span>
  </div>
  <div class="progress-wrap">
    <div class="progress-track"><div class="progress-fill" id="pbar"></div></div>
    <span class="progress-text" id="plabel">0 / 9</span>
  </div>
</div>

<div class="page">

  <div class="text-block">
    <span class="text-tag">Lesetext &middot; Aufgabe 35</span>
    <h1 class="article-title">K&uuml;nstliche Intelligenz ersetzt erste B&uuml;rojobs &ndash; und das ist erst der Anfang</h1>
    <p class="article-source">Handelsblatt, 3. Juni 2024 (gek&uuml;rzt und bearbeitet)</p>
    <div class="article-body">
      <p>Es begann, wie viele technologische Umw&auml;lzungen beginnen: leise, fast unbemerkt, am Rand des Bewusstseins. W&auml;hrend die &ouml;ffentliche Debatte &uuml;ber k&uuml;nstliche Intelligenz noch von Science-Fiction-Szenarien und abstrakten Zukunftsvisionen gepr&auml;gt war, haben Unternehmen l&auml;ngst begonnen, KI-Systeme in ihren B&uuml;roalltag zu integrieren. Texte werden zusammengefasst, E-Mails entworfen, Daten analysiert, Berichte erstellt &ndash; T&auml;tigkeiten, f&uuml;r die fr&uuml;her gut ausgebildete Sachbearbeiter, Analysten oder Assistenten ben&ouml;tigt wurden, erledigt Software heute in Sekunden. Was lange wie eine ferne Bedrohung wirkte, ist f&uuml;r viele B&uuml;roangestellte Gegenwartsrealit&auml;t geworden.</p>
      <p>Der Prozess der Automatisierung ist dabei kein pl&ouml;tzlicher Einschnitt, sondern ein schleichender Wandel. Gro&szlig;konzerne wie IBM haben bereits angek&uuml;ndigt, Tausende von Stellen im Bereich Personalverwaltung und Backoffice nicht mehr nachzubesetzen, weil KI diese Aufgaben &uuml;bernehmen kann. Goldman Sachs ver&ouml;ffentlichte eine Studie, laut der weltweit bis zu 300 Millionen Vollzeitstellen durch Automatisierung teilweise oder vollst&auml;ndig ersetzt werden k&ouml;nnten. Besonders betroffen sind dabei T&auml;tigkeiten mit klar definierten, wiederholbaren Aufgaben: Dateneingabe, Dokumentenpr&uuml;fung, Routinekorrespondenz, einfache Buchf&uuml;hrung. Es sind genau jene Einstiegspositionen, &uuml;ber die viele Berufsanf&auml;nger traditionell den Weg ins Unternehmen gefunden haben.</p>
      <p>Auf der anderen Seite versprechen Bef&uuml;rworter des technologischen Wandels erhebliche Produktivit&auml;tszuw&auml;chse. Wer fr&uuml;her einen Arbeitstag damit verbrachte, Protokolle zu tippen oder Tabellen manuell zu pflegen, kann sich dank KI-Unterst&uuml;tzung auf anspruchsvollere, kreativere Aufgaben konzentrieren. Eine Untersuchung des Massachusetts Institute of Technology (MIT) aus dem Jahr 2023 zeigte, dass B&uuml;robesch&auml;ftigte, die KI-Werkzeuge nutzten, ihre Aufgaben im Schnitt 40 Prozent schneller erledigten als Kollegen ohne solche Hilfsmittel. F&uuml;r Unternehmen bedeutet das: weniger Kosten, mehr Output, gro&szlig;e Wettbewerbsvorteile. F&uuml;r Arbeitnehmer bedeutet es potenziell mehr Freiraum &ndash; aber nur dann, wenn die freiwerdende Zeit tats&auml;chlich f&uuml;r h&ouml;herwertige T&auml;tigkeiten genutzt wird.</p>
      <p>Doch die Angst vor dem Jobverlust ist real und wird von Experten ernst genommen. Besonders unter j&uuml;ngeren Arbeitnehmern ist die Unsicherheit gro&szlig;. Wer gerade sein Studium abgeschlossen hat und nun feststellt, dass die Praktikantenstelle, auf die er gehofft hatte, ersatzlos gestrichen wurde, erlebt den Wandel nicht als abstrakten Fortschritt, sondern als pers&ouml;nliche Bedrohung. Psychologen berichten von zunehmendem Stress und Orientierungslosigkeit unter Berufseinsteigern, die sich fragen, welche F&auml;higkeiten in zehn Jahren noch gefragt sein werden. Gewerkschaften fordern gesetzliche Regelungen, die den Einsatz von KI im Personalbereich transparenter machen und Arbeitnehmer vor unkontrollierter Automatisierung sch&uuml;tzen sollen.</p>
      <p>Die optimistischere Lesart des Wandels verweist auf die Entstehung neuer Berufe. So wie die Industrialisierung zwar handwerkliche T&auml;tigkeiten verdr&auml;ngte, aber gleichzeitig Millionen neuer Stellen in Fabriken, im Handel und in der Verwaltung schuf, so soll auch die KI-Revolution neue Berufsfelder hervorbringen. KI-Trainer, Prompt-Ingenieure, Datenethiker, Algorithmus-Pr&uuml;fer &ndash; das sind Berufsbilder, die vor wenigen Jahren noch nicht existierten. Das McKinsey Global Institute sch&auml;tzt, dass bis 2030 weltweit bis zu 97 Millionen neue Stellen entstehen k&ouml;nnten, die spezifisch auf die Zusammenarbeit zwischen Mensch und Maschine ausgerichtet sind. Ob diese Prognose zutrifft, h&auml;ngt jedoch entscheidend davon ab, ob Gesellschaften es schaffen, ihre Arbeitskr&auml;fte rechtzeitig umzuqualifizieren.</p>
      <p>Genau hier liegt die gro&szlig;e Herausforderung f&uuml;r das Bildungssystem. Schulen und Universit&auml;ten wurden &uuml;ber Jahrzehnte darauf ausgerichtet, Absolventinnen und Absolventen f&uuml;r Berufe auszubilden, die heute teilweise bereits im Verschwinden begriffen sind. W&auml;hrend KI-Kompetenz, kritisches Denken und die F&auml;higkeit zur interdisziplin&auml;ren Probleml&ouml;sung immer wichtiger werden, vermitteln viele Bildungsinstitutionen noch immer Inhalte und Methoden, die an den tats&auml;chlichen Anforderungen des Arbeitsmarkts vorbeigehen. Experten fordern eine grundlegende Reform der Lehrpl&auml;ne: weniger Auswendiglernen, mehr analytisches Denken; weniger fachliche Spezialisierung auf engen Gebieten, mehr Anpassungsf&auml;higkeit und lebenslange Lernbereitschaft.</p>
      <p>Am Ende steht eine Frage, die keine KI beantworten kann: Wie wollen wir als Gesellschaft mit dem Wandel umgehen? Technologischer Fortschritt war noch nie aufzuhalten &ndash; das zeigt die Geschichte. Aber seine Folgen waren immer gestaltbar. Ob die KI-Revolution zu mehr Wohlstand f&uuml;r alle f&uuml;hrt oder die Ungleichheit vertieft, h&auml;ngt nicht von den Algorithmen ab, sondern von den politischen, bildungspolitischen und wirtschaftlichen Entscheidungen, die jetzt getroffen werden. Die Zeit daf&uuml;r ist knapp &ndash; und die Debatte dar&uuml;ber &uuml;berf&auml;llig.</p>
    </div>
  </div>

  <div class="divider">Aufgaben 36&ndash;44</div>

  <div class="hint">
    <strong>Hinweis:</strong> Bei jeder Aufgabe kann eine, mehrere oder alle Antwortm&ouml;glichkeiten richtig sein. W&auml;hlen Sie alle zutreffenden Antworten aus.
  </div>


  <div class="student-card">
    <div class="student-title">Teilnehmerdaten</div>
    <div class="student-grid">
      <div>
        <label class="field-label" for="studentName">Vor- und Nachname</label>
        <input class="field-input" id="studentName" type="text" autocomplete="name" placeholder="Max Mustermann">
      </div>
      <div>
        <label class="field-label" for="studentEmail">E-Mail</label>
        <input class="field-input" id="studentEmail" type="email" autocomplete="email" placeholder="name@example.com">
      </div>
    </div>
    <div class="privacy-note">Mit dem Prüfen der Antworten wird das Ergebnis zur Auswertung übermittelt.</div>
  </div>

  <div id="qbox"></div>

  <div class="actions">
    <button class="btn btn-blue" id="btnCheck" onclick="checkAll()">Antworten pr&uuml;fen</button>
    <button class="btn btn-gray" onclick="resetAll()">Zur&uuml;cksetzen</button>
  </div>

  <div class="send-status" id="sendStatus" aria-live="polite"></div>

  <div class="legend" id="legend">
    <div class="legend-item"><span class="dot" style="background:#16a34a"></span> Richtig gew&auml;hlt</div>
    <div class="legend-item"><span class="dot" style="background:#dc2626"></span> Falsch gew&auml;hlt</div>
    <div class="legend-item"><span class="dot" style="background:#d97706"></span> Vergessen (w&auml;re richtig)</div>
  </div>

</div>

<script>
var LETTERS = ['A','B','C','D'];

// Вставьте сюда URL развернутого Google Apps Script Web App.
var RESULTS_ENDPOINT = 'https://script.google.com/macros/s/AKfycbw8ocpxDldXZFj5RpPseG939JOvNwVRfmr090IsifPX9SsWzaJAAAGk86jjzB2rhrK0_g/exec';
var startedAt = Date.now();
var resultSent = false;

var questions = [
  {
    id: 36,
    text: "Wie beschreibt der Text den Beginn der KI-Integration in Unternehmen?",
    opts: [
      "Als pl\u00f6tzlichen und \u00f6ffentlich viel diskutierten Einschnitt in die Arbeitswelt.",
      "Als schleichenden Prozess, der lange kaum wahrgenommen wurde.",
      "Als Entwicklung, die zun\u00e4chst nur gro\u00dfe Technologiekonzerne betraf.",
      "Als Vorgang, bei dem Routineaufgaben von Software \u00fcbernommen wurden, noch bevor die Debatte dar\u00fcber gef\u00fchrt wurde."
    ],
    correct: [1, 3]
  },
  {
    id: 37,
    text: "Welche Arten von T\u00e4tigkeiten sind laut Text besonders stark von Automatisierung betroffen?",
    opts: [
      "Kreative und strategische F\u00fchrungsaufgaben in Unternehmen.",
      "Klar definierte, wiederholbare Aufgaben wie Dateneingabe und Routinekorrespondenz.",
      "Einstiegspositionen, \u00fcber die Berufsanf\u00e4nger traditionell ins Unternehmen eingestiegen sind.",
      "T\u00e4tigkeiten in der einfachen Buchf\u00fchrung und Dokumentenpr\u00fcfung."
    ],
    correct: [1, 2, 3]
  },
  {
    id: 38,
    text: "Was belegt die MIT-Studie aus dem Jahr 2023 laut Text?",
    opts: [
      "KI-Werkzeuge ersetzen B\u00fcrobesch\u00e4ftigte vollst\u00e4ndig und ohne Ausnahme.",
      "Besch\u00e4ftigte mit KI-Unterst\u00fctzung erledigten ihre Aufgaben im Schnitt 40 Prozent schneller.",
      "F\u00fcr Arbeitnehmer entsteht potenziell mehr Freiraum f\u00fcr h\u00f6herwertige T\u00e4tigkeiten.",
      "Unternehmen profitieren durch KI von niedrigeren Kosten und h\u00f6herer Wettbewerbsf\u00e4higkeit."
    ],
    correct: [1, 2, 3]
  },
  {
    id: 39,
    text: "Wie beschreibt der Text die Angst vor Jobverlust unter jungen Arbeitnehmern?",
    opts: [
      "Sie wird von Experten als \u00fcbertrieben und irrational eingestuft.",
      "Berufseinsteiger erleben den Wandel als pers\u00f6nliche Bedrohung, nicht als abstrakten Fortschritt.",
      "Psychologen berichten von zunehmendem Stress und Orientierungslosigkeit unter Berufseinsteigern.",
      "Gewerkschaften fordern mehr Transparenz und rechtlichen Schutz beim KI-Einsatz im Personalbereich."
    ],
    correct: [1, 2, 3]
  },
  {
    id: 40,
    text: "Welche neuen Berufe nennt der Text als Beispiele f\u00fcr Stellen, die durch KI entstehen?",
    opts: [
      "Softwareentwickler und klassische IT-Administratoren.",
      "KI-Trainer und Prompt-Ingenieure.",
      "Datenethiker und Algorithmus-Pr\u00fcfer.",
      "Buchhalter und Personalreferenten."
    ],
    correct: [1, 2]
  },
  {
    id: 41,
    text: "Was sch\u00e4tzt das McKinsey Global Institute laut Text f\u00fcr das Jahr 2030?",
    opts: [
      "Bis zu 300 Millionen Stellen werden weltweit vollst\u00e4ndig automatisiert.",
      "Bis zu 97 Millionen neue Stellen k\u00f6nnten entstehen, die auf Mensch-Maschine-Zusammenarbeit ausgerichtet sind.",
      "Ob neue Stellen entstehen, h\u00e4ngt entscheidend von der rechtzeitigen Umqualifizierung ab.",
      "Die Prognose ist unabh\u00e4ngig von bildungspolitischen Entscheidungen erreichbar."
    ],
    correct: [1, 2]
  },
  {
    id: 42,
    text: "Welche Kritik \u00fcbt der Text am bestehenden Bildungssystem?",
    opts: [
      "Es bildet Absolventinnen und Absolventen f\u00fcr Berufe aus, die teilweise bereits im Verschwinden sind.",
      "KI-Kompetenz und kritisches Denken werden in vielen Bildungsinstitutionen noch zu wenig vermittelt.",
      "Experten fordern mehr Auswendiglernen und engere fachliche Spezialisierung.",
      "Bildungsinstitutionen gehen mit ihren Inhalten an den tats\u00e4chlichen Anforderungen des Arbeitsmarkts vorbei."
    ],
    correct: [0, 1, 3]
  },
  {
    id: 43,
    text: "Was fordert der Text im Bereich Bildung konkret?",
    opts: [
      "Weniger Auswendiglernen und mehr analytisches Denken.",
      "Mehr Anpassungsf\u00e4higkeit und lebenslange Lernbereitschaft.",
      "Eine st\u00e4rkere Spezialisierung auf enge Fachgebiete.",
      "Eine grundlegende Reform der Lehrpl\u00e4ne."
    ],
    correct: [0, 1, 3]
  },
  {
    id: 44,
    text: "Welche Schlussfolgerung zieht der Text im letzten Absatz?",
    opts: [
      "Technologischer Fortschritt kann durch politische Entscheidungen aufgehalten werden.",
      "Die Folgen der KI-Revolution sind durch politische und bildungspolitische Entscheidungen gestaltbar.",
      "Ob KI zu mehr Wohlstand oder gr\u00f6\u00dferer Ungleichheit f\u00fchrt, h\u00e4ngt von den jetzt getroffenen Entscheidungen ab.",
      "Die Debatte \u00fcber den Umgang mit KI ist dringend und bereits \u00fcberf\u00e4llig."
    ],
    correct: [1, 2, 3]
  }
];

var selected = [];
var revealed = false;

function init() {
  selected = [];
  for (var i = 0; i < questions.length; i++) { selected.push([]); }
  revealed = false;
  resultSent = false;
  startedAt = Date.now();
  var status = document.getElementById('sendStatus');
  if (status) { status.className = 'send-status'; status.textContent = ''; }
}

function buildQuiz() {
  init();
  var box = document.getElementById('qbox');
  box.innerHTML = '';
  for (var qi = 0; qi < questions.length; qi++) {
    var q = questions[qi];
    var card = document.createElement('div');
    card.className = 'q-card';
    card.id = 'card' + qi;
    var html = '<div class="q-num">Aufgabe ' + q.id + '</div>';
    html += '<div class="q-text">' + q.text + '</div>';
    html += '<div class="options">';
    for (var oi = 0; oi < q.opts.length; oi++) {
      html += '<button class="opt" id="opt' + qi + '_' + oi + '" onclick="toggle(' + qi + ',' + oi + ')" type="button">';
      html += '<span class="opt-letter">' + LETTERS[oi] + '</span>';
      html += '<span class="opt-text">' + q.opts[oi] + '</span>';
      html += '<span class="opt-icon" id="icon' + qi + '_' + oi + '"></span>';
      html += '</button>';
    }
    html += '</div><div class="q-fb" id="fb' + qi + '"></div>';
    card.innerHTML = html;
    box.appendChild(card);
  }
  document.getElementById('btnCheck').disabled = false;
  document.getElementById('legend').className = 'legend';
  updateProgress();
}

function toggle(qi, oi) {
  if (revealed) return;
  var idx = selected[qi].indexOf(oi);
  if (idx >= 0) { selected[qi].splice(idx, 1); } else { selected[qi].push(oi); }
  document.getElementById('opt' + qi + '_' + oi).className = (selected[qi].indexOf(oi) >= 0) ? 'opt selected' : 'opt';
  document.getElementById('card' + qi).className = (selected[qi].length > 0) ? 'q-card has-answer' : 'q-card';
  updateProgress();
}

function updateProgress() {
  var done = 0;
  for (var i = 0; i < selected.length; i++) { if (selected[i].length > 0) done++; }
  document.getElementById('pbar').style.width = Math.round(done / questions.length * 100) + '%';
  document.getElementById('plabel').textContent = done + ' / ' + questions.length;
}

function checkAll() {
  if (revealed) return;

  var nameInput = document.getElementById('studentName');
  var emailInput = document.getElementById('studentEmail');
  var name = nameInput.value.trim();
  var email = emailInput.value.trim();
  var status = document.getElementById('sendStatus');

  if (!name) {
    status.className = 'send-status show bad';
    status.textContent = 'Bitte geben Sie Ihren Vor- und Nachnamen ein.';
    nameInput.focus();
    return;
  }
  if (!email || !/^\S+@\S+\.\S+$/.test(email)) {
    status.className = 'send-status show bad';
    status.textContent = 'Bitte geben Sie eine gültige E-Mail-Adresse ein.';
    emailInput.focus();
    return;
  }

  revealed = true;
  document.getElementById('btnCheck').disabled = true;
  document.getElementById('legend').className = 'legend show';
  for (var qi = 0; qi < questions.length; qi++) {
    var correctArr = questions[qi].correct;
    var selArr = selected[qi];
    for (var oi = 0; oi < questions[qi].opts.length; oi++) {
      var btn  = document.getElementById('opt' + qi + '_' + oi);
      var icon = document.getElementById('icon' + qi + '_' + oi);
      var isSel = selArr.indexOf(oi) >= 0;
      var isOk  = correctArr.indexOf(oi) >= 0;
      if (isSel && isOk)   { btn.className = 'opt r-correct'; icon.textContent = '\u2713'; }
      else if (isSel)      { btn.className = 'opt r-wrong';   icon.textContent = '\u2717'; }
      else if (isOk)       { btn.className = 'opt r-missed';  icon.textContent = '!'; }
      else                 { btn.className = 'opt r-dim'; }
    }
    var truePos = 0; var falsePos = 0;
    for (var s = 0; s < selArr.length; s++) {
      if (correctArr.indexOf(selArr[s]) >= 0) truePos++; else falsePos++;
    }
    var fb = document.getElementById('fb' + qi);
    if (truePos === correctArr.length && falsePos === 0) {
      fb.className = 'q-fb show ok'; fb.textContent = '\u2713 Alle richtigen Antworten gew\u00e4hlt';
    } else if (truePos > 0 && falsePos === 0) {
      fb.className = 'q-fb show partial'; fb.textContent = '\u25d1 Teilweise richtig \u2013 ' + (correctArr.length - truePos) + ' Antwort(en) vergessen';
    } else if (truePos > 0 && falsePos > 0) {
      fb.className = 'q-fb show partial'; fb.textContent = '\u25d1 Teilweise \u2013 ' + falsePos + ' falsch gew\u00e4hlt, ' + (correctArr.length - truePos) + ' vergessen';
    } else if (falsePos > 0) {
      fb.className = 'q-fb show bad'; fb.textContent = '\u2717 Leider falsch';
    } else {
      fb.className = 'q-fb show bad'; fb.textContent = '\u2717 Keine Antwort ausgew\u00e4hlt';
    }
  }
  submitResults();
}

function getResultPayload() {
  var strictScore = 0;
  var answerDetails = [];

  for (var qi = 0; qi < questions.length; qi++) {
    var chosen = selected[qi].slice().sort(function(a, b) { return a - b; });
    var correct = questions[qi].correct.slice().sort(function(a, b) { return a - b; });
    var exact = chosen.length === correct.length;

    if (exact) {
      for (var i = 0; i < correct.length; i++) {
        if (chosen[i] !== correct[i]) { exact = false; break; }
      }
    }
    if (exact) strictScore++;

    answerDetails.push({
      question: questions[qi].id,
      selected: chosen.map(function(index) { return LETTERS[index]; }),
      correct: correct.map(function(index) { return LETTERS[index]; }),
      isFullyCorrect: exact
    });
  }

  return {
    name: document.getElementById('studentName').value.trim(),
    email: document.getElementById('studentEmail').value.trim(),
    testTitle: document.title,
    score: strictScore,
    total: questions.length,
    percent: Math.round(strictScore / questions.length * 100),
    durationSeconds: Math.max(0, Math.round((Date.now() - startedAt) / 1000)),
    answers: JSON.stringify(answerDetails),
    completedAt: new Date().toISOString()
  };
}

function submitResults() {
  var status = document.getElementById('sendStatus');
  if (resultSent) return;

  if (!RESULTS_ENDPOINT || RESULTS_ENDPOINT.indexOf('PASTE_') === 0) {
    status.className = 'send-status show warn';
    status.textContent = 'Antworten geprüft. Die Ergebnisübermittlung ist noch nicht eingerichtet.';
    return;
  }

  resultSent = true;
  status.className = 'send-status show warn';
  status.textContent = 'Ergebnis wird übermittelt …';

  var payload = getResultPayload();
  var body = new URLSearchParams();
  Object.keys(payload).forEach(function(key) { body.append(key, payload[key]); });

  fetch(RESULTS_ENDPOINT, {
    method: 'POST',
    mode: 'no-cors',
    body: body
  }).then(function() {
    status.className = 'send-status show ok';
    status.textContent = '✓ Ergebnis wurde übermittelt: ' + payload.score + ' / ' + payload.total;
  }).catch(function() {
    resultSent = false;
    status.className = 'send-status show bad';
    status.textContent = 'Das Ergebnis konnte nicht übermittelt werden. Bitte prüfen Sie Ihre Internetverbindung.';
  });
}

function resetAll() { buildQuiz(); window.scrollTo({ top: 0, behavior: 'smooth' }); }

buildQuiz();
</script>
</body>
</html>

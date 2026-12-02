# GitHub-Skills-Recherche: Passt etwas zu „Grant Writing MSCA PF"?

Stand der Recherche: per GitHub-API (Suche `skill grant writing`, `claude skills grant`, `horizon europe skill`, `msca skill`).
Bewertungskriterien: Sterne/Forks (Community-Rückfluss), Aktivität (letzter Push), Lizenz, Übertragbarkeit auf EU MSCA PF.

## Fazit vorab

**Es gibt keinen ausgereiften EU-MSCA/Horizon-Europe-Grant-Writing-Skill mit Community-Traktion.** Die nützlichen Skills liegen in zwei Kategorien: (a) allgemeine Dokumenten-/Web-Infrastruktur (offizielle Anthropic-Skills) und (b) wissenschaftliches Schreiben allgemein. Der MSCA-PF-Fall (GI-Antrag über Uni Graz, Part A/Part B, Ethics, Gender, Green Charter) ist eine Lücke – hier kann aus den Dokumenten dieses Repos ein eigener Skill gebaut werden.

## Empfohlene Skills

| Skill | ⭐ / 🍴 | Aktivität | Lizenz | Bewertung |
|---|---|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) (pdf, docx, pptx, doc-coauthoring, web-artifacts-builder, skill-creator) | 203k / 23,8k | aktiv | – | ⭐⭐⭐ Basis-Infrastruktur: PDF/DOCX-Verarbeitung der Call-Dokumente, Präsentationen bauen, Web-App-Testing. Maximaler Rückfluss, offiziell. |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | 7.008 / 501 | Push 2026-07 | custom | ⭐⭐⭐ Entfernt KI-Schreibmuster aus Grant Proposals (NSF/NIH-Fokus, Prinzipien übertragbar). Starker Community-Rückfluss (501 Forks). |
| [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | 1.764 / 171 | Push 2026-07 | MIT | ⭐⭐ Baut akademische Präsentationen (auch „grant briefings") – nützlich für Workshop-/Info-Material für Post-Docs. |
| [LeonChaoX/qinyan-academic-skills](https://github.com/LeonChaoX/qinyan-academic-skills) | 1.089 / 97 | Push 2026-07 | MIT | ⭐⭐ 182 Skills für akademische End-to-End-Workflows inkl. „grant development". Breit, aber Qualität individuell zu prüfen; teils CN-Fokus. |
| [neuromechanist/research-skills](https://github.com/neuromechanist/research-skills) | 61 / 8 | Push 2026-11 | BSD-3 | ⭐⭐ Skill-Marketplace für Forschung (Literaturreview, Reports, Grants). Klein, aber aktiv und generisch brauchbar. |
| [dvdsosa/scientific-writing-skills](https://github.com/dvdsosa/scientific-writing-skills) | 52 / 4 | Push 2026-11 | MIT | ⭐⭐ 6 Skills aus Stanfords „Writing in the Sciences", u. a. Grant-Drafting und Peer-Review-Handling. Wenig Forks, inhaltlich aber direkt einsetzbar. |

## Gefunden, aber nicht übertragbar

| Skill | ⭐ / 🍴 | Grund |
|---|---|---|
| [ganlin770/nsfc-nssfc-grant-writing](https://github.com/ganlin770/nsfc-nssfc-grant-writing) | 63 / 11 | NSFC-China-spezifisch: Formate, Kriterien und Sprache passen nicht zu Horizon Europe. |
| [mengzili/rgc-agent-skills](https://github.com/mengzili/rgc-agent-skills) | 11 / 2 | Hongkong-RGC-spezifisch. |
| [friend1ws/grant-writing-workflow](https://github.com/friend1ws/grant-writing-workflow) | 6 / 0 | Interessanter Workflow-Ansatz, aber ohne Community und nicht EU-spezifisch. |

## Identifizierte Lücke

Keine der Suchen (`horizon europe skill`, `msca skill`) ergab einen relevanten, aktiven Skill für:
- MSCA-PF-Antragsstruktur (Part A/Part B, Excellence/Impact/Implementation),
- Evaluationskriterien der EU-Kommission,
- nationale Besonderheiten (FFG als NCP, Uni Graz als GI).

**Vorschlag:** Aus den Dokumenten in `02_Antragstellung/` und `03_Themenschwerpunkte/` einen eigenen Skill `msca-pf-unigraz` bauen (SKILL.md mit Call-2026-Struktur, Bewertungsraster, Checklisten) und mit den offiziellen `pdf`/`docx`-Skills von anthropics/skills kombinieren. Damit ließe sich z. B. automatisch ein Part-B-Entwurf gegen das Evaluationsraster prüfen.

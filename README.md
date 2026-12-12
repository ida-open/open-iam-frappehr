# Open IAM Frappe HR Adapter

<!--
**Rolle:** Rang 6 der Source Precedence — verweist auf die kanonischen
Quellen, dupliziert sie nicht. Regeln: Baseline-Regelwerk
`modul-02-harness-bootstrap.md` §Ziel-Form: Projekt-README.
Hinweis: Die repo-lokale Source Precedence in harness/README.md führt die Projekt-README auf Rang 7.
-->

**Projektstatus:** Spezifikationsphase (Draft). Noch keine lauffähige Adapterimplementierung.

## Was ist Open IAM Frappe HR Adapter?

Open IAM Frappe HR Adapter ist eine geplante, eigenständig veröffentlichbare Erweiterung für
[Open IAM](https://github.com/ida-open/open-iam). Sie bindet [Frappe HR](https://github.com/frappe/hrms)
als führende Identitätsquelle über dessen dokumentierte REST-API an.

Ziel ist die automatisierte Übernahme von Personalbeständen für den Identitätslebenszyklus, ohne manuelle
Dateiübertragung und ohne Änderungen im HR-System. Der Adapter soll als Bibliothek in eine Open-IAM-Installation
integriert werden können, ohne eine eigene Server-Runtime oder Datenbank zu benötigen.

## Was kann ich heute tun?

<!--
Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.
-->

- Den fachlichen Entwurf im [Lastenheft](spec/lastenheft.md) nachvollziehen und prüfen.
- Die [Spezifikation](spec/specification.md) und die [Architektur](spec/architecture.md) diskutieren.
- Die vorhandenen Harness-Werkzeuge über das Root-Makefile aufrufen.

```bash
make help
make gates
```

Die Targets sind im Repository vorhanden; ein erfolgreicher Gate-Lauf ist hier nicht nachgewiesen.
Ein produktiver Personalabruf, eine veröffentlichte Adapterbibliothek und eine nachgewiesene
Kompatibilitätsmatrix stehen noch aus. Die reale Frappe-HR-Testumgebung ist Teil des geplanten Lieferumfangs.

## Warum Open IAM Frappe HR Adapter?

Frappe HR verwaltet Personaldaten, die für die Steuerung des Identitätslebenszyklus relevant sind.
Open IAM soll diese Daten als führende Quelle nutzen können, ohne dass der Betreiber regelmäßig Dateien
exportieren und übertragen muss.

Das eigenständige Adapterprojekt ermöglicht eine vom Open-IAM-Kern getrennte Entwicklung und Veröffentlichung.
Eine lokal betreibbare Frappe-HR-Instanz soll reproduzierbare Integrationstests mit synthetischen Personaldaten
ermöglichen, unabhängig von einem kommerziellen SaaS-Testmandanten.

## Kerngedanke

Frappe HR bleibt das führende HR-System. Der Adapter liest den Personalbestand über REST und stellt ihn über
den öffentlichen Quellvertrag `IdentitySource` als vollständigen Snapshot für Open IAM bereit.

```mermaid
flowchart LR
    HR[Frappe HR] -->|REST / JSON| Adapter[Open IAM Frappe HR Adapter]
    Adapter -->|IdentitySource / SourceSnapshot| IAM[Open IAM]
```

Die fachliche Verantwortung für Mapping, Identitätsabgleich, Freigaben, Lebenszyklusentscheidungen und
Provisionierung verbleibt bei Open IAM. Schreibende Zugriffe auf Frappe HR gehören nicht zum initialen Lieferumfang.

Die technischen Details sind in der [Spezifikation](spec/specification.md) und der
[Architektur](spec/architecture.md) beschrieben.

## Was macht es vertrauenswürdig?

<!--
Gates: welche Sensors laufen — nur existierende nennen; halluzinierte
Gates sind die häufigste Form von Harness-Lüge, Baseline-Regelwerk
`modul-13-quality-gates.md`.
-->

- **Prozess:** [AGENTS.md](AGENTS.md) (Hard Rules), [Harness](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [Lastenheft](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien).
- **Gates:** `make gates` bindet `environment-check`, `baseline-verify` und `docs-check-host` ein.
  Ein erfolgreicher Lauf ist noch nicht nachgewiesen; adapterspezifische Code- und Test-Gates stehen aus.
- **Auditierbarkeit:** Entscheidungen in [docs/plan/adr/](docs/plan/adr/), Planung in
  [docs/plan/planning/](docs/plan/planning/). Die [Roadmap](docs/plan/planning/in-progress/roadmap.md)
  dient als Einstieg in die weitere Planung.
- **Testbarkeit:** Port-Contract-Tests und Integrationstests gegen eine reale Frappe-HR-Instanz sind vorgesehen.
- **Lizenzabgrenzung:** Die Veröffentlichung des Adapters unter MIT ist vorgesehen. Frappe HR (GPL-3.0)
  bleibt ein eigenständiges, über REST angesprochenes System. GPL-Implementierungsbestandteile aus Frappe HR
  werden nicht in den Adapter übernommen.

Weiterführende externe Dokumentation: [Frappe REST API](https://docs.frappe.io/framework/user/en/api/rest)
und [Frappe HR](https://docs.frappe.io/hr).

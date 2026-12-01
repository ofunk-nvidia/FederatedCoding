> Speicherumstellung 26.11.2026: Die zentrale lokale Regelbasis rules/ und skills/ ersetzt sämtliche früheren Oracle-/MCP-Vorgaben zur Speicherung und zum Abruf von Agentenregeln und Projektwissen in diesem Dokument. Fachliche Vorgaben bleiben erhalten.

<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Codex RDF-Einstieg

Für bestehende und neue lokale Projekte unter C:/of/srv vor fachlicher Arbeit das MCP-Werkzeug pc_setup_rules.get_applicable_rules mit dem tatsächlichen absoluten Projektpfad als project und local: true aufrufen. Aufgaben-Tokens aus taskCatalog wählen; bei relevantem Aufgaben-, Datei- oder Regelwechsel erneut abrufen. Vollständiger Startvertrag: `C:\of\srv\gitlab\ofunk\pc-setup\instructions.ttl`.
Regeln im normalen Projektbetrieb ausschließlich über diesen Dienst abrufen; kein direktes RDF-Einlesen, kein direkter Auswerter und kein automatischer Fallback. Bei fehlendem MCP, ok:false oder Dienstfehler die betroffene Arbeit zurückstellen und den Fehler benennen. Direkter RDF-Zugriff nur für ausdrücklich beauftragte Regelpflege, Validierung oder Diagnose.

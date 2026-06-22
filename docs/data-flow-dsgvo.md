# Datenfluss und DSGVO-Konzept

## Zielsetzung

Dieses Dokument beschreibt die Verarbeitung personenbezogener Daten innerhalb des KI-gestützten WhatsApp-Assistenten sowie die vorgesehenen Datenschutzmaßnahmen.

Die Plattform wurde nach den Prinzipien „Privacy by Design“ und „Privacy by Default“ konzipiert.

---

# Beteiligte Systeme

* WhatsApp Business API (Meta Cloud API)
* n8n Workflow Engine
* PostgreSQL
* pgvector
* OpenAI API
* E-Mail-System für Eskalationen

---

# Verarbeitete Daten

## Kommunikationsdaten

* Telefonnummer
* Nachrichteninhalte
* Zeitstempel
* Sprache
* Gesprächsverlauf

---

## Organisationsdaten

* Name der Schule
* Ansprechpartner
* Konfigurationen
* FAQ-Inhalte
* Dokumente

---

## Systemdaten

* Audit-Einträge
* Fehlermeldungen
* Protokolle
* Nutzungsstatistiken

---

# Datenfluss

## 1. Eingang einer Nachricht

Der Nutzer sendet eine Nachricht an die WhatsApp Business API.

Verarbeitete Daten:

* Telefonnummer
* Nachrichtentext
* Zeitstempel

---

## 2. Verarbeitung im Workflow

n8n verarbeitet die Anfrage.

Verarbeitungsschritte:

* Tenant-Ermittlung
* Spracherkennung
* Kontextermittlung
* Erstellung eines Embeddings
* Antwortgenerierung

---

## 3. Wissenssuche

Für die Anfrage werden semantische Suchanfragen durchgeführt.

Verarbeitete Daten:

* Nachrichtentext
* Query-Embedding
* Dokumenten-Chunks

---

## 4. Antworterstellung

Die Antwort wird mithilfe des Large Language Models erzeugt.

Verarbeitete Daten:

* Nutzeranfrage
* Relevante Wissens-Chunks
* Sprache

---

## 5. Antwortversand

Die Antwort wird an die WhatsApp Business API zurückgegeben.

---

## 6. Protokollierung

Folgende Informationen werden gespeichert:

* Nutzerkennung
* Nachricht
* Antwort
* Zeitstempel
* Confidence-Wert
* Sprache

---

# Lernfunktion

Unbekannte Fragen werden gespeichert.

Verarbeitete Daten:

* Telefonnummer
* Nachrichtentext
* Confidence-Wert
* Zeitstempel

Nach manueller Freigabe können neue Inhalte in die Wissensbasis übernommen werden.

---

# Rechtsgrundlagen

Je nach Einsatzszenario erfolgt die Verarbeitung insbesondere auf Basis von:

* Art. 6 Abs. 1 lit. a DSGVO
* Art. 6 Abs. 1 lit. b DSGVO
* Art. 6 Abs. 1 lit. f DSGVO

Die konkrete Rechtsgrundlage ist vom jeweiligen Schulträger festzulegen.

---

# Datenschutzmaßnahmen

## Privacy by Design

* Datenminimierung
* Zweckbindung
* Rollenbasierte Zugriffe
* Mandantentrennung
* Verschlüsselung

---

## Privacy by Default

* Minimale Datenspeicherung
* Deaktivierte Debug-Protokollierung
* Sichere Standardkonfigurationen

---

# Multi-Tenant-Datenschutz

Jede Schule besitzt:

* eigene Dokumente
* eigene FAQs
* eigene Konversationen
* eigene Wissensbasis
* eigene Ansprechpartner

Die Isolation erfolgt über die `school_id`.

Retrieval-Anfragen werden ausschließlich innerhalb des jeweiligen Mandanten ausgeführt.

---

# Aufbewahrung und Löschung

Konversationen und unbekannte Fragen können mit konfigurierbaren Aufbewahrungsfristen versehen werden.

Empfohlene Maßnahmen:

* automatische Löschung nach definierter Frist
* Löschung auf Anforderung
* Anonymisierung von Gesprächsverläufen
* Löschung von Backups gemäß Löschkonzept

---

# Auditierbarkeit

Die Plattform protokolliert sicherheitsrelevante Ereignisse:

* Freigabe neuer Wissensinhalte
* Änderungen an Dokumenten
* Änderungen an Konfigurationen
* Administratoraktionen
* Eskalationsvorgänge

---

# Self-Hosting

Die Plattform ist vollständig self-hosting-fähig.

Dadurch können sämtliche Daten innerhalb der Infrastruktur des Schulträgers oder eines beauftragten Rechenzentrums betrieben werden.

Dies ermöglicht:

* vollständige Datenkontrolle
* individuelle Aufbewahrungsrichtlinien
* nationale oder europäische Datenhaltung
* Integration bestehender Sicherheitsmaßnahmen

---

# Geplante Erweiterungen

* Verschlüsselung sensibler Inhalte auf Datenbankebene
* Pseudonymisierung von Telefonnummern
* Lösch- und Exportfunktionen gemäß DSGVO
* SIEM-Anbindung
* Mandantenspezifische Datenschutzeinstellungen
* Data Loss Prevention
* Erweiterte Reporting- und Audit-Funktionen

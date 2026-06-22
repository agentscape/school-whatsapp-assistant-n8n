# KI-gestützter WhatsApp-Assistent für Schulen

Beispielarchitektur auf Basis von n8n, OpenAI, WhatsApp Business API und Retrieval Augmented Generation (RAG)

## Projektübersicht

Dieses Repository demonstriert eine mögliche technische Umsetzung eines intelligenten WhatsApp-Assistenten für Schulen. Ziel ist die automatisierte Beantwortung von Anfragen von Eltern, Schülerinnen und Schülern sowie Interessenten über WhatsApp.

Die Lösung ist mandantenfähig (Multi-Tenant), DSGVO-konform konzipiert und für den Self-Hosting-Betrieb ausgelegt. Jede Schule besitzt eine vollständig getrennte Wissensbasis mit eigenen Dokumenten, FAQs, Ansprechpartnern und Konfigurationen.

## Hauptfunktionen

* WhatsApp-Integration über die Meta Cloud API
* KI-gestützte Antwortgenerierung mittels OpenAI
* RAG-basierte Wissensdatenbank
* Unterstützung mehrerer Schulen (Multi-Tenant)
* Mehrsprachigkeit mit automatischer Spracherkennung
* Lernfunktion für unbekannte Fragen
* Eskalation an Mitarbeiter bei Unsicherheiten
* Administrationsoberfläche zur Wissensverwaltung
* Dokumenten-Upload und automatische Indizierung
* Self-Hosting-fähige Architektur
* DSGVO-konforme Datenhaltung

---

# Architekturübersicht

```text
WhatsApp
    │
    ▼
Meta Cloud API
    │
    ▼
n8n Workflows
    │
    ├── Tenant-Ermittlung
    ├── Spracherkennung
    ├── Retrieval (RAG)
    ├── OpenAI
    ├── Eskalation
    └── Wissensverwaltung
            │
            ▼
PostgreSQL + pgvector
            │
            ├── Schulen
            ├── Dokumente
            ├── Wissens-Chunks
            ├── Gesprächsverläufe
            └── Offene Fragen
```

---

# Beispiel-Workflows

## 01 - WhatsApp RAG Answering

Datei:

```text
workflows/01-whatsapp-rag-answering.json
```

Funktionen:

* Entgegennahme eingehender WhatsApp-Nachrichten
* Ermittlung der zugehörigen Schule
* Automatische Spracherkennung
* Erstellung von Embeddings
* Suche in der Wissensbasis
* Antwortgenerierung mittels OpenAI
* Versand der Antwort an WhatsApp
* Protokollierung des Gesprächs

---

## 02 - Escalation Unknown Question

Datei:

```text
workflows/02-escalation-unknown-question.json
```

Funktionen:

* Erkennung unsicherer Antworten
* Konfigurierbarer Confidence-Threshold
* Speicherung unbekannter Fragen
* Benachrichtigung des Support-Teams
* Transparente Rückmeldung an den Nutzer
* Vorbereitung für die spätere Wissensübernahme

---

## 03 - Admin Knowledge Approval

Datei:

```text
workflows/03-admin-knowledge-approval.json
```

Funktionen:

* Prüfung offener Fragen durch Mitarbeiter
* Freigabe neuer Antworten
* Erzeugung von Embeddings
* Übernahme in die Wissensbasis
* Audit-Logging
* Nachvollziehbarkeit aller Änderungen

---

## 04 - Document Ingestion & Embedding

Datei:

```text
workflows/04-document-ingestion-embedding.json
```

Funktionen:

* Upload von Dokumenten
* Textextraktion
* Dokument-Chunking
* Erstellung von Embeddings
* Speicherung in pgvector
* Automatische Indizierung

---

# Datenmodell (vereinfacht)

## schools

Verwaltet die einzelnen Schulmandanten.

## documents

Verwaltet hochgeladene Dokumente.

## knowledge_chunks

Speichert die Wissensbasis inklusive Embeddings.

## conversations

Speichert Gesprächsverläufe.

## unknown_questions

Speichert unbeantwortete oder unsichere Fragen.

## audit_log

Protokolliert Änderungen an der Wissensbasis.

---

# Multi-Tenant-Konzept

Die Plattform ist vollständig mandantenfähig ausgelegt.

Jede Schule besitzt:

* eigene FAQs
* eigene Dokumente
* eigene Ansprechpartner
* eigene Gesprächsverläufe
* eigene Wissensbasis
* eigene Konfigurationen

Die Mandantentrennung erfolgt auf Datenbank- und Retrieval-Ebene über die `school_id`. Eine Vermischung von Daten unterschiedlicher Schulen ist technisch ausgeschlossen.

---

# Mehrsprachigkeit

Die Plattform unterstützt mindestens:

* Deutsch
* Englisch
* Arabisch
* Ukrainisch

Weitere Sprachen können jederzeit ergänzt werden.

Die Sprache eingehender Nachrichten wird automatisch erkannt und bei der Antwortgenerierung berücksichtigt.

---

# DSGVO und Sicherheit

Die Architektur wurde für den Einsatz im Bildungsbereich konzipiert und berücksichtigt unter anderem:

* Datenminimierung
* Mandantentrennung
* Auditierbarkeit
* Rollen- und Berechtigungskonzepte
* Self-Hosting
* Sichere Verwaltung von API-Schlüsseln
* Dokumentation der Datenflüsse
* Lösch- und Aufbewahrungskonzepte

Es werden keine Geheimnisse oder API-Schlüssel im Repository gespeichert.

---

# Beispiel-Konfiguration

```env
OPENAI_API_KEY=...
META_WHATSAPP_TOKEN=...
META_PHONE_NUMBER_ID=...
POSTGRES_URL=...
POSTGRES_USER=...
POSTGRES_PASSWORD=...
RAG_CONFIDENCE_THRESHOLD=0.70
SUPPORT_EMAIL=support@schule.de
```

---

# Geplante Erweiterungen

Die Architektur ist bewusst modular gehalten und ermöglicht zukünftige Erweiterungen wie:

* Terminbuchungen
* Dokumentenupload durch Nutzer
* Sprach- und Audio-Nachrichten
* CRM-Anbindungen
* Schulportal-Anbindungen
* E-Mail-Integration
* Analytics und Dashboards
* Human-in-the-Loop-Workflows
* Lokale LLMs und Embedding-Modelle
* Asynchrone Verarbeitung über Message Queues

---

# Technologie-Stack

* n8n
* OpenAI API
* WhatsApp Business API / Meta Cloud API
* PostgreSQL
* pgvector
* Docker / Docker Compose
* REST APIs
* Optional: Qdrant, RabbitMQ, Kafka, lokale LLMs

---

# Hinweis

Dieses Repository dient als Referenzimplementierung und Architekturbeispiel für einen produktiven, KI-gestützten WhatsApp-Assistenten für Schulen. Die bereitgestellten Workflows demonstrieren die wesentlichen Komponenten einer Multi-Tenant-RAG-Plattform und können als Ausgangspunkt für kundenspezifische Erweiterungen verwendet werden.

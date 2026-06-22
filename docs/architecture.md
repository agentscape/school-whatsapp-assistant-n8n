# Architekturübersicht

## Zielsetzung

Der KI-gestützte WhatsApp-Assistent ermöglicht die automatisierte Beantwortung von Anfragen von Eltern, Schülerinnen und Schülern sowie Interessenten über WhatsApp. Die Antworten basieren auf einer mandantenspezifischen Wissensbasis und werden mittels Large Language Models natürlich formuliert.

Die Lösung ist für den Self-Hosting-Betrieb ausgelegt und unterstützt mehrere Schulen innerhalb einer gemeinsamen Plattform.

---

# Architekturprinzipien

Die Architektur folgt den folgenden Grundprinzipien:

* Multi-Tenant-Fähigkeit
* Strikte Datentrennung zwischen Schulen
* Erweiterbarkeit und Modularität
* DSGVO-Konformität
* Nachvollziehbarkeit und Auditierbarkeit
* Self-Hosting-Fähigkeit
* API-First-Ansatz
* Ausfallsicherheit und Wartbarkeit

---

# Systemkomponenten

## WhatsApp Business API (Meta Cloud API)

Schnittstelle zur Kommunikation mit Endnutzern.

Aufgaben:

* Empfang eingehender Nachrichten
* Versand ausgehender Antworten
* Unterstützung verschiedener Nachrichtentypen
* Webhook-basierte Ereignisverarbeitung

---

## n8n Workflow Engine

Zentrale Orchestrierungsschicht.

Aufgaben:

* Workflow-Ausführung
* Tenant-Ermittlung
* Spracherkennung
* Retrieval-Prozesse
* Eskalationsprozesse
* Dokumentenverarbeitung
* Integration externer Systeme

---

## Large Language Model (OpenAI)

Generative KI zur Antworterstellung.

Aufgaben:

* Sprachverständnis
* Mehrsprachigkeit
* Antwortgenerierung
* Kontextverarbeitung
* Unsicherheitsbewertung

Die Architektur ist so konzipiert, dass zukünftig alternative Modelle (z. B. lokale LLMs) integriert werden können.

---

## PostgreSQL + pgvector

Zentrale Persistenzschicht.

Aufgaben:

* Verwaltung der Schulen
* Speicherung von Dokumenten
* Speicherung von Wissens-Chunks
* Speicherung von Gesprächsverläufen
* Speicherung von Audit-Logs
* Durchführung semantischer Suchanfragen

---

# RAG-Architektur

Der Retrieval-Augmented-Generation-Prozess besteht aus folgenden Schritten:

1. Nutzer sendet Nachricht über WhatsApp
2. Ermittlung des Schulmandanten
3. Automatische Spracherkennung
4. Erzeugung eines Query-Embeddings
5. Semantische Suche in der Wissensbasis
6. Zusammenstellung relevanter Kontexte
7. Generierung der Antwort mittels LLM
8. Versand der Antwort an den Nutzer
9. Protokollierung der Konversation

---

# Multi-Tenant-Architektur

Jede Schule stellt einen eigenständigen Mandanten dar.

Pro Schule werden getrennt verwaltet:

* Dokumente
* FAQs
* Ansprechpartner
* Konversationen
* Wissensbasis
* Konfigurationen

Die Datentrennung erfolgt auf Datenbank- und Retrieval-Ebene über die `school_id`.

Eine Vermischung von Daten unterschiedlicher Schulen ist technisch ausgeschlossen.

---

# Dokumentenverarbeitung

Die Plattform unterstützt die automatische Verarbeitung von Dokumenten.

Verarbeitungsschritte:

1. Dokument-Upload
2. Textextraktion
3. Chunking
4. Erstellung von Embeddings
5. Speicherung in pgvector
6. Indizierung
7. Bereitstellung für die semantische Suche

---

# Lernfunktion

Unbekannte Fragen werden automatisch erkannt.

Der Prozess umfasst:

* Speicherung der Anfrage
* Benachrichtigung des Support-Teams
* Prüfung durch Mitarbeiter
* Freigabe neuer Antworten
* Übernahme in die Wissensbasis
* Audit-Protokollierung

---

# Sicherheit

Die Plattform berücksichtigt folgende Sicherheitsanforderungen:

* TLS-verschlüsselte Kommunikation
* Rollen- und Berechtigungskonzept
* Sichere Speicherung von Geheimnissen
* Audit-Logging
* Mandantentrennung
* Datensparsamkeit
* Backup- und Wiederherstellungskonzepte

---

# Erweiterbarkeit

Die Architektur ermöglicht zukünftige Erweiterungen:

* Terminbuchungen
* Dokumentenupload durch Nutzer
* Sprach- und Audio-Nachrichten
* CRM-Integrationen
* Schulportal-Anbindungen
* E-Mail-Integrationen
* Analytics und Dashboards
* Human-in-the-Loop-Prozesse
* Lokale LLMs und Embedding-Modelle
* Message-Queues und asynchrone Verarbeitung

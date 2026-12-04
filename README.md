# SDR UKW Radio für Home Assistant

Stabile Home-Assistant-App für UKW-Empfang mit RTL-SDR, Stereo-Audio, RDS-Metadaten, Favoriten und Wiedergabe auf kompatiblen Media Playern.

## Installation

In Home Assistant unter Einstellungen → Apps → App-Store → Repositories folgendes Repository hinzufügen:

https://github.com/andreassamitsch/Homeassistant-RTL-SDR-UKW-Radio

Anschließend **SDR UKW Radio** installieren und konfigurieren. Die Stream-URL muss vom Wiedergabegerät erreichbar sein. Bei Bedarf `homeassistant.local` durch die IP-Adresse der eigenen HA-Instanz ersetzen.

## Dokumentation

- [Konfiguration und Bedienung](sdr_radio/DOCS.md)
- [Änderungsprotokoll](sdr_radio/CHANGELOG.md)
- [Dashboard-Karten](sdr_radio/dashboard)

## Bestehende Installationen

Die bisherige App im Repository HausCheckHAOS hat eine andere Supervisor-App-ID. Nicht beide Instanzen gleichzeitig betreiben: Sie verwenden denselben USB-Empfänger, Stream-Port und MQTT-Identitäten. Vor einem Installationswechsel Einstellungen und App-Daten sichern. Die App wird ausschließlich in diesem Repository weiterentwickelt. Nach erfolgreicher Migration kann die alte App deinstalliert werden. MQTT-Topic und Sensor-Identität bleiben unverändert, damit bestehende Dashboard-Karten weiter funktionieren.

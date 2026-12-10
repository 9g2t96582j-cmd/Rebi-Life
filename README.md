# Rebi Life 🌸
Private, offlinefähige Lebenszentrale (PWA) mit Aufgaben, Projekten, Zyklus, Gesundheit, Sport und Tagebuch.

## Start
Über GitHub Pages bereitstellen: Repository → Settings → Pages → Deploy from a branch → main / (root) → Save.

## Sicherheit und Datenschutz
Die App verlangt beim ersten Start ein eigenes Passwort (mindestens 10 Zeichen). Die Einträge werden im Browser per AES-GCM mit einem über PBKDF2 abgeleiteten Schlüssel in IndexedDB gespeichert. Das Passwort wird nicht gespeichert oder an GitHub übermittelt. Lokale Browserdaten sind nicht automatisch zwischen Geräten synchronisiert. Verlust des Passworts oder Löschen der Browserdaten ohne exportierte Sicherung bedeutet Datenverlust. In Einstellungen regelmässig ein verschlüsseltes Backup herunterladen.

Das öffentliche Repository enthält *keine persönlichen Gesundheits-, Finanz- oder Tagebuchdaten*. Die öffentlich hinterlegten Projektbezeichnungen sind allgemeine Vorlagen. Weitere persönliche Inhalte lassen sich nach der Einrichtung über eine private JSON-Datei importieren.

## Noch nicht umgesetzt
- Rebi Training / Rebi Climb Live-Synchronisation (derzeit manuelle Sporterfassung)
- Apple Health / Apple Watch (erfordert native iOS-HealthKit-Integration)
- Google Kalender und Push-Benachrichtigungen
- Verschlüsselter Sync zwischen mehreren Geräten

## Datenimport
In Einstellungen → Private Startdaten importieren eine eigene JSON-Datei mit \`{"projects":[...],"entries":[...]}\` auswählen. Erst nach Entsperren importieren. Es werden nur Dateien importiert, die der Benutzer selbst auswählt.

## Technologie
Vanilla HTML, CSS, JavaScript, WebCrypto, IndexedDB und Service Worker; keine externen Skripte oder Analytics.

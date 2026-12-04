# einkaufliste
Dieses Dokument hält die Implementierung von einer einkaufsliste fest.
"""
Einkaufslisten-Verwaltung
==========================
Konsolenbasiertes Python-Programm zur Verwaltung einer Einkaufsliste.

Datenmodell pro Produkt (vgl. Projektplanung, Aufgabe 2):
    - name    (str)   : Name des Produkts, z. B. "Milch"
    - menge   (float) : Menge des Produkts, z. B. 2.0
    - einheit (str)   : Einheit der Menge, z. B. "l", "kg", "Stück"
    - gekauft (bool)  : Kaufstatus

Hinweis zum Funktionsumfang
----------------------------
Diese Version verwaltet ausschließlich Produktname, Mengenangabe
(Menge + Einheit) und Kaufstatus.

Speicherformat: JSON.

Benutzung
---------
Das Programm starten mit:
    python einkaufsliste.py

Es erscheint ein Hauptmenü mit acht nummerierten Optionen. Die Auswahl
erfolgt durch Eingabe der jeweiligen Zahl (1-8). Ungültige Eingaben werden
abgelehnt und erneut abgefragt, das Programm stürzt dabei nicht ab.
"""


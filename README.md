
🚦 Ampelsteuerung mit HMI-Visualisierung — Siemens TIA Portal

Ein Automatisierungs- und Visualisierungsprojekt für eine Kreuzungsampelanlage, entwickelt im Siemens TIA Portal. Das Projekt umfasst die Steuerungslogik in FUP (Funktionsplan) sowie eine Bedienoberfläche (HMI) zur Steuerung und Überwachung der Anlage.

📋 Projektübersicht

Das System simuliert den Betrieb einer Straßenkreuzung mit Fahrzeug- und Fußgängerampeln:
• HS1, HS2, HS — Hauptsignalgeber / Fahrzeugampeln (Rot, Gelb, Grün).
• FG1, FG2 — Fußgängersignalgeber / Fußgängerampeln (Rot, Grün).
• Betriebsarten: Ein- und Ausschalten der Gesamtanlage (Anlage), Starten des Zyklus (Mode Start) und Stoppen des Ablaufs (Mode Stop).

🛠 Hardware-Konfiguration

• SPS (PLC): SIMATIC S7-300 (CPU 314C-2 DP)
• Kommunikationsprozessoren: CP 342-5 (PROFIBUS), CP 343-1 (PROFINET / Industrial Ethernet)
• Bediengerät (HMI): SIMATIC HMI TP700 Comfort

🏗 Programmstruktur (Software-Architektur)

• Main [OB1] — Zyklischer Organisationsbaustein, der den Funktionsbaustein der Ampelsteuerung aufruft.
• FB 10 [FB1] — Funktionsbaustein (programmiert in FUP), der die gesamte Ablauflogik der Ampelphasen mittels Einschaltverzögerungen (S_EVERZ / T1–T7) und Speicherfunktionen steuert.
• iDB FB 1 [DB10] — Instanz-Datenbaustein für den FB 10.
• xDB 1 [DB1] — Globaler Datenbaustein zur Speicherung der aktuellen Lampenzustände, Steuertaster und Merker für den Datenaustausch zwischen SPS und HMI.

🖥 Visualisierung (HMI — Bild_1)

Auf dem Bildschirm des Panels TP700 Comfort sind folgende Elemente umgesetzt:
1. Kreuzungsschema: Dynamische Anzeige aller Ampelsignale (Farbwechsel der Signalleuchten bei Aktivierung der entsprechenden Bits im xDB 1).
2. Bedienfeld:
	• Schalter Anlage (EIN/AUS) — Freigabe / Einschalten der Steuerung (xDB 1.Anlage_Ein).
	• Schalter Mode Start — Starten des Ampelzyklus (xDB 1.Start).
	• Schalter Mode Stop — Stoppen des Zyklus (xDB 1.Stop).
3. Systemelemente: Anzeige von Datum/Uhrzeit sowie eine Schaltfläche zum Beenden der Runtime (StopperRuntime).

🚀 Inbetriebnahme (Simulation)

1. Projektdatei Ampel_Neu im TIA Portal öffnen.
2. PLCSIM starten und die Hardware-Konfiguration sowie das Programm in die PLC_1 laden.
3. In der Projektnavigation HMI_1 [TP700 Comfort] markieren und die Simulation starten (WinCC Runtime).
4. Auf dem HMI-Bildschirm den Schalter Anlage auf EIN stellen und anschließend Mode Start aktivieren.

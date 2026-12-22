# Einsatzmodul

Alle Module unter https://einsatzmodul.github.io

| Adresse | Inhalt | Ordner |
|---|---|---|
| /lst | Leitstellen-Simulator | lst |
| /lst/orgl-friesland | Einsatzleitung (Lagekarte) | lst/orgl-friesland |
| /san, /sr, /kfz | Lager-App, jeweils im passenden Bereich | lager (die drei Ordner leiten nur dorthin) |

- Daten: Supabase (Konto stroemungsrettervarel, Region Frankfurt). `fbshim.js` leitet die alten Firebase-Adressen im Code dorthin um. Einrichtung: `tools/supabase-setup.sql`.
- `.github/workflows/mail.yml`: stündliche Mail-Prüfung (`tools/mail-check.mjs`). Hält auch die kostenlose Supabase-Datenbank wach.
- `.github/workflows/orgl-data.yml`: monatliche Aktualisierung der Kartendaten.
- Simulator-Sitzungen, die 30 Tage nicht benutzt wurden, werden automatisch gelöscht (nie die Einstellungen `LST-SIM-STANDARD`).
- Die Repos Lager-V/lager-v.github.io und lst-sim/lst-sim.github.io enthalten nur noch Weiterleitungen. Nicht löschen, sonst gehen gedruckte QR-Codes nicht mehr.

Wer die Adresse kennt, kann lesen und buchen. Die Admin-PIN ist kein echter Schutz. Keine Patientendaten eintragen.

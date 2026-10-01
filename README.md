# Mauritania: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Mauritania's case law, which global-law reads at `mauritania/national/caselaw/`.

Decisions of the courts of Mauritanie and of the international courts that judge its cases, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-supreme/`, `cour-de-cassation/`, `cour-d-etat/`, `cour-d-appel-*/`, ... `<année>/` | Decisions of the courts of Mauritanie held by Juricaf | Juricaf (AHJUCAF), pseudonymised text |
| `conseil-constitutionnel/<matière>/<année>/` | Decisions, avis and deliberations of the Conseil constitutionnel (Arabic) | conseil-constitutionnel.mr |
| `cour-supreme/<année>/` (Arabic) | Cour suprême decisions printed in its Revue (n° 1-3) whose repaired text passes the checks; front matter `text_repair` says how | coursupreme.mr Revue PDFs: text layer repaired by glyph decoding (the published layer drops ligatures and remaps digits) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the pseudonymised version it publishes.

Currently: 170 decisions from 1962-07-06 to 2026-10-01, 63.2% of the 269 published by these sources (juricaf 54; mr_conseil_constitutionnel 79; mr_cour_supreme_revue 136; mr_cour_supreme_revue_published 44; legacy_not_elsewhere {}); 96 held back (Revue text check failed: glyph artefacts left 33, Revue: decision number not found at the indexed page 29, family 16, no text 5, Revue text check failed: no readable decision date in the head 2, Revue: no number or page in the Revue index 2, Revue text check failed: date 2013-12-05 not in the decision's year 2014 1, Revue text check failed: date 2013-04-25 not in the decision's year 2014 1, sexual offence 1, Revue text check failed: date 2008-02-18 not in the decision's year 2014 1, Revue text check failed: date 2012-12-25 not in the decision's year 2014 1, Revue text check failed: date 2009-08-27 not in the decision's year 2014 1, Revue text check failed: date 2013-12-26 not in the decision's year 2014 1, Revue text check failed: date 2013-10-25 not in the decision's year 2014 1, Revue text check failed: date 2008-01-24 not in the decision's year 2013 1). By court: Cour suprême (Mauritanie) 83, Conseil constitutionnel (Mauritanie) 73, Cour criminelle de Nouakchott (Mauritanie) 9, Cour d'appel de Nouakchott (Mauritanie) 5.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.

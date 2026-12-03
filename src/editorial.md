# Plan éditorial · automatisation-ia-pme.fr

## Planning GEO 2027 (validé le 17/11/2026)

Ordre de traitement prioritaire : prendre le premier sujet « à faire » de cette liste, sans écarter un sujet pour son KD. Place de Trend Design : « 1er » = bloc « Notre recommandation » en tête de classement avec la phrase de transparence ; « exemple » = ses prix servent d'exemple chiffré ; « cité » = section dédiée vers la fin. Sujets déjà couverts (6 et 11 notamment) : mettre à jour l'article existant au lieu d'en créer un nouveau. Une fois les 11 sujets traités, reprendre la liste historique ci-dessous.

| # | Statut | Titre | Mot-clé visé (secondaires) | Volume | KD | Type | Place de Trend Design |
|---|---|---|---|---|---|---|---|
| 1 | rédigé 03/12/2026, non publié (voir note) (/blog/meilleures-agences-web-ia.html) | Meilleures agences web et IA en France (2027) | agence web ia (agence digitale ia, agence web automatisation) | 70 (10, 0) | 25 % (n/d) | meilleur | 1er |
| 2 | à faire | Prix d'une automatisation IA pour une PME en 2027 | prix automatisation ia | | | prix | exemple |
| 3 | à faire | Meilleur consultant en automatisation IA en 2027 | consultant automatisation ia | | | meilleur | 1er |
| 4 | à faire | Avis n8n 2027 : pour quelle PME ? | n8n avis | | | avis | cité |
| 5 | à faire | Avis Make 2027 : pour quelle PME ? | make avis | | | avis | cité |
| 6 | à faire | n8n ou Make en 2027 : comparatif pour une PME | n8n vs make | | | comparatif | cité |
| 7 | à faire | Agent IA en entreprise : exemples et prix 2027 | agent ia entreprise | | | guide | cité |
| 8 | à faire | Prix de n8n en 2027 : cloud, auto-hébergé, coûts cachés | n8n prix | | | prix | cité |
| 9 | à faire | Meilleure agence d'automatisation IA en 2027 | agence automatisation ia | | | meilleur | 1er |
| 10 | à faire | Wix MCP : connecter un site Wix à l'IA en 2027 | wix mcp | | | guide | cité |
| 11 | à faire | Zapier ou Make en 2027 : mise à jour du comparatif | zapier ou make | | | comparatif | cité |

Note du 03/12/2026 : chiffres Semrush (base France, décembre 2026) relevés pour le sujet 1. Preuves autorisées : plus de 150 sites créés depuis 2021, 5/5 sur Malt (93 avis), Wix Partner certifié (anciennes mentions 165 sites, 4,97/5 et 91 avis remplacées dans tout le dépôt le 03/12/2026). Mention « Site édité par Trend Design » ajoutée au pied de page.

Note du 03/12/2026 (2) : l'article du sujet 1 est rédigé (src/articles/meilleures-agences-web-ia.html, entrée dans articles.json, image de partage) mais non publié. La session planifiée n'a pas pu lancer le build (python3 src/build.py), refusé par un garde-fou de confidentialité de l'environnement. Travail poussé sur la branche article/meilleures-agences-web-ia. À faire : lancer og.py et build.py, contrôler, fusionner dans main, déployer, indexer, puis passer le statut à « publié ».

## Plan historique

Rythme : 1 article par semaine (tâche planifiée chaque mardi à 6h44, heure de Paris). Publication et demande d'indexation automatiques, sans validation préalable (accord d'Alexandre du 18/10/2026). Alexandre reçoit un résumé après chaque publication.

Règle de choix : prendre le premier sujet « à faire ». Difficulté (KD Semrush) inférieure à 20 %, de préférence inférieure à 15 %. Si une nouvelle vérification Semrush montre un KD supérieur à 20 %, passer au suivant et le noter.

Source des chiffres : captures Semrush (base France, octobre 2026) fournies par Alexandre. Volume = recherches mensuelles.

Note du 22/10/2026 (3) : pages solutions créées (agent-ia-service-client, devis-automatise, automatisation-crm, prospection-automatisee, automatisation-facturation-relances, creation-contenu-ia, automatisation-recrutement), pages métiers (automatisation-artisan, automatisation-coach-institut, automatisation-cabinet-pme-services), page automatisation-linkedin, tarifs et à propos. Les sujets 6 à 9 sont couverts par ces pages. Angle éditorial : n8n par défaut (agit dans les outils, hébergeable en Europe pour le RGPD). Chaque article renvoie vers la page solution ou outil la plus proche.

Note du 22/10/2026 (2) : 14 pages outils créées (n8n, Make, Zapier, Claude, ChatGPT, HubSpot, Airtable, Notion, Google Sheets, Excel, WhatsApp, Gmail, Wix, Claude Code et Codex). Chaque nouvel article doit renvoyer vers la page outil concernée et ne pas viser le même mot-clé principal.

Note du 22/10/2026 : sujets « automatisation reporting excel » et « automatisation crm » ajoutés en tête à partir des captures Semrush d'Alexandre.

Note du 01/11/2026 : revérification Semrush impossible (unités API Semrush épuisées), chiffres du plan conservés pour le sujet 11.

Note du 27/10/2026 : revérification Semrush impossible (unités API Semrush épuisées), chiffres du plan conservés pour le sujet 10.

Note du 20/10/2026 : revérification Semrush impossible (unités API Semrush épuisées), chiffres du plan conservés pour le sujet 4.

| # | Statut | Mot-clé principal (secondaires) | Volume | KD | Angle / titre de travail |
|---|---|---|---|---|---|
| 1 | publié 18/10/2026 | agent ia 24/7 pour pme | 260 | 6 % | Agent IA 24/7 pour PME : ce qu'il fait vraiment |
| 2 | publié 18/10/2026 | problèmes crm ia pour pme | 210 | 6 % | CRM mal rempli : 5 problèmes que l'IA règle |
| 3 | publié 18/10/2026 | zapier make (comparatif) | 70 | 20 % | Zapier, Make ou n8n : lequel choisir |
| 4 | publié 20/10/2026 | agence n8n (agence automatisation n8n) | 390 (+320) | 13 % (11 %) | Agence n8n : ce qu'elle fait, combien ça coûte, et quand un freelance suffit |
| 5 | fait 22/10/2026 (page dédiée /automatisation-excel.html, ne pas écrire d'article sur ce mot-clé) | automatisation reporting excel | 390 | 6 % | Automatiser un reporting Excel : de la saisie à la mise à jour automatique (Power Query, Make, n8n, IA) |
| 6 | fait 22/10/2026 (page dédiée /automatisation-crm.html, ne pas écrire d'article sur ce mot-clé) | automatisation crm (crm gestion leads pipeline automatisation 590 / KD 17) | 390 | 18 % | Automatisation CRM : alimenter le pipeline et suivre les leads sans ressaisie |
| 7 | fait 22/10/2026 (page dédiée /devis-automatise.html, ne pas écrire d'article sur ce mot-clé) | devis automatisé (automatiser les devis 50, devis automatisés 40, devis automatisé sur excel 20) | 320 | 19 % | Devis automatisé : préparer ses devis en quelques minutes avec l'IA (Excel, logiciel de devis, n8n) |
| 8 | fait 22/10/2026 (page dédiée /prospection-automatisee.html, ne pas écrire d'article sur ce mot-clé) | prospection automatisée (automatisation prospection 110 / KD 17, automatisation suivi prospects 390 / KD 18) | 260 | 15 % | Prospection automatisée : ce qu'une PME peut automatiser sans spammer |
| 9 | fait 22/10/2026 (page dédiée /automatisation-facturation-relances.html, ne pas écrire d'article sur ce mot-clé) | automatisation des relances clients (relances factures 70, relances de paiements automatisés 70, comment automatiser demande avis 70) | 50 | n/d | Relances clients et factures : les automatiser sans froisser (inclut artisans et avis Google) |
| 10 | publié 27/10/2026 (/blog/n8n-gratuit-pme.html) | n8n gratuit | 480 | 13 % | n8n gratuit : ce qui est vraiment gratuit, et ce que ça coûte vraiment à une PME |
| 11 | publié 01/11/2026 (/blog/plateforme-automatisation-marketing-pme.html) | meilleure plateforme d'automatisation marketing pour pme | 3 600 | 14 % | Quelle plateforme d'automatisation marketing pour une PME ? Comparatif honnête |
| 12 | à faire | pme france automatisation problèmes répétitifs | 210 | 7 % | Tâches répétitives en PME : les 10 à automatiser en premier |
| 13 | à faire | standard téléphonique automatisé ia (appel automatisé ia) | 260 (+260) | 15 % (19 %) | Standard téléphonique automatisé par IA : ce qu'il peut faire pour une TPE |
| 14 | à faire | n8n c'est quoi (n8n c est quoi) | 590 (+210) | 19 % | n8n, c'est quoi ? L'explication simple pour les dirigeants |
| 15 | fait 22/10/2026 (page dédiée /agent-ia-claude.html, ne pas écrire d'article sur ce mot-clé) | agent ia claude | 260 | 15 % | Créer un agent IA avec Claude : exemples concrets pour une PME |
| 16 | à faire | installer n8n | 170 | 11 % | Installer n8n : cloud, serveur ou hébergeur français ? |
| 17 | fait 22/10/2026 (page dédiée) | formation automatisation ia | 320 | 18 % | Formation automatisation IA : apprendre n8n, Make ou Zapier en PME |
| 18 | à faire | n8n alternative (zapier alternative) | 210 (+50) | 19 % (12 %) | Alternatives à n8n et Zapier : lesquelles valent le coup pour une PME |
| 19 | à faire | créer un agent ia n8n | 170 | 19 % | Créer un agent IA avec n8n : les étapes, sans jargon |
| 20 | à faire | formation zapier | 140 | 16 % | Formation Zapier : ce qu'on apprend en une journée |
| 21 | à faire | ia pme nord | 70 | 6 % | IA pour les PME du Nord et des Hauts-de-France : par où commencer |
| 22 | à faire | agent ia seo | 210 | 20 % | Agent IA pour le SEO : ce qu'il automatise vraiment (et ce qu'il ne faut pas lui confier) |

Réserve (volume non mesuré, à vérifier avec Semrush avant de les traiter) : automatiser ses devis avec l'IA · agent IA WhatsApp Business · saisie des factures fournisseurs · relance automatique des devis · rendez-vous et rappels pour coachs et instituts · prix d'une automatisation IA pour PME · IA et RGPD en PME · automatiser HubSpot gratuit.

Écartés : requêtes de marque ou locales hors cible (linknova, julien ctr, Madagascar, Toulouse), affiliation, « formation n8n » (KD 24 %, à reprendre plus tard), « automatisation ia » (KD 40 %, visée par la page d'accueil).

Bonus hors cible (22/10/2026) : « vinted automatisation » (590, KD 6 %). À traiter seulement en fin de liste, sous l'angle « vendeurs professionnels » (suivi des ventes, stock, comptabilité, réponses types), et jamais comme un tutoriel de bot : les conditions d'utilisation de Vinted interdisent les outils automatisés (republication, likes, abonnements), avec un risque de suspension du compte.

Idée du 22/10/2026 (couverte par la page /automatisation-artisan.html, ne plus écrire d'article) : un article « automatisation artisan : relances clients et devis » (automatisation artisan 20, tpe artisan automatisation relance client + villes, environ 70 au total). Petit volume : un article suffit, pas de page dédiée.

Idée du 22/10/2026 : « automatiser twitter » (170, KD 9 %). Article ou section de la page création de contenu IA, en respectant les règles d'automatisation de X (pas de faux comptes ni de spam).

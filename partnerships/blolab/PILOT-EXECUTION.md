# CEE-PILOT-BLOLAB-001 — Digital Green IT Collection & Refurbishment
Proposition conditionnelle, pas de projet contractualisé. Réutiliser les Labs existants, ne pas créer de neuvième Lab autonome.
## Parcours et architecture candidate
Formulaire existant (ne pas remplacer sans accord) → import CSV ou API autorisée via FastAPI → qualification et collecte (ODK si nécessaire, PostGIS/QGIS) → inventaire Snipe-IT → réparation et stocks ERPNext → preuve de sécurisation et destination → Superset. Keycloak pour accès, PostgreSQL pour événements, OPA pour contrôles. Identifiant unique actif/lot, événements horodatés, idempotence, journal d'audit ; aucune donnée personnelle dans GitHub. Choix définitifs après audit des outils, versions, licences et dépendances.
## Lots et responsabilités proposées
| Lot | Référence historique | Responsable proposé | Charge indicative |
|---|---|---|---|
| Découverte et cartographie | #389 #411 | Africa SCALER + Solutions Engineer | 2 JP |
| Collecte et réception | #369 #363 | BUILD intégration | 2 JP |
| Inventaire et ITAD | #364 | BUILD sécurité | 2 JP |
| Réparation et stocks | #368 #365 | BUILD ERP | 3 JP |
| Contrôles et indicateurs | #366 #370 | Data/OPERATE | 3 JP |
| Recette et transfert | #371 #375 | Practice Lead + OPERATE | 2 JP |
Total indicatif 14 JP, hors opérations physiques, à réduire selon réutilisation ; responsables nominatifs à désigner.
## Étapes conditionnelles
G0 : accord pour entretien. G1 : compte rendu validé, sponsor, besoins et périmètre. G2 : démonstrateur synthétique en deux sprints, décision GO/NO GO. G3 : convention signée, validation juridique/HSE, protection des données, opérateurs autorisés, budget et responsabilités. G4 : pilote réel limité, proposé à 30 actifs maximum, uniquement après G3. G5 : recette conjointe, bilan et décision de déploiement. Aucun traitement physique ou effacement réel en G2.
## Recette proposée
30 actifs fictifs, 5 demandes, 3 ateliers fictifs ; 100% identifiants uniques ; rejeu sans doublon ; refus de clôture si preuve manquante ; contrôle accès par rôle ; restauration testée ; bilan entrée/sortie/stock et écarts justifiés ; aucune donnée personnelle dans les exports publics. Mesurer délais de collecte, taux de dossiers complets, réemploi effectif, preuves d'effacement et destination finale séparément. Seuils du pilote réel à contractualiser.
## Sécurité et conformité
NIST SP 800-88r2 [référence](https://csrc.nist.gov/pubs/sp/800/88/r2/final) ; [Bâle](https://www.basel.int/Implementation/Ewaste/EwasteAmendments/Overview/tabid/9266/Default.aspx), [Bamako](https://www.unep.org/en/where-we-work/africa/bamako-convention), droit béninois à confirmer. Pas de transfert transfrontalier sans revue juridique et autorisations ; pas de traitement de batteries dangereuses par personnels non qualifiés. Effacement par personnel autorisé, avec méthode validée, vérification et preuve ; matériel non effaçable orienté vers prestataire habilité. Minimisation des données, consentement/base légale à déterminer, durée de conservation, chiffrement, sauvegardes, gestion incidents, secrets hors Git. Aucun certificat environnemental promis.
## Commercialisation et pérennisation
ADVISE : diagnostic et cadrage ; BUILD : intégration du minimum viable ; OPERATE : supervision, qualité et support après recette. Réutiliser offres historiques #377, #396, #397, #376, #378, #394, #410 ; aucun nouveau SKU ou tarif. Chiffrage après découverte ; aucun financement acquis. Accord sur propriété des données, licences des composants et livrables, réversibilité, SLA numérique, responsabilité des opérations physiques, gouvernance et modalités de sortie. Meetup #371/#375 : démo générique sans nom ni données client sans consentement. Upstream : documentation/tests génériques Snipe-IT, ERPNext, OPA après validation des mainteneurs ; pas de ticket créé.

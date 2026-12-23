# CLAUDE.md — Contexte module infrastructure

## Aperçu (Overview)

`infrastructure` est un module externe Dolibarr de structuration et organisation des documents commerciaux :

- ajout de titres, sous-titres et sous-totaux (jusqu'à 9 niveaux hiérarchiques) sur propositions, commandes, factures et documents fournisseurs,
- insertion de lignes de texte libre entre les lignes standards,
- réorganisation des lignes par glisser-déposer (drag & drop),
- options d'affichage PDF : masquage, impression en liste ou en mode condensé, répétition d'en-tête,
- dictionnaire de textes libres réutilisables (`c_infrastructure_free_text`),
- sommaire rapide flottant (depuis 3.30.1) pour naviguer entre titres dans les documents longs,
- support des factures de situation (avancement de travaux) avec préservation des structures.

Informations module (issues du code et du changelog local) :

- Éditeur : InfraS - Sylvain Legrand (fork maintenu, basé sur l'original ATM Consulting)
- Numéro module : `550090`
- Position dans la famille (`module_position`) : `100004` — famille `DOLINFRAS_FAMILY` « Dolibarr LTS by InfraS » quand dolinfras est activé
- Licence : GPL v3+
- Compatibilité Dolibarr : `21.0.0` à `24.x.x`
- Compatibilité PHP : `7.4` à `8.4`
- Dernière version locale : `21.9.1` (2026-12)
- Schéma de numérotation : depuis `18.1.0`, le module aligne sa version majeure sur la version minimale de Dolibarr supportée (même convention que `infraspackplus`). Format : `<dolibarrMin>.<mineur>.<patch>`. Les versions antérieures (jusqu'à `3.30.1`) suivaient une numérotation indépendante.
- Dépendance obligatoire : aucune
- Conflit : module **Milestone/Jalon** (iNodbox) — les deux modules ne peuvent pas être activés simultanément
- Emplacement : `htdocs/custom/infrastructure/`

Convention de lecture du descripteur :

- Explications fonctionnelles en français
- Identifiants techniques conservés en anglais (`hooks`, classes, méthodes, constantes, clés de configuration)

## Structure (Summary)

```text
htdocs/custom/infrastructure/
├── CLAUDE.md
├── LICENSE
├── README.md
├── admin/
│   ├── about.php
│   ├── changelog.php
│   └── infrastructuresetup.php
├── backport/
│   └── v19/
│       └── core/
│           └── class/
│               └── commonhookactions.class.php
├── class/
│   ├── actions_infrastructure.class.php
│   ├── api_infrastructure.class.php
│   ├── infrastructure.class.php
│   ├── staticPdf.model.php
│   └── subInfrastructureJsonResponse.class.php
├── config.php
├── core/
│   ├── lib/
│   │   ├── infrastructure.lib.php
│   │   ├── infrastructureAdmin.lib.php
│   │   ├── infrastructureMigrateSubtotal.lib.php
│   │   └── infrastructureMigrateSoustotal.lib.php
│   ├── modules/
│   │   └── modInfrastructure.class.php
│   ├── tpl/
│   │   ├── infrastructureline_edit.tpl.php
│   │   ├── infrastructureline_total.tpl.php
│   │   ├── infrastructureline_row_document.tpl.php
│   │   ├── infrastructureline_row_shipment.tpl.php
│   │   ├── infrastructureline_row_shipping.tpl.php
│   │   ├── infrastructureline_view.tpl.php
│   │   ├── lineol/
│   │   │   ├── header.tpl.php
│   │   │   └── row.tpl.php
│   │   └── originproductline.tpl.php
│   └── triggers/
│       └── interface_90_modInfrastructure_infrastructuretrigger.class.php
├── css/
│   ├── NeuropolRegular.ttf
│   ├── puentebold.ttf
│   ├── infrastructure.css.php
│   └── summary-menu.css.php
├── docs/changelog.xml
├── img/
├── js/
│   ├── infrastructure.lib.js
│   └── summary-menu.js
├── langs/
│   ├── en_US/infrastructure.lang
│   ├── es_ES/infrastructure.lang
│   ├── fr_FR/infrastructure.lang
│   └── it_IT/infrastructure.lang
├── script/
│   ├── interface.php
│   ├── migrate-from-subtotal.php
│   └── migrate-from-soustotal.php
└── sql/
    ├── data.sql
    ├── llx_c_infrastructure_free_text.sql
    └── update.sql
```

## Descripteur module (Module descriptor : `modInfrastructure`)

Dans `core/modules/modInfrastructure.class.php` :

- **Module parts** :
	- `triggers` : 1 trigger (priorité 90)
	- `tpl` : override `originproductline.tpl.php` + 6 templates dédiés (`infrastructureline_*.tpl.php`)
	- `css` : `/infrastructure/css/infrastructure.css.php` (le CSS `summary-menu.css.php` est chargé à la volée par `actions_infrastructure`)
	- `hooks` : 26 contextes (`invoicecard`, `invoicesuppliercard`, `propalcard`, `supplier_proposalcard`, `ordercard`, `ordersuppliercard`, `odtgeneration`, `orderstoinvoice`, `orderstoinvoicesupplier`, `admin`, `invoicereccard`, `consumptionthirdparty`, `ordershipmentcard`, `expeditioncard`, `deliverycard`, `paiementcard`, `referencelettersinstacecard`, `shippableorderlist`, `propallist`, `orderlist`, `invoicelist`, `supplierorderlist`, `supplierinvoicelist`, `cron`, `pdfgeneration`, `checkmarginlist`, `api` depuis 21.8.9). Les contextes sont lus par Dolibarr dans la constante `MAIN_MODULE_INFRASTRUCTURE_HOOKS` (posée à l'activation), pas dans le fichier : un contexte ajouté au descripteur n'agit sur une instance déjà active qu'après mise à jour de la constante ou réactivation du module
- **Dépendances** : aucune
- **Conflit** : `modMilestone` (iNodbox) — `conflictwith = array('modMilestone')`
- **Dictionnaires** : 1 (`c_infrastructure_free_text` — colonnes `rowid`, `label`, `content`, `active`, `entity`)
- **Boxes** : aucune
- **Cron** : aucune tâche
- **Permissions** : aucune (accès via les droits Dolibarr standards des documents concernés)
- **ExtraFields** : créés automatiquement à l'activation sur `propaldet`, `commandedet`, `facturedet`, `supplier_proposaldet`, `commande_fournisseurdet`, `facture_fourn_det`
- **Famille** : `DOLINFRAS_FAMILY` si dolinfras est activé, sinon `'Modules '.$langs->trans('basenameInfrastructure')`
- **Constantes prédéfinies** (dans `$this->const`) :
	- `INFRASTRUCTURE_PDF_TITLE_STYLE_IF_HIDDEN_LINES` (défaut `I`)
	- `INFRASTRUCTURE_ALLOW_ADD_BLOCK` / `INFRASTRUCTURE_ALLOW_EDIT_BLOCK` / `INFRASTRUCTURE_ALLOW_REMOVE_BLOCK` (défaut `1`)
	- `INFRASTRUCTURE_TITLE_STYLE` (défaut `BU`) — sert aussi de fallback PDF si `INFRASTRUCTURE_PDF_TITLE_STYLE` est vide
	- `INFRASTRUCTURE_TOTAL_STYLE` (défaut `B`) — idem fallback PDF si `INFRASTRUCTURE_PDF_TOTAL_STYLE` est vide
	- D'autres constantes par défaut (~30) sont chargées via `sql/data.sql` lors de l'activation

### Initialisation (Lifecycle : `init()`)

`init()` effectue dans l'ordre :

1. Vérification du conflit avec `modMilestone` (blocage si activé)
2. Chargement SQL via `_load_tables('/infrastructure/sql/')` : création de `llx_c_infrastructure_free_text` et insertion des constantes `data.sql`
3. **Migration depuis le module `subtotal` si `isModEnabled('subtotal')`** (voir section dédiée). En cas d'échec, `$this->error` est positionné et `init()` retourne `0` → activation annulée
4. Création des ExtraFields sur les 6 tables de lignes :
	- `show_total_ht` / `show_reduc` / `infrastructure_show_qty` (sur sous-totaux)
	- `hideblock` / `show_table_header_before` / `print_as_list` / `print_condensed` (sur titres)
5. Désactivation conditionnelle du sommaire rapide si `oblyon` actif avec `MAIN_MENU_INVERT`
6. **Migration depuis le module `soustotal` (Iouston) si `infrastructure_hasSoustotalData()` est vrai** (voir section dédiée), puis désactivation et nettoyage de soustotal
7. Appel de `$this->_init()` standard

### Mise à jour sans réactivation (Lifecycle : `postUpdate()`)

`postUpdate($dryrun)` (21.8.16) est appelée par les migrations de build de dolinfras (`dolinfras_fix_drift()`, script `dolinfras_migrate.php` lancé par InfraSTools) quand le module a été réinitialisé ou que sa version a changé depuis le dernier contrôle. Elle rejoue la partie d'`init()` sûre sur un module actif : extrafields de ligne manquants (même liste qu'`init()`, via `infrastructure_addExtraField()`, idempotente) et conversion des lignes encore en `special_code` 104777 (`infrastructure_migrateSpecialCode()`, comptage puis conversion). Les migrations depuis subtotal et soustotal, qui désactivent ces modules, restent dans `init()` seul. Tout extrafield ou migration ajouté à `init()` doit aussi être ajouté ici ; `$dryrun = 1` ne doit rien écrire.

### Désactivation (Lifecycle : `remove()`)

`remove()` délègue à `_remove()` sans nettoyage spécifique : ExtraFields et constantes sont conservés pour permettre une réactivation sans perte de données.

### Migration depuis le module subtotal (Migration from subtotal)

Le module `infrastructure` est un fork/remplacement du module `subtotal` (ATM Consulting). À l'activation, si `isModEnabled('subtotal')` est vrai, une migration automatique est déclenchée depuis `init()`.

**Fichiers impliqués** :

- `core/lib/infrastructureMigrateSubtotal.lib.php` :
	- `infrastructure_migrateFromSubtotal($db, $conf, $dryRun, $logger)` — migration atomique (transaction), retour `['success' => bool, 'errors' => string[]]`
	- `infrastructure_cleanupSubtotal($db, $conf, $logger)` — désactivation + nettoyage, retour `1` / `0`
- `script/migrate-from-subtotal.php` — wrapper CLI/web (admin requis, simulation par défaut)

**Séquence dans `init()`** : dry-run → exécution réelle → cleanup. Toute étape qui échoue annule l'activation.

**Opérations de migration** :

| Étape | Opération |
|-------|-----------|
| 1/3 — Constantes `llx_const` | `SUBTOTAL_*` → `INFRASTRUCTURE_*` (gestion des doubles occurrences `SUBTOTAL_SUBTOTAL_*`). Cas particulier : `NO_TITLE_SHOW_ON_EXPED_GENERATION` → `INFRASTRUCTURE_NO_TITLE_SHOW_ON_EXPED_GENERATION`. Si la constante cible existe déjà pour la même entity, l'ancienne est supprimée |
| 2/3 — ExtraField `subtotal_show_qty` → `infrastructure_show_qty` | Sur les 6 tables de lignes : `UPDATE llx_extrafields` + `ALTER TABLE ..._extrafields CHANGE COLUMN`. Les autres ExtraFields (`show_total_ht`, `show_reduc`, `hideblock`, `show_table_header_before`, `print_as_list`, `print_condensed`) ont des noms identiques |
| 3/3 — Dictionnaire `c_subtotal_free_text` → `c_infrastructure_free_text` | Copie des lignes absentes de la cible (dédoublonnage `label` + `entity`) |

**Opérations de cleanup** : appel de `modSubtotal->remove('')`, suppression des résidus `MAIN_MODULE_SUBTOTAL*` et `SUBTOTAL_*` dans `llx_const`, `DROP TABLE IF EXISTS llx_c_subtotal_free_text`.

**Utilisation manuelle** :

- Web simulation (par défaut) : `.../custom/infrastructure/script/migrate-from-subtotal.php`
- Web exécution : `?confirm=yes` (+ `&cleanup=yes` pour nettoyer)
- CLI : `php migrate-from-subtotal.php confirm [cleanup]`

Clés de traduction : `InfrastructureMigrateSubtotalFailed`, `InfrastructureMigrateSubtotalRealRunFailed`, `InfrastructureCleanupSubtotalFailed`.

### Migration depuis le module soustotal (Iouston — modSousTotal)

En plus du Sous-Total d'ATM, le module remplace aussi le **Sous-Total de Iouston** (`modSousTotal`, numéro 446160), dont le **modèle de données est structurellement différent** (aucun renommage de constantes ne s'applique). À l'activation, une migration dédiée est déclenchée depuis `init()` dès que `infrastructure_hasSoustotalData()` est vrai : module actif dans une entité (`MAIN_MODULE_SOUSTOTAL`), définitions d'extrafields `soustotal_*` ou colonne `soustotal_type` dans une table d'extrafields de lignes. Jusqu'en 21.8.19, le test était `isModEnabled('soustotal')` : un soustotal désactivé avant l'activation d'infrastructure (son `remove()` conserve ses extrafields) laissait ses titres et sous-totaux non repris.

**Différence de modèle** (source Iouston vs cible infrastructure) :

- Lignes spéciales identifiées **uniquement** par l'extrafield `options_soustotal_type` (1 = titre, 2 = sous-total, 3 = texte libre) et le niveau par `options_soustotal_level` — `special_code`/`qty`/`product_type` ne sont **pas fiables** (la migration ATM→soustotal les avait remis à 0). Cible : `special_code = 550090` + `product_type = 9` + `qty` (titre = niveau ; sous-total = 100 − niveau ; texte libre = 50).
- Texte des titres et sous-totaux : soustotal l'écrit dans `description` et laisse `label` vide ; infrastructure lit le titre dans `label` sur les documents clients (formulaire d'édition, numérotation, titre parent concaténé au sous-total) et dans `description` sur les documents fournisseurs.
- Saut de page `options_soustotal_page_break` → `info_bits = 8`. Repli `options_soustotal_hidden` → extrafield `hideblock` (dans les deux modules, état de repli à l'écran).
- Dictionnaire `c_predefined_texts` (colonnes `rowid, code, label, description, rang, color, entity, active`) → `c_infrastructure_free_text` (`description` → `content`).
- Constantes `SOUSTOTAL_*` (couleurs **par niveau** `SOUSTOTAL_NIVEAU_%d_{PDF|FICHE}_*`) → `INFRASTRUCTURE_*` (couleurs **globales**), référence **NIVEAU_1**, le sous-total reprenant la couleur du titre.

**Fichiers impliqués** :

- `core/lib/infrastructureMigrateSoustotal.lib.php` :
	- `infrastructure_hasSoustotalData($db)` — détection des données soustotal à reprendre (déclencheur d'`init()`), retour `bool`
	- `infrastructure_migrateFromSoustotal($db, $conf, $dryRun, $logger)` — migration atomique (transaction), retour `['success' => bool, 'errors' => string[]]`
	- `infrastructure_cleanupSoustotal($db, $conf, $logger)` — désactivation + nettoyage, retour `1` / `0`
- `script/migrate-from-soustotal.php` — wrapper CLI/web (admin requis, simulation par défaut)

**Séquence dans `init()`** : dry-run → exécution réelle → cleanup. Bloc **placé après la création des ExtraFields** (le report `soustotal_hidden` → `hideblock` écrit dans la colonne `hideblock`, qui doit exister au préalable). Toute étape qui échoue annule l'activation. Bloc indépendant de celui du subtotal ATM (les deux modules ont des noms techniques distincts : `subtotal` vs `soustotal`).

**Opérations de migration** :

| Étape | Opération |
|-------|-----------|
| 1/3 — Lignes de documents | Sur les 6 tables `*det` : `UPDATE ... JOIN *_extrafields` — réencode `special_code`/`product_type`/`qty` selon `soustotal_type`+`soustotal_level` (garde d'idempotence `special_code <> 550090`), `info_bits = 8` si `soustotal_page_break`, `hideblock = 1` si `soustotal_hidden` (gardé par `SHOW COLUMNS`), backfill de la description depuis `c_predefined_texts` si vide ; sur `propaldet`, `commandedet`, `facturedet` et `facturedet_rec`, texte des titres et sous-totaux reporté de la description vers le libellé (HTML retiré, description vidée) s'il tient en 255 caractères, plus long laissé dans la description (21.8.20) |
| 2/3 — Dictionnaire | `c_predefined_texts` → `c_infrastructure_free_text` (`description` → `content`, dédoublonnage `label` + `entity`) |
| 3/3 — Constantes | **Multi-entité** : découvre les entités possédant des `SOUSTOTAL_*`, puis pour chacune mappe récapitulatifs par document, couleurs et styles (B/U/I) du NIVEAU_1 → `INFRASTRUCTURE_*` (upsert SQL direct, pas de dépendance à `dolibarr_set_const`) |

**Opérations de cleanup** : appel de `modSousTotal->remove('')`, suppression des résidus `MAIN_MODULE_SOUSTOTAL*` et `SOUSTOTAL_*` dans `llx_const`, `DROP TABLE IF EXISTS llx_c_predefined_texts`, suppression des ExtraFields `soustotal_*` orphelins (définitions + colonnes). Les opérations DDL (`DROP TABLE`/`ALTER TABLE`) auto-commitent en MySQL/MariaDB — le cleanup n'est donc pas rejouable par rollback et ne doit s'exécuter qu'après une migration réelle réussie.

**Utilisation manuelle** :

- Web simulation (par défaut) : `.../custom/infrastructure/script/migrate-from-soustotal.php`
- Web exécution : `?confirm=yes` (+ `&cleanup=yes` pour nettoyer)
- CLI : `php migrate-from-soustotal.php confirm [cleanup]`

Clés de traduction : `InfrastructureMigrateSoustotalFailed`, `InfrastructureMigrateSoustotalRealRunFailed`, `InfrastructureCleanupSoustotalFailed`.

## Fonctionnement principal (Core behavior)

Le module s'appuie sur :

- `class/actions_infrastructure.class.php` — classe `ActionsInfrastructure`, hooks d'injection sur les documents,
- `class/infrastructure.class.php` — classe métier `TInfrastructure` (identification des lignes, calculs, manipulations — toutes méthodes statiques),
- `class/api_infrastructure.class.php` — classe `Infrastructure` (API REST),
- `core/lib/infrastructure.lib.php` — helpers génériques,
- `core/lib/infrastructureAdmin.lib.php` — helpers des pages d'administration (onglets, backup/restore, changelog),
- `core/tpl/originproductline.tpl.php` — override du rendu des lignes spéciales lors de la copie depuis un document d'origine,
- `core/tpl/infrastructureline_*.tpl.php` — templates dédiés (vue / édition / sous-total / row document / row shipment / row shipping),
- `core/triggers/interface_90_modInfrastructure_infrastructuretrigger.class.php` — préservation des structures sur événements documentaires,
- `js/infrastructure.lib.js` — helpers drag & drop et titres,
- `js/summary-menu.js` — sommaire rapide flottant (depuis 3.30.1),
- `css/infrastructure.css.php` + `css/summary-menu.css.php` — styles (adaptation oblyon automatique).

### Types de lignes spéciales

Le module ajoute 3 types de lignes spéciales identifiées par `special_code = 550090` (numéro du module) et `product_type = 9`. Le type est distingué par la valeur de `qty` :

| Type | Valeur `qty` | Description |
|------|-------------|-------------|
| **Titre** | 1 à 9 | En-tête de section (niveaux 1 à 9) |
| **Sous-total** | 91 à 99 | Ligne de totalisation intermédiaire (niveaux 1 à 9) |
| **Texte libre** | 50 | Bloc de texte explicatif |

Le niveau d'un titre/sous-total est accessible via `TInfrastructure::getNiveau(&$line)`.

### Logique de calcul des sous-totaux

Pour un sous-total à la position N, on remonte dans les lignes précédentes jusqu'au titre parent (ou au sous-total de même niveau), puis on somme :

- **Total HT** — lignes standards du bloc,
- **Quantité totale** — si option `infrastructure_show_qty` activée,
- **Réduction totale** — si option `show_reduc` activée,
- **TVA** — répartition par taux.

Le calcul exclut automatiquement :

- les lignes spéciales du module (titres, sous-totaux, textes libres) — détection via `TInfrastructure::isModInfrastructureLine()`,
- les lignes masquées par `hideblock = 1` sur le titre parent,
- les lignes de remise du module `infrasdiscount` (via leur `special_code`).

Implémentation principale : `TInfrastructure::getTotalBlockFromTitle(&$object, &$line)`.

### Gestion du drag & drop

Drag & drop natif Dolibarr (`ajaxBlockOrderJs($object)`) renforcé par `js/infrastructure.lib.js` pour la détection des lignes filles d'un titre (`getInfrastructureTitleChilds`). Les sauvegardes de rang passent par `script/interface.php` (endpoint AJAX). Sous-totaux recalculés automatiquement après réorganisation.

### Sommaire rapide flottant (depuis 3.30.1)

Bouton flottant (coin inférieur droit) dépliant un menu listant tous les titres du document. Désactivable via `INFRASTRUCTURE_DISABLE_SUMMARY` et adapté automatiquement au thème `oblyon` (compensation des barres sticky `FIX_AREAREF_CARD` et `FIX_STICKY_TABS_CARD`).

## Hooks et comportement (Hook behavior)

La classe `ActionsInfrastructure` (`class/actions_infrastructure.class.php`) expose les méthodes de hook suivantes :

| Méthode | Contextes utilisés | Rôle |
|---------|-------------------|------|
| `printFieldListSelect` | `consumptionthirdparty` | Injection dans la liste de consommation du tiers |
| `printFieldListWhere` | `propallist`, `orderlist`, `invoicelist`, `supplierorderlist`, `supplierinvoicelist`, `shippableorderlist`, `checkmarginlist` | Exclusion des lignes spéciales des listes / recherches |
| `editDictionaryFieldlist` / `createDictionaryFieldlist` | `admin` | Champs spécifiques du dictionnaire `c_infrastructure_free_text` |
| `formObjectOptions` | cartes de documents | Injection de formulaires et du sommaire JS |
| `formBuilddocOptions` | cartes de documents | Options dans la zone de génération PDF (récap, etc.) |
| `addMoreActionsButtons` | cartes de documents | Boutons d'action : ajouter titre, sous-total, texte libre, dupliquer |
| `doActions` | cartes de documents | Traitement add/edit/remove de blocs, duplicate, hideblock |
| `printObjectLine` | cartes de documents | Override complet du rendu des lignes spéciales (titres, sous-totaux, textes libres). Le tpl `infrastructureline_row_document.tpl.php` rend lui-même la cellule « Opt » (checkbox pour titres, vide pour totaux/freetexts) quand `INFRASTRUCTURE_MANAGE_OL` est actif |
| `infrasprojectEnrichObjectLineTitle` | cartes de documents | Sous-hook exposé par InfraSProject : retourne via `$this->resprints` le `<th class="infrastructure_ol">Opt</th>` que InfraSProject injecte dans son en-tête juste avant `.linecolmove` (cf. *Colonne « Opt »* dans les notes techniques) |
| `infrasprojectEnrichObjectLine` | cartes de documents | Sous-hook exposé par InfraSProject : retourne via `$this->resprints` le `<td class="infrastructure_ol">` avec checkbox pour les lignes standards (chaîne vide pour les lignes spéciales infrastructure, déjà gérées par le tpl `infrastructureline_row_document.tpl.php`) |
| `printOriginObjectLine` / `printOriginObjectSubLine` | création depuis objet d'origine | Affichage des lignes spéciales dans les tables d'origine |
| `ODTSubstitutionLine` | `odtgeneration` | Substitution de variables dans les documents ODT |
| `pdf_writelinedesc` | `pdfgeneration` | Hook natif Dolibarr : construit le libellé de chaque ligne spéciale avant rendu (sur les sous-totaux : concaténation du libellé complet du titre parent si `INFRASTRUCTURE_CONCAT_TITLE_LABEL_IN_TOTAL_LABEL`, sinon ajout de sa seule numérotation si `INFRASTRUCTURE_USE_NUMEROTATION`), remplace les variables de substitution (`__EXTRAFIELD_XXX__`, `__REF__`…) du libellé et de la description par `infrastructure_pdfSubstitute()` (21.9.1), gère les sauts de page puis délègue à `pdfAddTitle` / `pdfAddTotal` |
| `pdfAddTitle` / `pdfAddTotal` | `pdfgeneration` | Rendu PDF spécifique des titres et sous-totaux. `pdfAddTitle()` limite la description (et le libellé d'un titre porteur de ses totaux) à la colonne Désignation quand InfraSPackPlus transmet `desc_full_line` à 0 (dernier paramètre optionnel `$descFullLine`, 21.9.1), et remet le curseur sous la description après le dessin des colonnes de totaux |
| `beforePDFCreation` | `pdfgeneration` | Préparation des lignes (factures de situation, recap), applique la numérotation (`infrastructure_addNumerotation()`) |
| `afterPDFCreation` | `pdfgeneration` | Post-traitement (page récap si configuré) |
| `beforePercentCalculation` | `pdfgeneration` | Support des factures de situation |
| `changeRoundingMode` | `pdfgeneration` | Ajustement arrondis TVA sur blocs condensés |
| `defineColumnField` | `pdfgeneration` | Colonnes personnalisées dans les PDF |
| `isModInfrastructureLine` | génération PDF / autres modules | Test d'appartenance pour modules tiers (InfraSDiscount, marge) |
| `getlinetotalremise` | `pdfgeneration` | Remplacement du calcul de total de remise par ligne |
| `afterCreationOfRecurringInvoice` | `invoicereccard` | Préserve les structures à la création depuis modèle récurrent |
| `printCommonFooter` | tous contextes | Injection de scripts communs en pied de page |
| `updateTotalPrice` | cartes de documents, `api` (21.8.9+) | Si `INFRASTRUCTURE_MANAGE_OL` et au moins une ligne OL (`special_code = 3`) : remplace `update_price()` pour exclure ces lignes des totaux du document. Depuis 21.8.11 (contrôle, somme ; PR Kytom #120) et 21.8.12 (`UPDATE`), une erreur SQL est journalisée et renvoie −1, propagé par `update_price()` : avant, le retour 0 laissait le cœur recalculer options comprises sans trace. `update_price()` du cœur n'exclut que le type 9 : sans ce hook, les options sont comptées. `api/index.php` n'initialise que le contexte `api` : avant 21.8.9 toute ligne écrite par l'API REST recalculait le document options comprises (incident Kytom, devis à 57 228,33 HT au lieu de 52 573,33 ; reproduit sur fitantanana : 3 186,58 au lieu de 186,58). `HookManager` n'exécute pas deux fois un module déclaré sur plusieurs contextes ; sous `api`, seuls `updateTotalPrice`, `changeRoundingMode` (retourne 0) et `createFrom` (réservé à `ordersuppliercard`) sont appelés Depuis 21.8.21 (cœur LTS revenu au calcul d'origine de Dolibarr), le hook applique ce calcul aux lignes hors options : règle de TVA choisie comme `update_price()` (`roundingadjust` de l'appelant, `extraparams['roundingmode']` d'une facture fournisseur, constante `MAIN_ROUNDOFTOTAL_NOT_TOTALOFROUND[_SUPPLIER]`), TVA par taux en mode 1 calculée en entiers avec l'écart porté sur la ligne en cours, situations précédentes déduites, totaux écrits au centime, en transaction ; sur l'ancien cœur à 8 décimales (`getRoundedTotals()` présent) l'écriture en pleine précision est conservée Depuis 21.8.23, sur une facture cliente, le mode de TVA mémorisé sur la facture (`extraparams['roundingmode']`, `'0'` Mode 1, `'1'` Mode 2, posé par les liens Mode 1 / Mode 2 du montant de TVA du cœur LTS, Arrondis C4) passe avant la constante, comme `update_price()` ; seul le calcul du cœur a été essayé (module inactif sur milton), ce hook reste à essayer sur une instance où Infrastructure est actif. |
| `displayMarginInfos` | cartes de documents | Si `INFRASTRUCTURE_MANAGE_OL` et au moins une ligne OL : recalcule `$parameters['marginInfo']` (passé par référence par `FormMargin::displayMarginInfos()`) via le calcul natif `getMarginInfosArray()` sur une copie du document privée des lignes OL, pour aligner le tableau des marges sur le Montant HT (21.8.2+) |

### Flux des hooks (Hook workflow)

```
Utilisateur ouvre une fiche document
    ↓
formObjectOptions() : sommaire JS + formulaires modaux de saisie
    ↓
addMoreActionsButtons() : boutons « Ajouter titre / sous-total / texte libre / dupliquer »
    ↓
doActions() : traitement des soumissions
    - add_title       → qty=1..9, product_type=9, special_code=550090
    - add_infrastructure → qty=91..99
    - add_freetext    → qty=50
    - edit_* / duplicate / hideblock / remove_block
    ↓
printObjectLine() : router vers infrastructureline_row_document/shipment/shipping.tpl.php
    ↓
JS (infrastructure.lib.js + drag & drop core) : réorganisation AJAX via script/interface.php
    ↓
Génération PDF : pdfAddTitle / pdfAddTotal / beforePDFCreation / afterPDFCreation
```

### Modes d'affichage PDF

Trois modes contrôlés par ExtraFields portés par le titre :

| Mode | ExtraField | Comportement |
|------|-----------|-------------|
| **Standard** | — | Affichage complet en mode tableau |
| **Liste** | `print_as_list = 1` | Contenu rendu sous forme de liste à puces |
| **Condensé** | `print_condensed = 1` | Affichage compact (agrégation selon options) |

Option complémentaire : `hideblock = 1` masque le détail dans le PDF (seul le titre et le sous-total restent visibles).

## Trigger et comportement (Trigger behavior)

Classe `InterfaceInfrastructuretrigger` dans `core/triggers/interface_90_modInfrastructure_infrastructuretrigger.class.php` (priorité 90).

### Événements écoutés

| Événement | Action |
|-----------|--------|
| `LINEPROPAL_INSERT` | Ajout de ligne sous un titre en cours d'édition (`AddLineUnderTitle`) |
| `LINEORDER_INSERT` | Idem sur commande |
| `LINEBILL_INSERT` | Idem + logique d'insertion spécifique facture (`LineInvoiceInsert`) |
| `LINEBILL_SUPPLIER_CREATE` | Idem sur facture fournisseur |

### Méthodes principales

| Méthode | Rôle |
|---------|------|
| `AddLineUnderTitle(&$object, $action)` | Insère la nouvelle ligne juste après le titre courant |
| `LineInvoiceInsert($object, $user)` | Cas particuliers à l'insertion d'une ligne de facture. Lignes de structure d'une facture créée pour un pourcentage de son origine (issue #379) : le cœur (`compta/facture/card.php`) multiplie la quantité de toutes les lignes d'origine par le pourcentage, acompte « sur toutes les lignes » (`valuedeposit`) et, depuis Dolibarr 18, facture standard (`valuestandardinvoice`, 1 à 99 %) ; le trigger remet les lignes `special_code = 550090` issues d'une origine au code de la ligne d'origine, lu dans la table de lignes correspondante (`getOriginStructureQty()`, 21.8.12). **Pas de division par le pourcentage** : le cœur LTS ne multiplie plus les lignes `product_type = 9` (deux boucles de `card.php`, 2026-10-07) et diviser un code intact le casse (1 → 2, 99 → 165 à 60 %) — c'est ce que faisait la PR Kytom #119 (21.8.10, fusionnée sur GitHub et déployée chez Kytom), écrite pour le cœur d'origine et incompatible avec le correctif du cœur. La division (pourcentage lu par `GETPOST`, mémorisé par facture, arrondi à l'entier) n'est plus qu'un repli si la ligne d'origine est introuvable. Avant 21.8.10 : acompte seul et division flottante (0,6 × 99 / 60 = 98,99999). **Ordre de déploiement** : ce module avant tout cœur LTS portant le correctif de `card.php` |
| `ShippingOriginLine` / `ShippingCreate` | Préservation des titres/sous-totaux lors d'expéditions. `ShippingCreate` (événement `SHIPPING_CREATE`, dans la transaction de `Expedition::create()`) appelle d'abord `ShippingRestoreStructureLines()` (21.8.18) : recrée via `create_line()` les lignes de structure demandées par l'écran de création mais écartées par le cœur (voir *Lignes de structure dans les expéditions*), puis recharge les lignes, applique `INFRASTRUCTURE_NO_TITLE_SHOW_ON_EXPED_GENERATION` (suppression de toutes les lignes du module) et supprime les blocs titre sans produit expédié |
| `CreateFromClone` | Préservation des structures lors d'un clone |
| `OrdersToInvoiceBloc` | Regroupe les lignes par commande dans un bloc titre lors d'une facturation groupée |
| `RecurringInvoiceCreate` | Préserve les structures pour les factures récurrentes |
| `SituationPercentReset` / `SituationFinal` | Gestion des factures de situation (avancement de travaux) |
| `ComprisNonCompris` | Gestion de l'option NC (Non Compris) sur les lignes |
| `OptionalLineManagement` | Lignes optionnelles (`INFRASTRUCTURE_MANAGE_OL`, événements `LINE*_INSERT` / `LINE*_MODIFY`) : `special_code = 3` sur une ligne cochée « Opt » ou placée sous un titre « Opt ». Depuis 21.8.7, sortie immédiate si la ligne n'est pas optionnelle et si `documentHasOptionalTitle()` ne trouve aucune ligne spéciale optionnelle dans le document (une requête SQL au lieu du rechargement complet du document par `getAllTitleFromLine()`) ; comparaison `infrastructure_ol = '1'` en chaîne car l'extrafield est un `varchar` (PostgreSQL refuse `varchar = integer` et annulerait la transaction). Le titre parent vient de `TInfrastructure::getAllTitleFromLine()`, corrigée en 21.8.22 (avant, un sous-bloc imbriqué dans un bloc optionnel faisait passer en option toute ligne ajoutée plus bas, incident signalé par Kytom ; une ligne absente du document en mémoire, cas du trigger d'insertion, est cherchée dans le document relu en base) : règle de parenté dans *Recherche et parcours* |
| `getShippingList` | Récupération des expéditions d'une commande pour inclusion dans les titres |
| `addToBegin` / `addToEnd` | Helpers publics statiques d'insertion |

Option introduite en 3.26.0 : la référence d'expédition peut être incluse dans le libellé des titres lors de la génération d'expéditions depuis une commande.

**Point de vigilance (depuis v21.1.5)** : `runTrigger()` est invoqué par Dolibarr pour **tous** les événements métier, pas seulement les événements `LINE*`/`SHIPPING_CREATE`/etc. listés ci-dessus — le log de débogage en tête de méthode lisait `$object->id` sans vérifier son existence, provoquant un avertissement PHP « Undefined property » sur des objets qui n'exposent pas cette propriété (ex. `TPropaleHist`, historique de devis). Un test `isset($object->id)` (repli chaîne vide) protège désormais ce log.

## Données / SQL (Data model)

Une table dictionnaire :

| Table | Description |
|-------|-------------|
| `llx_c_infrastructure_free_text` | Bibliothèque de textes libres réutilisables |

Schéma de `llx_c_infrastructure_free_text` (InnoDB) :

| Colonne | Type | Description |
|---------|------|-------------|
| `rowid` | INTEGER AUTO_INCREMENT PRIMARY KEY | Clé primaire |
| `label` | VARCHAR(255) NOT NULL | Libellé du texte libre |
| `content` | TEXT | Contenu HTML |
| `active` | TINYINT DEFAULT 1 NOT NULL | Actif ou non |
| `entity` | INTEGER DEFAULT 1 NOT NULL | Entité multi-société |

Métadonnées des blocs stockées via ExtraFields sur les lignes de documents :

| ExtraField | Tables cibles | Usage |
|------------|---------------|-------|
| `show_total_ht` | 6 tables de lignes | Sous-totaux : afficher le Total HT |
| `show_reduc` | idem | Sous-totaux : afficher la réduction totale |
| `infrastructure_show_qty` | idem | Sous-totaux : afficher la quantité totale |
| `hideblock` | propal/commande/facture + fournisseurs (sauf supplier_proposaldet) | Titres : masquer les lignes du bloc |
| `show_table_header_before` | 6 tables | Titres : répéter l'en-tête avant ce titre |
| `print_as_list` | 6 tables | Titres : impression en liste à puces |
| `print_condensed` | 6 tables | Titres : impression condensée |

## Constantes de configuration (Key settings)

Constantes actives usuelles (voir `sql/data.sql` et la page `admin/infrastructuresetup.php` pour la liste complète) :

- **Permissions globales** : `INFRASTRUCTURE_ALLOW_ADD_BLOCK` / `_EDIT_BLOCK` / `_REMOVE_BLOCK` / `_DUPLICATE_BLOCK` / `_DUPLICATE_LINE` / `_ADD_LINE_UNDER_TITLE`
- **Comportement d'insertion** : `INFRASTRUCTURE_ADD_LINE_UNDER_TITLE_AT_END_BLOCK`, `INFRASTRUCTURE_AUTO_ADD_TOTAL_ON_ADDING_NEW_TITLE`
- **ExtraFields sur titres** : `INFRASTRUCTURE_ALLOW_EXTRAFIELDS_ON_TITLE`
- **Numérotation automatique des titres** : `INFRASTRUCTURE_USE_NUMEROTATION` — préfixe hiérarchique (`1`, `1.2`, ...) ajouté au libellé des titres par `infrastructure_addNumerotation()` / `infrastructure_formatNumerotation()` (`core/lib/infrastructure.lib.php`), appliqué dans `beforePDFCreation()` avant génération PDF
- **Concaténation labels (PDF)** : `INFRASTRUCTURE_CONCAT_TITLE_LABEL_IN_TOTAL_LABEL` — ajoute le libellé complet du titre parent en fin de libellé du sous-total sur le PDF (`pdf_writelinedesc()`) ainsi que dans les cas hérités où `$line->label` est vide (contexte shipment, ODT). Sans effet sur l'affichage écran du cas courant (sous-total avec label rempli, ex. `21.1.4`+) : voir `INFRASTRUCTURE_SCREEN_CONCAT_TITLE_LABEL_IN_TOTAL_LABEL` ci-dessous. Si inactif et que `INFRASTRUCTURE_USE_NUMEROTATION` est actif, seule la numérotation du titre parent (ex. `1.2`) est ajoutée en fin de libellé du sous-total **sur le PDF** (`infrastructure_getNumerotation()`, appelée depuis `pdf_writelinedesc()`)
- **Concaténation labels (écran)** (21.2.0+) : `INFRASTRUCTURE_SCREEN_CONCAT_TITLE_LABEL_IN_TOTAL_LABEL` — ajoute le libellé complet du titre parent en fin de libellé du sous-total sur l'écran de la fiche document (`core/tpl/infrastructureline_total.tpl.php`, contexte `document`), y compris quand `$line->label` est déjà rempli (cas normal depuis l'ajout d'un libellé par défaut « Sous-total »). Constante indépendante de la variante PDF ci-dessus
- **Styles écran** : `INFRASTRUCTURE_TITLE_STYLE` (défaut `BU`), `INFRASTRUCTURE_TOTAL_STYLE` (défaut `B`) — fallback pour PDF si versions PDF vides
- **Styles PDF** (18.3.0+) : `INFRASTRUCTURE_PDF_TITLE_STYLE`, `INFRASTRUCTURE_PDF_TOTAL_STYLE` (écrasent la version écran)
- **Totaux sur titres** (18.4.0+) : `INFRASTRUCTURE_PDF_TITLE_WITH_TOTAL` (reporte Total HT et taux TVA du bloc directement sur la ligne de titre, supprime l'impression des sous-totaux)
- **Styles spéciaux** : `INFRASTRUCTURE_PDF_TITLE_STYLE_IF_HIDDEN_LINES` (défaut `I`)
- **Couleurs** : `INFRASTRUCTURE_TITLE_BACKGROUND_COLOR` / `_TOTAL_BACKGROUND_COLOR` / `_TITLE_COLOR` / `_TOTAL_COLOR` / `_TITLE_COLOR_BLOC` / `_TEXT_LINE_COLOR` (21.6.0+, défaut `000000`) — couleur dédiée aux lignes de texte libre (libellé dans `infrastructureline_view.tpl.php`, icônes Éditer/Supprimer dans `infrastructureline_row_document.tpl.php`), auparavant confondue avec `_TOTAL_COLOR` pour les icônes et absente pour le libellé
- **Couleurs PDF** : `INFRASTRUCTURE_PDF_TITLE_COLOR` / `_PDF_TOTAL_COLOR` (texte), `_PDF_TITLE_BACKGROUND_COLOR` / `_PDF_TOTAL_BACKGROUND_COLOR` (fond, éclairci par niveau), `_PDF_OL_COLOR` (lignes optionnelles). Ordre d'application du texte dans `pdfAddTitle()` / `pdfAddTotal()` : noir, puis blanc automatique sur fond sombre (`infrastructure_getPdfBackgroundStyle()`), puis couleur configurée (`infrastructure_setPdfTextColor()`, sans effet si la constante est vide). Toute remise au noir doit précéder ces deux appels : jusqu'en 21.8.12, un `SetTextColor(0, 0, 0)` placé après eux dans `pdfAddTitle()` rendait les titres noirs quel que soit le réglage, sur tous les modèles (natifs et InfraSPackPlus, qui passe par le hook `pdf_writelinedesc`). `pdfAddTitle()` remet le noir en fin de méthode (21.8.13) pour que la couleur du titre ne déborde pas sur les lignes suivantes quand il n'y a ni fond ni description
- **Affichage quantités sous-totaux** : `INFRASTRUCTURE_DEFAULT_DISPLAY_QTY_FOR_TOTAL_ON_ELEMENTS` (CSV) + variante PDF `_PDF` (18.3.0+)
- **Pliage** : `INFRASTRUCTURE_BLOC_FOLD_MODE` (`default` / `keepTitle` / `hideAll`), `INFRASTRUCTURE_HIDE_FOLDERS_BY_DEFAULT` (3.28.0+)
- **TVA** : `INFRASTRUCTURE_LIMIT_TVA_ON_CONDENSED_BLOCS` (3.28.4+)
- **Récapitulatif PDF** : `INFRASTRUCTURE_PROPAL_ADD_RECAP` / `_COMMANDE_ADD_RECAP` / `_INVOICE_ADD_RECAP`, `INFRASTRUCTURE_KEEP_RECAP_FILE`
- **Marge sur sous-totaux** : `INFRASTRUCTURE_DISPLAY_MARGIN_ON_TOTAL` (affiche le taux de marge et/ou le taux de marque du bloc dans les colonnes natives correspondantes, suivant les options Dolibarr `DISPLAY_MARGIN_RATES` / `DISPLAY_MARK_RATES` — 21.7.2+). Option dépendante (masquée si la précédente est inactive) : `INFRASTRUCTURE_DISPLAY_COST_PRICE_ON_TOTAL` (21.8.0+, désactivée par défaut) — affiche le prix de revient total cumulé du bloc dans la colonne montant (native PA HT), qui reste vide par défaut depuis que la marge brute n'y est plus affichée systématiquement
- **Lignes optionnelles (OL)** : `INFRASTRUCTURE_MANAGE_OL` (active la case « Opt »), `INFRASTRUCTURE_OL_REDUCE_PA` (vide aussi le prix de revient), `INFRASTRUCTURE_OL_SHOW_DETAILS` (21.4.0+, désactivée par défaut) — conditionne l'affichage du cumul « options non incluses » dans le libellé du sous-total (`infrastructureline_total.tpl.php`) et l'affichage de la quantité individuelle des lignes optionnelles dans les templates `lineviews` d'InfraSProject/InfraSPackPlus (sans cette option, la quantité reste masquée comme une ligne « Option » native Dolibarr classique), `INFRASTRUCTURE_PDF_OL_SHOW_DETAILS` (21.5.0+, désactivée par défaut) — équivalent PDF : même annotation dans le libellé du sous-total PDF (`pdf_writelinedesc()`, précédée d'un `<br />` depuis 21.7.1) et même déblocage de la quantité affichée pour les lignes optionnelles en PDF (`pdf_getlineqty()`), indépendante de la variante écran. Options dépendantes de `INFRASTRUCTURE_PDF_OL_SHOW_DETAILS` (visibles uniquement si celle-ci est active, cf. *Style, couleur et détails PDF des lignes optionnelles*) : `INFRASTRUCTURE_PDF_OL_SHOW_TOTAL_HT_AFTER_DESC` (21.7.1+, désactivée par défaut) — ajoute le Total HT de chaque ligne optionnelle sur une nouvelle ligne, juste après sa description, en PDF ; `INFRASTRUCTURE_PDF_OL_STYLE` / `INFRASTRUCTURE_PDF_OL_COLOR` (21.7.1+) — style (gras/souligné/italique) et couleur de texte appliqués à toutes les colonnes des lignes optionnelles en PDF
- **UI** : `INFRASTRUCTURE_HIDE_OPTIONS_BUILD_DOC`, `INFRASTRUCTURE_DISABLE_SUMMARY`, `INFRASTRUCTURE_FORCE_EXPLODE_ACTION_BTN`, `INFRASTRUCTURE_DEFAULT_CHECK_SHIPPING_LIST_FOR_TITLE_DESC`
- **Expéditions** : `NO_TITLE_SHOW_ON_EXPED_GENERATION`
- **Offsets PDF** : `INFRASTRUCTURE_PDF_TITLE_BACKGROUND_CELL_HEIGHT_OFFSET` / `_POS_Y_OFFSET`, `INFRASTRUCTURE_PDF_TOTAL_BACKGROUND_CELL_HEIGHT_OFFSET` / `_POS_Y_OFFSET`

Point de vigilance : la liste complète des constantes par défaut (~30) est dans `sql/data.sql`. Toute modification manuelle est persistante tant que le module n'est pas désactivé.

## Compatibilité modules tiers (Third-party module compatibility)

Le module est explicitement interopérable avec :

- **Sous-Total** (ATM Consulting) — version originale ; **remplacement automatique** à l'activation
- **Sous-Total** (Iouston — `modSousTotal`) — variante à modèle de données distinct ; **remplacement automatique** à l'activation (voir *Migration depuis le module soustotal*)
- **Milestone / Jalon** (iNodbox) — **CONFLIT BLOQUANT**
- **Ouvrage / Forfait** (Inovea), **Équipement** (Patas-Monkey), **Custom Link** (Patas-Monkey), **Note de Frais Plus** (Mikael Carlavan), **Ultimate** (ATM Consulting)
- **InfraSPackPlus** (InfraS) — support complet des structures dans les modèles PDF (InfraSPlus_Propal, InfraSPlus_Facture, etc.)
- **InfraSDiscount** (InfraS) — exclusion automatique des lignes spéciales infrastructure des calculs de remise via `infrasdiscount_isInfrastructureLine()`
- **Oblyon** (Inovea / InfraS) — CSS du sommaire flottant adapté ; gestion des barres sticky compensée en JS

## Conventions de développement (Development conventions)

Respecter les règles Dolibarr du dépôt parent :

- compatibilité PHP (code base Dolibarr : 7.1–8.4 ; module : 7.4–8.4 selon changelog),
- pas de framework lourd, pas de Composer en core,
- entrées utilisateur via `GETPOST*`,
- constantes via `getDolGlobalString()`, `getDolGlobalInt()`, `getDolGlobalBool()`,
- SQL sécurisé : cast `int`, échappement `$db->escape()` / `$db->escapeforlike()`,
- gestion multi-entité via `entity` / `getEntity('c_infrastructure_free_text')`,
- hooks : retourner 0 (continuer), 1 (remplacer le code standard) ou <0 (erreur),
- respect du marquage `// InfraS change` / `// InfraS add` pour les modifications ciblées dans les fichiers existants.

## Workflow recommandé après changements structurels (Recommended workflow)

Si modification SQL / descripteur / ExtraFields / hooks / trigger :

1. Désactiver puis réactiver le module
2. Vérifier les ExtraFields sur les 6 tables de lignes
3. Vérifier les constantes module (`INFRASTRUCTURE_*`)
4. Vérifier le dictionnaire `c_infrastructure_free_text`
5. Tester l'ajout de titre / sous-total / texte libre sur un devis
6. Tester le drag & drop (y compris déplacement de bloc complet)
7. Tester la conversion devis → commande → facture (préservation des structures)
8. Tester la génération PDF dans les trois modes (standard, liste, condensé)
9. Tester le sommaire rapide flottant sur un document avec plusieurs titres
10. Si thème `oblyon` actif : tester le scroll du sommaire avec `FIX_AREAREF_CARD` / `FIX_STICKY_TABS_CARD`

## Points d'attention (Watchpoints)

- `special_code = 550090` et `product_type = 9` identifient les lignes spéciales — le numéro `550090` est défini une seule fois dans la constante `modInfrastructure::MODULE_NUMBER` (reprise par `$this->numero` du descripteur), lu via `TInfrastructure::getModuleNumber()` (cache statique, **sans instancier le descripteur** depuis 21.8.7) et exposé dans `ActionsInfrastructure->module_number` (aucune valeur en dur dans les classes métier)
- Distinction titre / sous-total / texte libre via `qty` (titre : 1-9, sous-total : 91-99, texte libre : 50)
- Module **incompatible** avec `modMilestone` (iNodbox) — bloqué à l'activation
- La version locale est lue via `infrastructure_getLocalVersionMinDoli('infrastructure')` depuis `docs/changelog.xml`
- Le fork InfraS remplace l'original ATM Consulting ; éditeur affiché : `InfraS - Sylvain Legrand`
- Le drag & drop nécessite `$conf->use_javascript_ajax`
- `originproductline.tpl.php` override le rendu lors de la **copie depuis document d'origine** ; `infrastructureline_*.tpl.php` gèrent les rendus du document courant
- Sommaire rapide automatiquement désactivé si `oblyon` + `MAIN_MENU_INVERT`
- Factures de situation : méthodes de calcul dédiées pour éviter l'accumulation de TVA (DA027405, 3.29.2) ; injection de lignes TVA invisibles pour le calcul Dolibarr (DA027547, 3.29.3)
- L'inclusion de `class/techatm.class.php` (fichier disparu) a été retirée du descripteur en v21.8.8 : `dol_include_once()` tolère l'absence mais journalise « Tried to load unexisting file » à chaque instanciation (511 occurrences dans une heure de journal chez Kytom, encore en 21.8.6 où le descripteur était instancié à chaque écriture)
- Famille : `DOLINFRAS_FAMILY` si dolinfras est activé, sinon `'Modules '.$langs->trans('basenameInfrastructure')` (l'ancienne bascule `easya` sur `EASYA_VERSION` n'existe plus dans le descripteur)
- **Signatures de hooks** : jamais de valeur par défaut sur un paramètre placé avant un paramètre obligatoire (`$parameters = [], &$object`), motif déprécié en PHP 8 et sans effet (le paramètre est traité comme obligatoire) ; 13 hooks PDF corrigés en 21.8.11 (PR Kytom #120)
- **Somme des arrondis et affichage** : en règle « somme des arrondis » (`MAIN_ROUNDOFTOTAL_NOT_TOTALOFROUND` à 0), les totaux stockés restent exacts (règle de la distribution LTS, bloc « Arrondis » de `update_price()`) ; l'écart constaté par Kytom entre fiche (1 042 372,17) et PDF (1 042 372,19) venait des fiches du cœur qui affichaient le total stocké, corrigées le 2026-10-07 (fiches devis, commande, devis et commande fournisseur sur `getRoundedTotals()`, comme la fiche facture). La PR Kytom #120 (21.8.11, fusionnée sur GitHub) stockait à la place la somme des lignes arrondies depuis `updateTotalPrice` : **retirée en 21.8.12** (totaux dépendants de la présence du module, documents non retouchés laissés en écart, branche « TTC au centime » de `getRoundedTotals()` déclenchée pour tous). Ne pas réintroduire d'arrondi des totaux stockés dans ce hook. Numérotation : la base LTS a porté un temps une « 21.8.10 » de contenu différent de celle de GitHub (recopie du code au lieu de la division) ; la 21.8.12 est bâtie sur `main` 21.8.11 (entrées 21.8.10 et 21.8.11 de Kytom conservées telles quelles) pour ne plus avoir deux lignées sous un même numéro
- **Ne jamais instancier `modInfrastructure` hors des pages d'administration** : son constructeur appelle `infrastructure_test_php_ext()` et lit le changelog. Incident d'octobre 2026 (PR GitHub #114, constaté chez Kytom) : `getModuleNumber()` instanciait le descripteur au milieu de la transaction d'ajout de ligne ; la réécriture de `INFRAS_PHP_EXT_XML` (DELETE + INSERT dans `llx_const`) provoquait des deadlocks entre requêtes simultanées. MariaDB annulait toute la transaction (ligne comprise) alors que Dolibarr, en transaction imbriquée, ignorait l'erreur, enregistrait la suite hors transaction et renvoyait l'identifiant : lignes perdues en silence. Depuis 21.8.7, `getModuleNumber()` lit `modInfrastructure::MODULE_NUMBER` et `infrastructure_test_php_ext()` n'écrit la constante que si sa valeur change (l'avertissement « extension XML manquante » reste affiché à chaque appel). Même règle appliquée aux `*_test_php_ext()` des autres modules InfraS
- `infrastructure_getChangelogFile()` met en cache, par requête, le changelog local (`docs/changelog.xml`, ~150 Ko, auparavant relu à chaque instanciation du trigger) ; le changelog téléchargé (`changelogdwn.xml`) n'est jamais mis en cache car `infrastructure_dwnChangelog()` peut le réécrire pendant la requête
- `script/interface.php` : contrôle d'accès en deux temps. (1) `restrictedArea()` (droit de lecture) sur l'élément posté : paramètre `element`, ou `data[element]` envoyé par le repli des blocs (`callInterface()` du JS n'envoie que `data`) ; (2) pour toute action `set`, droit d'écriture du document (`creer`, ou `fournisseur`/`commande|facture`/`creer` ou `supplier_order|supplier_invoice`/`creer` pour les fournisseurs, comme les fiches du cœur), sinon `accessforbidden()`. Un utilisateur en lecture seule voit donc un message d'erreur AJAX au repli d'un bloc : l'affichage est replié mais l'état n'est pas enregistré

## Notes techniques et historique — lus à la demande (17/12/2026)

- `.claude/notes/notes-techniques.md` (45 Ko) : pièges, décisions et détails techniques. Avant de modifier le code concerné, y chercher le sujet par mot-clé (`grep -n "<mot>" .claude/notes/notes-techniques.md`) et lire le passage trouvé.
- `.claude/notes/historique.md` (1 Ko) : historique des versions et des changements. Avant de modifier le code concerné, y chercher le sujet par mot-clé (`grep -n "<mot>" .claude/notes/historique.md`) et lire le passage trouvé.
- Une nouvelle note technique ou une nouvelle entrée d'historique s'ajoute dans ces fichiers, pas dans ce CLAUDE.md. Ces fichiers ne partent pas dans les paquets du module (`.gitattributes` : `export-ignore`).

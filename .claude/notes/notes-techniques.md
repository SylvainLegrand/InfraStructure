# InfraStructure — notes techniques

Sections reprises mot pour mot de CLAUDE.md le 17/12/2026 (pièges, décisions et détails techniques). Lues à la demande : chercher d'abord par mot-clé (`grep -n`), puis lire le passage concerné.

## Notes techniques (Technical notes)

### Classe `TInfrastructure` (Business logic)

`class/infrastructure.class.php` — toutes les méthodes sont **statiques**.

#### Identification des lignes

```php
TInfrastructure::isTitle(&$line, $level = -1)         // Détecte un titre (optionnellement d'un niveau donné)
TInfrastructure::isTotal(&$line, $level = -1)         // Détecte un sous-total
TInfrastructure::isFreeText(&$line)                   // Détecte un texte libre
TInfrastructure::isModInfrastructureLine(&$line)      // Toute ligne spéciale du module
TInfrastructure::getNiveau(&$line)                    // Niveau hiérarchique (1-9)
TInfrastructure::hasBreakPage($line)                  // Saut de page associé
TInfrastructure::hasOlTitle(&$line)                   // Titre OL (Optionnel)
```

#### Manipulation des lignes

```php
TInfrastructure::addTitle(&$object, $label, $level, $rang = -1, $desc = '')
TInfrastructure::addTotal(&$object, $label, $level, $rang = -1)
TInfrastructure::addInfrastructureMissing(&$object, $level_new_title)
TInfrastructure::updateRang(&$object, $rang_start, $move_to = 1)
TInfrastructure::duplicateLines(&$object, $lineid, $withBlockLine = false)
TInfrastructure::doUpdateLine(&$object, $rowid, $desc, $pu, $qty, $remise_percent, ...)
```

#### Recherche et parcours

```php
TInfrastructure::getAllTitleFromDocument(&$object, $get_block_total = false)
TInfrastructure::getAllTitleWithoutTotalFromDocument(&$object, $get_block_total = false)
TInfrastructure::getAllTitleFromLine(&$origin_line, $reverse = false)
TInfrastructure::getParentTitleOfLine(&$object, $rang, $lvl = 0)
TInfrastructure::getSubLineOfTitle(&$object, $rang, $lvl = 0)
TInfrastructure::getTotalBlockFromTitle(&$object, &$line, $breakOnTitle = false)
TInfrastructure::getLinesFromTitle(&$object, $key_trad, $level = 1, $under_title = '', $withBlockLine = false, $key_is_id = false)
TInfrastructure::getLinesFromTitleId(&$object, $lineid, $withBlockLine = false)
TInfrastructure::titleHasTotalLine(&$object, &$title_line, $strict_mode = false, $return_rang_on_false = false)
TInfrastructure::getOrderIdFromLineId(int $fk_commandedet, bool $supplier = false)
TInfrastructure::getLastLineOrderId(int $fk_commande, bool $supplier = false)
```

`getAllTitleFromLine()` (21.8.22, PR Kytom #128 complétée en revue) — titres parents d'une ligne, du plus proche au plus lointain, en remontant les lignes du document :

- règle de parenté : un titre n'est parent que si son niveau est strictement inférieur au seuil courant (`$level_max`, 10 au départ). Le seuil descend au niveau de chaque parent retenu (un titre de niveau égal ou supérieur rencontré plus haut est un bloc frère, fermé par le titre plus bas) et au niveau de chaque sous-total rencontré (un sous-total de niveau N ferme tous les blocs de niveau N et plus ouverts au-dessus de lui). La remontée s'arrête dès que le seuil vaut 1. C'est la règle de `titleHasTotalLine()` en mode libre et de `getTotalBlockFromTitle()`
- historique : avant 21.8.22, un seul niveau de sous-total était mémorisé ; avec un sous-bloc imbriqué, le sous-total de niveau 2 écrasait le niveau 1 en attente et le titre de niveau 1, déjà fermé, redevenait parent des lignes placées plus bas. La pile de niveaux proposée par la PR corrigeait les blocs complets (chaque titre avec son sous-total) ; la règle du seuil couvre en plus les blocs sans sous-total propre : sous-titres frères sans sous-total (titre 1, titre 2 a, titre 2 b : « a » n'est plus parent des lignes de « b »), sous-titre fermé par le seul sous-total du niveau supérieur, sous-total orphelin
- document de travail : `$GLOBALS['object']` s'il s'agit d'un devis, d'une commande ou d'une facture client. Si la ligne n'y figure pas (ligne en cours d'insertion pendant `LINE*_INSERT`, ou document global qui n'est pas celui de la ligne, cas d'un clonage lancé depuis la fiche du document source), le document est relu en base par `fetchParentObject()` (`propaldet`, `commandedet`, `facturedet` seulement) ; ligne introuvable après relecture : tableau vide. Une ligne sans `id` est considérée en fin de document. Coût : un `fetch()` complet du document par ligne insérée, limité par la garde `documentHasOptionalTitle()` de `OptionalLineManagement` aux documents qui ont au moins un titre optionnel
- seuil de départ selon la ligne d'origine (`getParentLevelMax()`) : son niveau pour un titre (ses parents sont de niveau strictement inférieur), son niveau + 1 pour un sous-total (il appartient au bloc de son niveau, ou d'un niveau inférieur), 10 pour toute autre ligne. Avant, un sous-total de niveau 1 placé après un sous-titre optionnel sans sous-total propre héritait de l'option du sous-titre (total masqué sur le PDF)
- règle partagée (21.8.22) : le parcours est dans `getParentTitlesFromAbove()`, utilisé par `getAllTitleFromLine()` et par `getParentTitleOfLine()` ; `infrastructure_warmPDFInfrastructureCache()` applique la même règle en descendant (pile de titres ouverts de niveaux strictement croissants : un titre ferme les titres ouverts de niveau égal ou supérieur, un sous-total de niveau N ceux de niveau N et plus). Avant, `getParentTitleOfLine()` et le cache comptaient les sous-totaux sans regarder leur niveau (un sous-total annulait le premier titre rencontré) : sous-titre sans sous-total propre laissé ouvert après le sous-total du bloc, sous-titres frères vus comme imbriqués. Vérifié en revue par tirage aléatoire (6 000 documents, 57 786 lignes) : les trois fonctions donnent le même résultat qu'une référence indépendante, et rien ne change sur les documents dont chaque titre a son sous-total
- **montants des sous-totaux, même règle** : `infrastructure_get_totalLineFromObject()` et `infrastructure_getTotalLineFromObject()` somment les lignes placées entre le sous-total et le titre renvoyé par `getParentTitleOfLine($object, $rang, $lvl)` (`$lvl` = niveau du sous-total, seuil de départ `$lvl + 1`) ; sans titre, depuis le début du document. L'ancien comptage est supprimé (décision du 2026-11-19 : une seule règle pour tout). Conséquence assumée : sur un document mal formé (sous-totaux de même niveau empilés, sous-total orphelin), le montant d'un sous-total peut changer par rapport aux versions antérieures ; aucun changement quand chaque titre a son sous-total (vérifié par le même tirage : 12 348 sous-totaux, montants calculés par les deux fonctions égaux à la référence)
- `getSubLineOfTitle()` (sous-total qui ferme le bloc d'un titre, utilisé par `script/interface.php`) suit la même règle lue en descendant : premier sous-total de niveau égal ou inférieur à celui du titre ; `false` si un titre de niveau égal ou inférieur est rencontré avant. Avant, chaque titre rencontré annulait le sous-total suivant, quel qu'il soit (titre 1, titre 2, lignes, sous-total 1 : aucun sous-total trouvé pour le titre 1). `$lvl` > 0 impose le niveau du bloc (l'ancien filtre « ignorer les niveaux inférieurs à `$lvl` » n'avait aucun appelant)
- bornes de bloc alignées sur la même règle (21.8.22) : un bloc s'arrête au premier titre ou sous-total de niveau égal ou inférieur à celui de son titre.
	- `getLinesFromTitle()` / `getLinesFromTitleId()` : avant, seul un niveau strictement égal arrêtait le bloc ; un sous-titre fermé par le sous-total du niveau supérieur débordait sur les blocs suivants (titre 3 suivi d'un titre 1 : le titre 1 et ses lignes étaient rendus avec le bloc du titre 3). Avec `$withBlockLine`, seul le sous-total du même niveau est rendu avec le bloc ; celui d'un niveau inférieur appartient au bloc englobant
	- `getTotalBlockFromTitle()` : un titre de niveau égal ou inférieur ferme toujours le bloc ; `$breakOnTitle` est conservé dans la signature mais n'a plus d'effet. Avant, sans sous-total, le total d'un titre incluait les blocs frères qui le suivent
	- `getCommonVATRate()` : depuis un titre, fin au premier sous-total de niveau égal ou inférieur ; depuis un sous-total, début au titre d'où part son montant (`getParentTitleOfLine($object, $rang, $niveau)`), ou au début du document sans titre (avant : `false` sans titre de même niveau)
	- `infrastructure_applyTitleWithTotal()` (`INFRASTRUCTURE_PDF_TITLE_WITH_TOTAL`) : le total d'un sous-total est reporté sur le titre de même niveau seulement si ce titre ouvre bien son bloc ; avant, le titre de même niveau le plus proche était retenu même fermé (second sous-total de même niveau : total du titre écrasé). `removedTotals[]['parentTitleRang']` suit la même règle
	- vérification en revue (même tirage, 6 000 documents) : blocs, totaux de titre, taux communs et totaux reportés identiques à une référence indépendante ; aucun changement par rapport à la 21.8.21 quand chaque titre a son sous-total ; sur les documents mal formés, blocs, totaux de titre et montants peuvent changer
- hors règle par conception : `titleHasTotalLine()` en mode strict (`$strict_mode`) exige un sous-total du même niveau que le titre
- côté navigateur (21.8.22) : une seule fonction calcule les lignes d'un bloc, `getInfrastructureTitleChilds($item, removeLastInfrastructure)` de `js/infrastructure.lib.js`, à partir des attributs `data-level` et `data-isinfrastructure` (`title`, `infrastructure` pour un sous-total, `freetext`) posés par `infrastructure_getHtmlData()`. Elle sert au glisser-déposer d'un bloc (`infrastructure_ajaxBlockOrderJs()`, ordre ensuite enregistré par `core/ajax/row.php`), au repli des blocs (script en ligne de `actions_infrastructure.class.php`) et au sommaire flottant. Elle applique la règle de `getLinesFromTitle()` : fin du bloc au premier titre ou sous-total de niveau égal ou inférieur, sous-total rendu avec le bloc seulement s'il est du même niveau (et retiré si `removeLastInfrastructure`), niveaux comparés en nombres. Avant, le sous-total d'un niveau inférieur était rendu avec le bloc : déplacer un sous-titre sans sous-total propre emportait le sous-total du bloc englobant, le replier le masquait. Vérifiée hors navigateur (Node, DOM simulé, 6 000 documents tirés au hasard) contre la règle PHP ; pas d'essai dans un navigateur. Toute évolution de la règle côté PHP doit être reportée dans cette fonction
- script de repli, deux défauts corrigés en 21.8.22 : `doNotHiddeLines` était alimenté à partir de `doNotDisplayLines` (modes `keepTitle` / `hideAll` : les lignes des sous-titres ouverts déjà parcourus étaient perdues dès qu'un autre sous-titre ouvert suivait) ; `checkListOfLinesIdHaveTitle()` renvoyait toujours `false` (`return` dans un `forEach`), sans appelant à ce jour

#### Rendu et récapitulatif

```php
TInfrastructure::generateDoc(&$object)                                     // Régénère document (PDF + update_price)
TInfrastructure::addRecapPage(&$parameters, &$origin_pdf, $fromInfraS = 0) // Page récap en fin de PDF
TInfrastructure::concat(&$outputlangs, $files, $fileoutput = '')           // Concaténation de PDF
TInfrastructure::getFreeTextHtml(&$line, $readonly = 0)                    // HTML d'un texte libre
TInfrastructure::getTitleLabel($line)                                      // Libellé d'un titre
TInfrastructure::getHtmlDictionnary(): string                              // HTML du sélecteur du dictionnaire
TInfrastructure::getCommonVATRate($object, $lineRef)                       // Taux TVA commun d'un ensemble
```

### Système de niveaux (Level system)

Gestion hiérarchique via la valeur `qty` :

| Type | Plage `qty` | Niveaux |
|------|-------------|---------|
| Titre | 1-9 | 1 = principal, 2..9 = sous-titres |
| Sous-total | 91-99 | 91 = principal, 92..99 = sous-sous-totaux |
| Texte libre | 50 | — |

Le niveau détermine l'indentation et le style d'affichage, la portée du calcul du sous-total (un sous-total de niveau N couvre jusqu'au titre parent de niveau ≤ N), et la hiérarchie visuelle dans les PDF.

### Calcul en cascade des sous-totaux (Cascade calculation)

```
POUR un sous-total à la position N :
  1. Remonter depuis la position N-1 vers 0
  2. S'arrêter au premier titre de niveau ≤ niveau(sous-total)
     OU au premier sous-total de niveau ≤ niveau(sous-total)
  3. Sommer les lignes standards entre ces bornes
  4. Exclure les lignes spéciales infrastructure (isModInfrastructureLine)
  5. Exclure les lignes masquées (hideblock sur le titre parent)
  6. Exclure les lignes de remise (modules tiers : infrasdiscount, etc.)
```

Exemple :

```
Ligne 1 : Titre « Matériel » (qty=1)
Ligne 2 : Produit A — 100,00 €
Ligne 3 : Produit B — 200,00 €
Ligne 4 : Sous-total « Matériel » (qty=91) → 300,00 €
Ligne 5 : Titre « Services » (qty=1)
Ligne 6 : Service X — 150,00 €
Ligne 7 : Sous-total « Services » (qty=91) → 150,00 €
```

### Gestion des ExtraFields dans les calculs

- **`show_total_ht = 1`** : affiche le montant HT sur la ligne sous-total
- **`show_reduc = 1`** : cumule et affiche le total des réductions du bloc
- **`infrastructure_show_qty = 1`** : cumule et affiche la quantité totale du bloc
- **`hideblock = 1`** (titre) : masque les lignes du bloc, change le style du titre (`INFRASTRUCTURE_PDF_TITLE_STYLE_IF_HIDDEN_LINES`), les lignes cachées restent comptabilisées dans les sous-totaux suivants (selon paramétrage)
- **`show_table_header_before = 1`** (titre) : répète l'en-tête du tableau juste avant ce titre dans le PDF
- **`print_as_list = 1`** (titre) : rendu en liste à puces
- **`print_condensed = 1`** (titre) : rendu condensé ; calcul TVA adapté si `INFRASTRUCTURE_LIMIT_TVA_ON_CONDENSED_BLOCS` activé

### Override de template (Template customization)

`core/tpl/` :

| Fichier | Rôle |
|---------|------|
| `originproductline.tpl.php` | Override du rendu lors de la création depuis un document d'origine |
| `infrastructureline_view.tpl.php` | Cellule libellé (mode consultation) — contextes `'document'` et `'shipment'` |
| `infrastructureline_edit.tpl.php` | Cellule libellé (mode édition) |
| `infrastructureline_total.tpl.php` | Rendu spécifique des lignes sous-total |
| `infrastructureline_row_document.tpl.php` | `<tr>` complet en contexte fiche document principale |
| `infrastructureline_row_shipment.tpl.php` | `<tr>` complet en contexte création d'expédition depuis commande |
| `infrastructureline_row_shipping.tpl.php` | `<tr>` complet en contexte fiche shipping/delivery |

Classes CSS / attributs de données utilisés côté rendu :

- `.infrastructure_label` — libellé principal (ciblé par le sommaire rapide)
- `tr[data-isinfrastructure="title"]`, `tr[data-isinfrastructure="total"]`, `tr[data-isinfrastructure="free-text"]` — distinction au niveau DOM
- `tr[data-level="..."]` — niveau hiérarchique exposé au JS

### Alignement partiel du contexte « shipment » sur le contexte « document » (depuis 21.7.0)

Le contexte `'shipment'` de `infrastructureline_view.tpl.php` couvre 2 blocs distincts de `printObjectLine()` : bloc 2 (création d'expédition depuis une commande, `ordershipmentcard` ou `expeditioncard`+`action=create` — `$object` y est réellement la commande d'origine) et bloc 3 (fiche shipping/delivery existante — `$object` est l'Expedition/Livraison, mais `$line` y est substituée par la ligne de commande d'origine, cf. `printObjectLine()` ~L2131-2143). Cette différence de nature de `$object` explique pourquoi l'alignement n'est que partiel :

- **Style/couleur du libellé (les 2 blocs)** : `INFRASTRUCTURE_TEXT_LINE_STYLE`/`INFRASTRUCTURE_TEXT_LINE_COLOR` s'appliquent désormais uniformément quel que soit `$infrastructureViewContext`, au lieu d'utiliser `INFRASTRUCTURE_TITLE_STYLE` pour tous les types en contexte `'shipment'`. Aucune dépendance CSS/JS trouvée sur l'ancien comportement — changement sans risque.
- **Boutons de pliage des titres (bloc 2 uniquement)** : nouveau paramètre `$infrastructureShowFoldButton` (bool, défaut `false`) sur `infrastructureline_view.tpl.php`, positionné à `true` par `infrastructureline_row_shipment.tpl.php` (bloc 2) uniquement. `ActionsInfrastructure::printCommonFooter()` reconnaît les contextes `ordershipmentcard` et `expeditioncard`+`action=create` pour injecter le JS/CSS de pliage, avec résolution de l'élément porteur des données = la commande d'origine (`Commande`, ou `ucfirst(GETPOST('origin'))` en repli), pas l'Expedition. Persistance de l'état plié (extrafield `hideblock`) déjà fonctionnelle sans changement : `commandedet` porte déjà cet extrafield et `'commande'` est déjà whitelisté dans `script/interface.php`.
- **Bloc 3 délibérément exclu du pliage** : aucun extrafield `hideblock` sur `expeditiondet`/`deliverydet` ; et surtout, `$line->rang` (celui de la ligne de commande substituée) n'est **pas** dans le même espace de numérotation que `$object->lines` (celles de l'Expedition/Livraison, qui ont leur propre `rang` assigné indépendamment à l'insertion) — `TInfrastructure::getParentTitleOfLine($object, $line->rang)` y comparerait des `rang` incompatibles, avec un risque concret de mauvais titre parent détecté (ou `false`), donc de comportement silencieusement faux plutôt qu'une simple limitation cosmétique. Implémenter le pliage sur ce bloc nécessiterait un chaînage d'origine Livraison→Expedition→Commande non trivial, jugé disproportionné pour un gain mineur sur une fiche essentiellement consultative.
- **Sélecteur JS généralisé** : le bouton « Cacher tout / Afficher tout » (JS injecté par `printCommonFooter()`) ciblait en dur `#tablelines`, absent du tableau de la page de création d'expédition (`expedition/card.php?action=create`). Le sélecteur recherche désormais la table ancêtre de la première ligne infrastructure présente sur la page (`$('tr[data-isinfrastructure]').first().closest('table')`), sans dépendance à un id spécifique à une page core Dolibarr.
- **Dispatch vers `infrastructureline_total.tpl.php` (marge/quantité cumulée enrichie) volontairement écarté pour les 2 blocs** : les tableaux shipment/shipping/delivery sont des tableaux logistiques (quantité commandée/expédiée/à expédier, stock, poids, volume) sans aucune colonne financière (pas de PU HT ni Total HT) — il n'existe pas d'emplacement naturel pour une cellule marge/Total HT, et le calcul de colspan de `infrastructureline_total.tpl.php` est finement dépendant de la structure de colonnes du tableau document (marges, multidevise, TVA...), sans équivalent réutilisable ici.

### Lignes de structure dans les expéditions (Shipments, 21.8.18)
`Expedition::create()` du cœur (identique de la 22 à la 24) n'écrit dans `llx_expeditiondet` que les lignes dont `product_type` est vide, sauf si `STOCK_SUPPORTS_SERVICES`, `SHIPMENT_SUPPORTS_SERVICES` ou, sur Dolibarr LTS by InfraS, la constante cachée `INFRAS_SHIPPING_SERVICE` (patch cœur `// InfraS change`, exposée nulle part, posée à la main sur dolinfras et fitantanana) est active. Les lignes du module (`product_type = 9`) ajoutées en mémoire par `addline()` depuis les champs cachés de `infrastructureline_row_shipment.tpl.php` étaient donc perdues en silence sur toute autre instance : titres présents sur la commande, absents de l'expédition et de son PDF, quel que soit l'état de l'option « Ne pas reporter les lignes de titre ». Aucun hook n'existe dans `create()` avant l'écriture des lignes ; le trigger `SHIPPING_CREATE` est appelé juste après, dans la même transaction, avec `$object->lines` encore en mémoire. `ShippingRestoreStructureLines()` relit les `fk_elementdet` déjà écrits, puis pour chaque ligne en mémoire dont la ligne de commande d'origine est un titre, un sous-total ou un texte libre et qui manque, appelle `create_line(0, origine, qty de la ligne de commande, rang de la ligne de commande, array_options)` ; idempotent (aucun doublon si le cœur les a écrites) ; un échec est journalisé en LOG_WARNING sans bloquer la création. Les traitements existants suivent (option « Ne pas reporter », blocs sans produit). Ne pas remplacer ce mécanisme par une des constantes du cœur : elles changent le traitement des services (expédiables, mouvements de stock) et n'existent pas sur un Dolibarr officiel.
PDF (`beforePDFCreation()`) : les modèles d'expédition et de livraison impriment les colonnes quantité commandée / expédiée, poids et volume sans hook ; pour les lignes du module, `qty` reçoit le code de structure de la ligne de commande (`qty_asked`), lu par `pdf_writelinedesc()`, et ces quatre colonnes sont mises à `null` (jusqu'en 21.8.17 ce bloc était dans la condition réservée aux devis, commandes et factures, donc jamais exécuté : « 99 » dans les colonnes et dans les totaux de quantités). Banc : `scratchpad/test_shipping_structure.php` (création dans une transaction annulée, PDF espadon en répertoire temporaire, `CHECKSUM TABLE` avant / après).
### Interaction avec les factures de situation (Progress invoices)

Traitement spécial réparti entre :

- **Trigger `SituationPercentReset()`** : remet à zéro les pourcentages d'avancement sur titres/sous-totaux
- **Trigger `SituationFinal()`** : gère la dernière facture d'une situation (passage à 100 %)
- **Hook `beforePercentCalculation()`** : intercepte le calcul des pourcentages
- **Hook `beforePDFCreation()`** : injecte les lignes TVA invisibles pour permettre à Dolibarr d'agréger (DA027547, 3.29.3)
- Version 3.29.1 : blocage de la création si la progression est déjà à 100 %
- Version 3.29.2 : correction d'une méthode historique qui accumulait la TVA (DA027405)

### API REST (API endpoints)

La classe `Infrastructure` (`class/api_infrastructure.class.php`) étend `DolibarrApi` et expose :

```
GET /infrastructure/{elementtype}/{idline}
  → getTotalLine() : total calculé d'un bloc sous-total pour une ligne donnée
  → elementtype ∈ { propal, commande, facture, supplier_proposal, supplier_order, supplier_invoice }
```

Helpers internes (`_getTotal`, `_getFkFieldName`) pour abstraire le type de document. Authentification : token API standard Dolibarr (`DOLAPIKEY`).

**Écritures de lignes par l'API REST du cœur** (`PUT /proposals/{id}/lines/{lineid}`, `POST`, `DELETE`, et de même pour les commandes et factures) : elles passent par `update_price()` du document, donc par le hook `updateTotalPrice`, qui n'est appelé que si le module déclare le contexte `api` (21.8.9+). Un correctif posé dans le descripteur n'agit qu'après mise à jour de `MAIN_MODULE_INFRASTRUCTURE_HOOKS` ou réactivation (voir « Module parts »). Un document dont le total a déjà été recalculé options comprises n'est pas réparé par le correctif : il faut ré-enregistrer une de ses lignes ou relancer `update_price(1)` depuis une fiche.

### Langue du document pour les montants des PDF et ODT (fix 21.8.19)
- **Symptôme** : PDF généré dans une langue différente de celle de la session (tiers anglais, session française) : sous-totaux, totaux portés par les titres, prix unitaire / remise de bloc et montants des lignes optionnelles au format de la session (« 8 700,00 »), lignes et totaux du document au format du document (« 2,352.00 »). Même défaut sur les substitutions ODT `line_price_*`. Signalé par IECS le 2026-11-03 sur le module Sous-total ATM ; le même code existait ici.
- **Cause** : `price()` appelé sans langue (`''`) ou avec `$langs` (session) alors que le cœur et InfraSPackPlus transmettent la langue du document dans `$parameters['outputlangs']` à tous les hooks `pdf_getline*`, `pdf_writelinedesc` et `ODTSubstitutionLine`.
- **Correctif** : chaque hook lit `$parameters['outputlangs']` (repli `$langs`) ; `pdfAddTotal()`, `pdfAddTitle()` et `infrastructure_drawTitleColumnsAtPosY()` reçoivent un paramètre optionnel `$outputlangs` (dernier argument, `null` = langue de session), passé explicitement par leurs appelants. Le hook `pdf_getlinetotalwithtax` prend aussi `$TInfo[7]` (TTC en devise du document) quand le taux n'est pas 1, comme `pdf_getlinetotalexcltax` avec `$TInfo[6]`. Le symbole monétaire reste absent de ces montants (cohérence avec les lignes des modèles du cœur).
- **Règle à retenir** : dans un hook PDF ou ODT, jamais `price($x)`, `price($x, 0, '')` ni `price($x, 0, $langs)` : toujours la langue reçue dans `$parameters['outputlangs']`, et la transmettre aux méthodes internes appelées depuis le hook.

### Sommaire rapide flottant (Floating quick summary)

Injecté par `actions_infrastructure.class.php::formObjectOptions()` quand `INFRASTRUCTURE_DISABLE_SUMMARY` n'est pas actif. Trois fichiers impliqués :

- **`js/summary-menu.js`** : construit `#infrastructure-summary-floating` avec dropdown listant les titres (`<a class="infrastructure-summary-link">`). Au clic : scroll smooth vers `#row-<lineid>`
- **`css/summary-menu.css.php`** : CSS adapté automatiquement (variables `--bgnavtop*` pour `oblyon` / `--colorbackhmenu1` pour les autres thèmes)
- **Configuration JS** (`infrastructureSummaryJsConf`) injectée par PHP : `langs.InfrastructureSummaryTitle`, `isOblyon`, `fixArearefCard`, `fixStickyTabsCard`

**Compensation du scroll sous oblyon** : quand `FIX_AREAREF_CARD` ou `FIX_STICKY_TABS_CARD` sont actives, `div.arearef` et/ou `div.tabs:first-of-type` deviennent `position: sticky` et masqueraient la ligne cible. Le JS ajoute leur `outerHeight()` à l'offset de scroll quand ces éléments sont effectivement en `position: sticky`.

### Colonne « Opt » (option de ligne) — injection serveur via les sous-hooks InfraSProject / InfraSPackPlus

Depuis `21.0.1`, la colonne « Opt » (libellé lu via la clé de traduction `infrastructure_ol_title`) est rendue **côté serveur**, mais déléguée à un module hôte (InfraSProject ou InfraSPackPlus) pour éviter une double émission de `<thead>` / `<tr>` (le HookManager Dolibarr ne s'arrête pas au 1er retour positif et appelle séquentiellement tous les modules qui implémentent un même hook).

**Architecture — en-tête `<thead>`** (toujours rendu par InfraSProject) :

```
Dolibarr (CommonObject::printObjectLines)
  └─ executeHooks('printObjectLineTitle')
       └─ ActionsInfrasproject::printObjectLineTitle()
            ├─ ob_start
            ├─ include linetitles/v{XX}.tpl.php       (rend le <thead> avec colonne « Projet »)
            ├─ ob_get_clean → $content
            ├─ executeHooks('infrasprojectEnrichObjectLineTitle')
            │    └─ ActionsInfrastructure::infrasprojectEnrichObjectLineTitle()
            │         ├─ vérifie infrastructure_shouldInjectOptColumn
            │         ├─ include core/tpl/lineol/header.tpl.php (capture du <th>)
            │         └─ $this->resprints = "<th class=\"infrastructure_ol\">…</th>"
            ├─ preg_replace : insère resPrint avant <th class="linecolmove">
            └─ print $content + return 1
```

**Architecture — `<tr>` standard** (rendu par InfraSPackPlus en mode view si actif, sinon InfraSProject) :

Le sous-hook `infrasprojectEnrichObjectLine` est appelé indifféremment depuis InfraSProject ou InfraSPackPlus selon le contexte :

- **Mode view + InfraSPackPlus actif** : InfraSProject cède la main via `if ($isView && isModEnabled('infraspackplus')) return 0;`. InfraSPackPlus rend la ligne via `lineviews/v{XX}.tpl.php` et appelle le sous-hook après son include (depuis InfraSPackPlus 21.1.0).
- **Mode edit ou InfraSPackPlus inactif** : InfraSProject rend la ligne (via lineedits ou lineviews) et appelle le sous-hook.

Dans les deux cas, infrastructure répond via `infrasprojectEnrichObjectLine` en retournant `<td class="infrastructure_ol"><input checkbox></td>` via `$this->resprints`.

**Conditions d'activation** (méthode helper `infrastructure_shouldInjectOptColumn`) :

- `$object->statut == 0` (document en brouillon)
- `getDolGlobalString('INFRASTRUCTURE_MANAGE_OL')` actif
- `$action != 'editline'`
- `(int) DOL_VERSION` ∈ `[21, 24]`
- Contexte courant ∈ `invoicecard`, `invoicesuppliercard`, `propalcard`, `supplier_proposalcard`, `ordercard`, `ordersuppliercard`, `invoicereccard`

**Sous-hook `infrasprojectEnrichObjectLineTitle`** (en-tête `<thead>`) :

- Capture `/infrastructure/core/tpl/lineol/header.tpl.php` via `ob_start` (libellé + tooltip via `$form->textwithtooltip()`).
- Affecte le HTML à `$this->resprints`, retourne `0` (non bloquant).
- Le HookManager Dolibarr accumule les `resprints` de tous les modules implémentant le sous-hook dans `$hookmanager->resPrint`, qu'InfraSProject lit puis injecte avant `<th class="linecolmove">`.

**Sous-hook `infrasprojectEnrichObjectLine`** (chaque `<tr>` rendu par InfraSProject) :

- Retourne immédiatement (sans alimenter `resprints`) pour les lignes spéciales infrastructure (`special_code == module_number && product_type == 9`) : leur cellule Opt est déjà rendue par le tpl `infrastructureline_row_document.tpl.php` (avec checkbox pour titres, cellule vide pour sous-totaux et textes libres).
- Pour les lignes standards, capture `/infrastructure/core/tpl/lineol/row.tpl.php` (checkbox initialisée depuis `$line->array_options['options_infrastructure_ol']`) et l'affecte à `$this->resprints`.

**Lignes spéciales infrastructure rendues par notre tpl** : le hook PHP `printObjectLine` du module continue à rendre intégralement le `<tr>` via `infrastructureline_row_document.tpl.php`. InfraSProject `printObjectLine` détecte les lignes à `special_code > 3` et leur cède la main (return 0). Le tpl rend désormais une cellule Opt sur **toutes** les lignes spéciales (titres → checkbox, sous-totaux / textes libres → cellule vide pour préserver l'alignement).

**Partials dédiés** :

- `core/tpl/lineol/header.tpl.php` — `<th>` (Opt + tooltip)
- `core/tpl/lineol/row.tpl.php` — `<td>` (vide pour lignes spéciales infrastructure, checkbox pour lignes standards)

**Logique AJAX (conservée)** : `addMoreActionsButtons` n'imprime plus que le binding `callAjaxUpdateLineOL` sur `$(document).on('change', '.infrastructure_ol_chkbx', ...)` (délégation pour rester robuste si des lignes sont ajoutées dynamiquement). Pour les documents fournisseur, le pré-chargement des extrafields des lignes (`fetch_optionals`) reste effectué dans ce hook : sans cela `$line->array_options['options_infrastructure_ol']` serait vide au moment du rendu serveur.

**Avantages vs ancien mécanisme (jQuery DOM injection avant 21.0.0)** :

- Rendu côté serveur → pas de dépendance JS pour l'affichage initial
- Suppression de l'heuristique DOM (`children('th:last-child').length > 0` pour distinguer V20 vs V21+)
- Pas de risque de double-injection lors d'un re-render AJAX
- Erreurs serveur visibles dans `dolibarr.log`

**Fallback JavaScript (depuis 21.0.2)** — autonomie totale :

Pour garantir l'affichage de la colonne « Opt » dès lors qu'`INFRASTRUCTURE_MANAGE_OL` est actif, quelle que soit la cohabitation avec InfraSProject / InfraSPackPlus, un fallback JS s'active automatiquement quand le rendu serveur via sous-hook ne peut pas couvrir tous les besoins.

| Cohabitation | `<th>` | `<td>` standards | Fallback JS |
|--------------|--------|------------------|-------------|
| InfraSProject actif (± IPP) | sous-hook serveur (IS) | sous-hook serveur (IS ou IPP) | ⛔ désactivé |
| IPP seul (sans InfraSProject) | manquant côté serveur | sous-hook serveur (IPP) | ✅ injecte uniquement le `<th>` (les `<td>` existent déjà) |
| infrastructure seul | manquant côté serveur | manquant côté serveur | ✅ injecte `<th>` et `<td>` |

**Mécanisme** :

- Helper PHP `infrastructure_needsJsFallback($object, $action, $contexts)` dans `ActionsInfrastructure` : retourne `true` quand `infrastructure_shouldInjectOptColumn()` est vrai ET `!isModEnabled('infrasproject')`.
- Hook `addMoreActionsButtons` : quand le fallback est requis, construit une config JSON `{ lines: {id: 0|1}, thLabel, thTooltip }` (état Opt par lineid, libellés traduits) et l'injecte dans la page via `<script>var infrastructureOlFallbackConf = …</script>`.
- `js/infrastructure.lib.js` : au DOMReady, si `infrastructureOlFallbackConf` est défini, cible toutes les tables contenant un `th.linecolmove`, puis :
  - injecte `<th class="infrastructure_ol">` avant `th.linecolmove` **si absent** (sinon n'écrase pas le rendu serveur),
  - pour chaque `<tr id="row-…">` du tbody : ignore les lignes `rel="infrastructure"` (gérées par le tpl), ignore les lignes ayant déjà `td.infrastructure_ol` (rendu par IPP), sinon injecte la cellule checkbox avant `td.linecolmove`,
  - ajuste les `colspan` du formulaire d'ajout de ligne (tpl natif `objectline_create.tpl.php`) : incrémente de 1 chaque `td.linecoledit[colspan]` (mini-header `tr.liste_titre_add_` + ligne d'inputs `tr.liste_titre_create`) et le `td[colspan]` du `tr#trlinefordates` (services / contrats avec dateSelector). Aligné sur le comportement du tpl infrasproject qui incrémente `$colspan` côté serveur.
- La logique AJAX existante (`callAjaxUpdateLineOL` sur `.infrastructure_ol_chkbx`) reste inchangée — la délégation `$(document).on('change', …)` capte les checkboxes qu'elles soient injectées par le serveur ou par le fallback.

**Limites résiduelles** :

- Les lignes spéciales infrastructure (titres / sous-totaux / textes libres) restent gérées par le tpl `infrastructureline_row_document.tpl.php` et ne dépendent ni d'InfraSProject ni d'InfraSPackPlus pour leur cellule Opt.
- Si Dolibarr modifie la classe CSS `linecolmove` dans un futur tpl natif, le sélecteur du fallback (et le `preg_replace` côté sous-hook) ne trouveront plus le point d'insertion ; le rendu reste valide mais sans la cellule. Surveiller à chaque upgrade Dolibarr.

### Structure du changelog (Changelog structure)

```xml
<changelog>
    <Version Number="21.9.0" MonthVersion="2026-12">
        <change type='add'>Added feature description.</change>
        <change type='chg'>Changed feature description.</change>
        <change type='fix'>Fixed bug description.</change>
    </Version>
    <InfraS Downloaded="YYYYMMDD"/>
    <Dolibarr minVersion="21.0.0" maxVersion="24.x.x"/>
    <PHP minVersion="7.4" maxVersion="8.4"/>
</changelog>
```

- Types de changement : `add`, `chg`, `fix` — ordre recommandé dans une version : `fix → chg → add`
- L'attribut `Downloaded` est mis à jour automatiquement lors du téléchargement
- Parsé par `infrastructure_getLocalVersionMinDoli()` et `infrastructure_getChangeLog()` (dans `core/lib/infrastructureAdmin.lib.php`)

`infrastructure_getLocalVersionMinDoli()` retourne :

```php
[
    0 => "21.9.0",           // Version courante
    1 => "21.0.0",           // Version min Dolibarr
    2 => 0,                  // Flag erreur (-1 = KO, 0 = OK)
    3 => <SimpleXMLElement>, // Liste des versions (ou message d'erreur)
    4 => "24.x.x",           // Version max Dolibarr
    5 => "7.4",              // Version min PHP
    6 => "8.4"               // Version max PHP
]
```

### Compatibilité avec InfraSPackPlus (PDF rendering)

Les modèles PDF InfraSPlus (propal, facture, commande, etc.) intègrent nativement le support des structures :

- reconnaissance des lignes spéciales (`special_code = 550090`, `product_type = 9`),
- rendu personnalisé des titres selon `INFRASTRUCTURE_TITLE_STYLE` / `_PDF_TITLE_STYLE`,
- affichage des sous-totaux avec répartition TVA,
- support des modes `hideblock`, `print_as_list`, `print_condensed`,
- `show_table_header_before` pour répéter l'en-tête de tableau,
- page récap optionnelle (`INFRASTRUCTURE_*_ADD_RECAP`).

InfraSPackPlus 18.16.0 ajoute une exclusion explicite des lignes infrastructure du bloc `INFRASPLUS_PDF_SHOW_DISCOUNT_OPT` pour éviter le double affichage du template d'édition.

### Style, couleur et détails PDF des lignes optionnelles (fix/add 21.7.1)

**Marge du sous-total identique au Total HT (fix)** : `INFRASTRUCTURE_DISPLAY_MARGIN_ON_TOTAL` (`infrastructureline_total.tpl.php`) recalculait le coût de revient du bloc en re-fetchant la fiche produit catalogue (`Product::cost_price`) pour chaque ligne, au lieu d'utiliser le prix de revient réel déjà chargé sur chaque ligne (`$l->pa_ht`, le même champ qu'utilise le calcul de marge natif Dolibarr). Dès qu'une ligne du bloc n'était pas rattachée à un produit (prix libre) ou que le produit n'avait pas de coût renseigné, le coût cumulé restait à 0 et la colonne Marge affichait exactement le Total HT. Corrigé par la somme des `pa_ht * qty` des lignes du bloc.

**Bandeau de fond du sous-total sous-dimensionné (fix)** : `TCPDF::getStringHeight()` (utilisé par `pdfAddTotal()` pour dimensionner le fond du sous-total) ne parse pas le HTML et ne compte donc pas un `<br />` littéral comme un retour à la ligne, contrairement à `writeHTMLCell()` qui l'interprète. Quand `INFRASTRUCTURE_PDF_OL_SHOW_DETAILS` ajoute un `<br />` avant le cumul des montants optionnels (libellé sur 2 lignes), le fond restait dimensionné pour 1 ligne. Corrigé en convertissant le `<br />` en saut de ligne réel (`\n`) uniquement pour cet appel de mesure, sans toucher au libellé HTML réellement rendu par `writeHTMLCell()`.

**Nouvelles options PDF pour les lignes optionnelles** : `INFRASTRUCTURE_PDF_OL_SHOW_TOTAL_HT_AFTER_DESC` (ajoute le Total HT de chaque ligne optionnelle sur une nouvelle ligne après sa description) et `INFRASTRUCTURE_PDF_OL_STYLE` / `INFRASTRUCTURE_PDF_OL_COLOR` (style et couleur de texte des lignes optionnelles) sont implémentées via :

### Taux de marge / taux de marque sur la ligne de sous-total écran (fix 21.7.2)

`INFRASTRUCTURE_DISPLAY_MARGIN_ON_TOTAL` n'affichait qu'une seule cellule marge (montant) sur la ligne de sous-total, alors que le calcul de colspan (`infrastructureline_row_document.tpl.php` ~L94-96) réserve déjà, indépendamment de cette constante, une colonne native supplémentaire par option Dolibarr active du module Marges (`DISPLAY_MARGIN_RATES` → colonne Marge %, `DISPLAY_MARK_RATES` → colonne Marque %, cf. `margin/admin/margin.php`). Dès qu'une de ces options était active en plus d'`INFRASTRUCTURE_DISPLAY_MARGIN_ON_TOTAL`, la ligne de sous-total ne comptait qu'une cellule marge pour 2 ou 3 colonnes réservées, désalignant les cellules suivantes (Total HT, etc.) d'une à deux colonnes vers la gauche.

Correctif (`infrastructureline_total.tpl.php`) : deux nouvelles variables `$displayMarginRate` / `$displayMarkRate` (dérivées de `$displayMargin` + `DISPLAY_MARGIN_RATES` / `DISPLAY_MARK_RATES`) et `$marginColsCount` (0 à 3) remplacent le flat `($displayMargin ? 1 : 0)` dans les deux calculs de colspan (`$colsAfterQty` en mode aligné, `$labelColspan` en mode legacy). La cellule marge imprime désormais, à la suite du montant : le taux de marge (`100 * marge / totalCostPrice`, repli `n/a` si `totalCostPrice == 0`) si `DISPLAY_MARGIN_RATES` est actif, puis le taux de marque (`100 * marge / total_line`, repli `n/a` si `total_line == 0`) si `DISPLAY_MARK_RATES` est actif — mêmes formules que `getMarginInfos()` (`margin/lib/margins.lib.php`), appliquées aux totaux cumulés du bloc au lieu d'une ligne unique.

### Retrait de l'affichage systématique de la marge brute sur le sous-total (chg/add 21.8.0)

Depuis l'ajout des taux de marge/marque ci-dessus, la marge brute affichée en permanence dans la colonne montant (native PA HT) n'apportait plus d'information supplémentaire pour juger la rentabilité du bloc — elle a donc été retirée de l'affichage par défaut. La colonne montant reste vide (absorbée par la cellule de remplissage `$colsAfterQty`/`$labelColspan`, cf. ci-dessus) tant que la nouvelle option `INFRASTRUCTURE_DISPLAY_COST_PRICE_ON_TOTAL` n'est pas activée.

**Nouvelle option** `INFRASTRUCTURE_DISPLAY_COST_PRICE_ON_TOTAL` (section « PARAMÈTRES DIVERS » d'`admin/infrastructuresetup.php`, juste après `INFRASTRUCTURE_DISPLAY_MARGIN_ON_TOTAL` dont elle dépend — masquée si celle-ci est inactive, sur le même principe que les options dépendantes d'`INFRASTRUCTURE_MANAGE_OL`) : si active, affiche le prix de revient total cumulé du bloc (`$totalCostPrice`, déjà calculé pour les taux) dans la colonne montant, à la place de l'ancienne marge brute.

**Implémentation** (`infrastructureline_total.tpl.php`) : nouvelle variable `$displayCostPrice` (`$displayMargin && getDolGlobalString('INFRASTRUCTURE_DISPLAY_COST_PRICE_ON_TOTAL')`) qui remplace `$displayMargin` dans le calcul de `$marginColsCount` pour la colonne montant — la colonne n'est donc comptée dans le colspan que si elle sera effectivement renseignée. Le bloc de calcul de `$totalCostPrice`/`$marge` (requête `getLinesFromTitleId()`) n'est désormais exécuté que si `$marginColsCount > 0` (montant, taux de marge ou taux de marque actifs), pour éviter une requête inutile quand aucune des 3 colonnes n'est affichée. `$marge` reste calculée dans tous les cas dès que le bloc s'exécute : elle sert au calcul des taux même quand la colonne montant elle-même est masquée.

- une branche dédiée dans `pdf_writelinedesc()` pour les lignes normales marquées « Opt » (`array_options['options_infrastructure_ol']`), non couvertes par `isModInfrastructureLine()` (réservée aux titres/sous-totaux/textes libres du module) ;
- une méthode privée `applyOlPdfStyle(&$pdf, &$object, $i)` (`class/actions_infrastructure.class.php`) : détecte la ligne optionnelle (avec `fetch_optionals()` de secours si les extrafields ne sont pas encore chargés) et applique `INFRASTRUCTURE_PDF_OL_STYLE`/`INFRASTRUCTURE_PDF_OL_COLOR` sur le `$pdf` courant, si `INFRASTRUCTURE_PDF_OL_SHOW_DETAILS` est actif ;
- un appel à cette méthode, ajouté dans chacun des hooks `pdf_getlineqty`, `pdf_getlinevatrate`, `pdf_getlineupexcltax`, `pdf_getlineupwithtax`, `pdf_getlineunit`, `pdf_getlineremisepercent`, `pdf_getlinetotalexcltax`, `pdf_getlinetotalwithtax`, juste avant leur `return 0` final (qui laisse Dolibarr imprimer la valeur native, désormais avec le style/couleur appliqués) — pour que le style s'applique à **toutes** les colonnes de la ligne, pas seulement à sa description.

**Piège corrigé — colonne Quantité court-circuitée** : la case « Opt » positionne aussi `special_code = 3` sur la ligne (marqueur natif Dolibarr « ligne présentée en option », cf. CLAUDE.md d'InfraSPackPlus). `pdf_getlineqty()` contenait déjà une branche dédiée à ce `special_code` (pour forcer l'affichage de la quantité, que Dolibarr masque nativement sur ces lignes) qui retournait avant d'atteindre l'appel à `applyOlPdfStyle()` placé plus bas dans la méthode — l'appel a donc été dupliqué dans cette branche.

**Colonne « Num » — limite architecturale, contournée côté InfraSPackPlus** : la colonne « Num » (numéro de ligne, `INFRASPLUS_PDF_WITH_NUM_COLUMN`) n'est rendue par aucun hook Dolibarr standard — elle est calculée (`$i + 1`) et dessinée directement dans les modèles PDF d'InfraSPackPlus, avec une réinitialisation systématique de la police/couleur juste avant son rendu. Le module infrastructure ne peut donc pas la styler depuis ses propres hooks ; voir le CLAUDE.md d'InfraSPackPlus (section *Colonne « Num » et lignes optionnelles infrastructure*) pour le correctif appliqué côté modèles PDF (`infraspackplus_applyInfrastructureOlPdfStyle()`).

**Chevauchement du libellé de titre avec la colonne « Num » (fix 21.7.1 / InfraSPackPlus v21.5.8)** : quand InfraSPackPlus est actif avec sa colonne « Num » activée et positionnée en 1ère colonne (`INFRASPLUS_PDF_WITH_NUM_COLUMN` + `INFRASPLUS_PDF_NUMCOL_REF=1`, valeur par défaut), le libellé des titres de niveau 1 chevauchait visuellement le numéro de ligne. Deux causes cumulatives :
1. **`pdfAddTitle()`** (ce module) : le texte du titre démarrait toujours à `$pdf->getMargins()['left']` (marge brute TCPDF) au lieu de `$posx` (position réelle de la colonne Désignation, calculée dynamiquement par InfraSPackPlus et reçue en paramètre, mais jamais utilisée). Corrigé : le texte démarre désormais à `$posx` ; le bandeau de fond reste volontairement pleine largeur marge à marge (comportement inchangé, distinction faite via 2 jeux de variables `$titleBlockX/$titleBlockW` pour le fond et `$titleTextX/$titleTextW` pour le texte — la hauteur du fond, `getStringHeight()`, doit utiliser la même largeur que le texte réellement rendu, sans quoi le retour à la ligne diffère et le bandeau serait sous-dimensionné).
2. **Modèles PDF `pdf_InfraSPlus_*.modules.php`** (InfraSPackPlus) : le contenu de la colonne Num (`$i + 1`) n'était vidé que pour les titres/sous-totaux du module Sous-Total (ATM), jamais pour ceux du module infrastructure — une variable `$isInfraSLine` calculée dans 7 modèles mais jamais branchée dans cette condition (code mort), absente des 3 autres (`CBL`, `OM`, `OF`, ajoutée à cette occasion).

### Compatibilité avec InfraSDiscount (Discount exclusion)

Le module `infrasdiscount` exclut automatiquement les lignes infrastructure de ses calculs via :

```php
infrasdiscount_isInfrastructureLine($line)   // special_code == 550090 && product_type == 9
infrasdiscount_isInfrastructureTitle($line)  // qty ∈ [1..9]
infrasdiscount_isInfrastructureTotal($line)  // qty ∈ [91..99]
```

Les calculs de remise en cascade ignorent ces lignes, ce qui garantit la cohérence des sous-totaux en présence de lignes de remise.

### Lignes repliées ou masquées : non imprimées mais toujours comptées (fix 21.9.2 / InfraSPackPlus 21.19.1)

- Titre en mode liste / condensé ou option « Cacher le détail des ensembles » : les lignes retirées de `$object->lines` sont gardées sur leur titre, propriété `infrastructure_folded_lines` (`infrastructure_addFoldedLines()`).
- Modèles InfraSPlus : `pdf_InfraSPlus_getFoldedLines()` les relit dans la première boucle (calculs), pas dans la boucle de dessin.
- Autres modèles (cœur Dolibarr et dérivés) : `infrastructure_addFoldedVatLines()` ajoute par taux une ligne invisible (`qty` -99, `TInfrastructure::isInvisibleVatLine()`), sans hauteur, jamais en dernière position du document.
- `total_tva` d'un sous-total reste à 0 dans le PDF : les modèles natifs additionnent la TVA de toutes les lignes.

### Titres avec description : substitutions, curseur après les totaux, largeur de la colonne (fix 21.9.1 / InfraSPackPlus 21.18.6)

- **Symptôme** (devis DE26-12_0438 de rgenergies, modèle `InfraSPlus_D`, `INFRASTRUCTURE_PDF_TITLE_WITH_TOTAL` = 1) : (1) un titre « Fourniture PAC air/air multisplit __EXTRAFIELD_MARQUE__ » sortait tel quel ; (2) les listes à puces des titres « Consommables… » et « Forfait Main d'oeuvre… » (mode `print_as_list`) se dessinaient l'une sur l'autre ; (3) ces listes passaient sous les colonnes Qté / TVA / Total même avec l'option InfraSPackPlus « description sur toute la largeur de la page » (`INFRASPLUS_PDF_DESC_FULL_LINE`) désactivée.
- **Cause 1** : le hook `pdf_writelinedesc` lit `$line->label` et la description bruts ; aucun `make_substitutions()` n'était appliqué (InfraSPackPlus le fait pour ses propres lignes via `pdf_InfraSPlus_formatNotes()`, mais le hook d'Infrastructure prend en charge les titres avant). **Correctif** : `infrastructure_pdfSubstitute($object, $outputlangs, $text)` (`core/lib/infrastructure.lib.php`) ; tableau de substitution du cœur (`pdf_getSubstitutionArray()` + `complete_substitutions_array()`, qui produit `__EXTRAFIELD_<CLÉ>__`) mis en cache par document et par langue, texte non touché s'il ne contient aucune variable ; variables inconnues laissées en l'état (InfraSPackPlus, lui, les efface). Appelée dans le hook pour les titres (qty < 10) comme pour les sous-totaux (qty > 90).
- **Cause 2** : `infrastructure_drawTitleColumnsAtPosY()` dessine TVA / Qté / Total par des `MultiCell(..., ln = 1)` : le curseur Y revient sous la ligne du titre, avant la description. Le modèle PDF lit `GetY()` après le hook pour placer la ligne suivante, et la mesure à blanc du bloc (transaction annulée) était sous-estimée de la même façon. **Correctif** : `pdfAddTitle()` sauvegarde `GetX()` / `GetY()` avant cet appel et les rétablit après.
- **Cause 3** : la description était écrite sur `$titleTextW` (de la colonne Désignation à la marge droite). **Correctif** : `pdfAddTitle()` reçoit un dernier paramètre optionnel `$descFullLine` ; InfraSPackPlus l'envoie dans les paramètres du hook sous la clé `desc_full_line`. `null` (modèle natif, clé absente) : comportement inchangé ; `0` : description limitée à `$w` (colonne Désignation), libellé limité aussi si le titre porte ses totaux (`isset($line->infrastructure_title_total_ht)`) ; `1` : pleine largeur. Le bandeau de fond reste pleine largeur ; sa hauteur est calculée avec la largeur réelle du libellé.
- **Résultat sur le devis 3681** : « Forfait Main d'oeuvre » passe en page 2, son bloc ne tenant plus sous « Consommables » (la hauteur réelle du bloc est maintenant mesurée).
- **Banc** : `write_file()` du modèle en CLI dans une transaction annulée, sortie redirigée hors de `documents/` (`$conf->propal->multidir_output`), `CHECKSUM TABLE` de `llx_const`, `llx_infraspackplus_pdf_params`, `llx_propal*`, `llx_ecm_files` identique avant et après ; essais avec l'option de largeur à 0 et à 1 (`$conf->global`, en mémoire). Un `write_file()` hors transaction réécrit des constantes (mêmes valeurs) : voir la règle des bancs de génération PDF.

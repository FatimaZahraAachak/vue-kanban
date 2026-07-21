# La Colonne possède ses Candidatures

Une Colonne contient directement la liste ordonnée de ses Candidatures. Le statut d'une Candidature est **déduit** de la Colonne qui la contient — il n'est pas stocké sur la Candidature — et son rang est simplement sa position dans cette liste.

## Considered Options

L'alternative naturelle, et celle vers laquelle pousse un réflexe de modélisation en base de données, était une liste plate de Candidatures portant chacune un champ `statut` et un champ `ordre`, les Colonnes étant reconstituées à l'affichage par filtrage.

Elle a été rejetée pour une raison propre à Vue : une liste dérivée par filtrage est une valeur **calculée, donc en lecture seule**, alors que les bibliothèques de glisser-déposer et les animations de groupe de Vue attendent une liste **réelle et mutable** à laquelle se lier. Le réflexe induit ici en erreur parce qu'en React le problème n'existe pas : la bibliothèque de glisser-déposer y remonte un événement et ne touche jamais aux données, si bien que le modèle plat convient parfaitement.

## Consequences

- Une Candidature sortie d'une Colonne puis remise n'y retrouve pas sa position d'origine — aucun historique n'est conservé. Comportement volontaire, identique à celui de Trello.
- Les quatre Colonnes sont figées : il n'est prévu ni d'en créer, ni d'en renommer, ni d'en supprimer.
- Interroger « dans quelle Colonne se trouve la Candidature X ? » suppose de parcourir les Colonnes. Acceptable à cette échelle ; ce serait le premier point à revoir si le volume augmentait fortement ou si un backend était introduit.

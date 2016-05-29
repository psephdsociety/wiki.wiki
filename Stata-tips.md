## TIPP 1: Récupérer la liste de toutes les variables d'une base de données et la stocker dans une macro
Utilisation de la commande [ds](http://www.stata-journal.com/article.html?article=dm0040) :

`ds`  
`global list_var_enquete ``r(varlist)'`

Après avoir fouillé internet, `ds` est apparu comme la commande la plus adéquate, car flexible et complète. Elle permet de récupérer le nom des variables en distinguant selon de nombreux critères (format par exemple). A noter que les commandes `labelbook` et `describe` peuvent être également utiles pour faciliter la gestion des variables et de leurs labels.

## TIPP 2 : Cardinal d'une liste

Il est parfois utile de récupérer le nombre d'éléments d'une liste, par exemple pour faire une boucle dessus. Ici, on récupère le nombre d'élément de la globale "liste".

`global nb_liste : list sizeof global(liste)`

## TIPP 3 : Transposition base de données
Il peut être utile de '''transposer des bases de données'''. 

Il y a une commande pour cela : `xpose`.

Pb : `xpose` ne fonctionne pas pour les strings. 

Solution : utiliser `sxpose`, un package qu'il faut télécharger (taper par exemple `findit sxpose`)

## TIPP 4 : De la bonne gestion des labels
Les labels, c'est pratique. 

Problème : les coder, c'est long et utiliser un format d'écriture "propriétaire" à Stata. 

Solution : ranger les variables (noms, labels et autres caractéristiques éventuelles) dans une feuille excel, plus facilement lisible par les différents utilisateurs / contributeurs et par les différents logiciels. Pour stata, le programme P:\TAXIPP\TAXIPP 0.4\3-Programmes\utils\'''labels_automatique.do''' fait le travail suivant : 

1. récupère les noms des variables de la base ouverte ; 
2. cherche ces noms dans une liste exhaustive de varnames - varlabels provenant du fichier excel ;
3. applique ces labels à la base initiale.

## TIPP 5 : Bar charts et légende automatique

Il est courant de vouloir réaliser un graphique en bâton présentant la distribution d'une variable catégorielle (=var1) croisée selon différents groupes (autre variable catégorielle = var2). Par exemple, décomposition selon d'une population selon l'âge décénale (=var1) ventilée par le sexe (=var2). 

Problème : il faut créer des dummy variables ventilant les catégories de var1 => les labels de ces catégories ne sont pas intégrées automatiquement au graphe. C'est assez contraignant pour la lecture (la légende indique uniquement "mean of var1_dum`i'" pour les différentes dummy var indicées par `i').

Solution : utiliser la fonction "makelegendlabelsfromvarlabels", rangée dans P:\TAXIPP\TAXIPP 0.4\3-Programmes\utils\makelegendlabelsfromvarlabels.do" et procéder comme suit : 

:''qui ta var1, generate(var1_dum)''

:''local vlist var1_dum*''

:''makelegendlabelsfromvarlabels `vlist', local(relabellegend) c(30)''

:''graph bar (mean) `vlist' , over(treated_support) title(`"Le titre"') ytitle("Fraction of group", margin(medium)) blabel(total, format(%9.2fc)) subtitle("") legend(size(vsmall) `relabellegend')''

Source : [http://shafiquejamal.blogspot.fr/2012/11/stata-tip-fixing-legen-on-bar-graphs-to.html Le site proposant le programme makelegendlabelsfromvarlabels]

## TIPP 6 : Boucle sur 2 listes
C'est - indirectement - possible ! Et parfois très utile : par exemple pour renommer toute une (longue) liste de variables.
Un solution consiste à faire une boucle sur l'indice ''i'' (identique) correspondant à la place des noms dans les 2 listes puis à récupérer le ième mot de chacune des listes pour appliquer le rename.

:''global list_var "var1 var2"
:''global list_rename "sexe age"

:''local n : word count ${list_rename}
:''forvalues i = 1/`n' {
::''	local a : word `i' of ${list_var}
::''	local b : word `i' of ${list_rename}
::''	rename `a' `b'
:''}

## TIPP 7 : Statistiques descriptives croisées (quali* quanti)

''tabulate'' ne supporte pas l'option ''by()'' qui permettrait de faire des statistiques par groupe. 

Pour faire des statistiques descriptives d'une variable quantitative selon les modalités d'une variable qualitative, utiliser plutôt ''tabstat'', comme dans l'exemple suivant :

:''tabstat var_quanti [aw = ponderation], by(var_quali) statistics(mean median count v min max)

## TIPP 8 : Exportation sous latex

### Tableaux de statistiques descriptives

Utiliser ''latabstat'' pour exporter le résultat de ''tabstat'' ! 

Utiliser ''sutex'' pour exporter le résultat de ''summarize''

(Attention, les commandes doivent être récupérées par un findit)

Utiliser ''latab'' pour exporter le résultat de ''tabulate''

### Graphiques

Utiliser ''graph export'', comme ça :
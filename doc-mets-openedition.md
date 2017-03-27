# ATTENTION, CE DOCUMENT N'EST PAS ENCORE VALIDÉ (statut : DRAFT) : Import METS/TEI pour Revues.org et OpenEditionBooks
## Description de l’archive zip contenant les fichiers 
L’archive zip doit contenir :
* à la racine de l’archive,** 1 fichier METS **nommé : **MANIFEST.xml**
* à la racine de l’archive, **1 répertoire files** contenant les illustrations utilisées dans les chapitres + l’image de couverture de l’ouvrage
* à la racine de l’archive, **1 répertoire sources** contenant les fichiers de chaque chapitre au format xml/tei et pdf (pdf basse définition en cas de numérisation, pdf fourni sinon)

## Description du fichier METS décrivant l’ouvrage
1. Trois sections sont obligatoires :
* `<structMap>`,
* `<filSec>`,
* `<dmdSec>`
2. Une section est optionnelle : `<amdSec>`

***

### `<structMap>`
La `<structMap>` décrit l'arborescence du volume.

**I. Les balises `<mets:div>` doivent s’imbriquer pour décrire l’arborescence volume/sous-parties/textes.**
1. Pour chaque balise `<mets:div>`, les attributs obligatoires sont :
* TYPE  : voir la liste des types autorisés ci-dessous (le schema XML METS restreint l’utilisation des types possibles)
* ORDER : numéro d'ordre qui doit représenter l'ordre d'apparition de l'élément dans son parent (numéro ou sous-partie)
2. Pour chaque balise `<mets:div>` les attributs facultatifs sont :
* DMDID : doit être égal à l’identifiant de la `<dmdSec>` décrivant cet élément : /mets:mets/mets:dmdSec/@ID (s’il n’y a pas d’élément <dmdSec> relatif à un élément `<div>`, il ne faut pas indiquer cet attribut)
* LABEL : titre du document (facultatif mais très utile pour faciliter la lecture de la `<structMap>` et repérer les erreurs)

**II. Les différentes versions des documents (xml, pdf) doivent être décrits dans la `<structMap>` avec la balise `<mets:fptr>`**

Le seul attribut obligatoire de `<mets:fptr>` est :
* FILEID : identifiant du fichier utilisé dans la section : /mets:mets/mets:fileSec/mets:fileGrp/mets:file/@ID



**La StructMap doit refléter la structure complète du volume. Ce n’est pas un encodage de la table des matières.**
Les volumes comportent souvent des incohérences entre la table des matières et le corps de l'ouvrage (par exemple, les titres des chapitres ou articles diffèrent entre la table des matières et le titre indiqué en début de chapitre/article). Il faut utiliser les titres des documents et des parties disponibles dans le corps du volume, pas dans la table de matières. La table des matières sert bien-sûr à comprendre la structure du volume, mais en cas d’incohérence entre la table des matières et le contenu du volume, c’est l’organisation du contenu du volume qui doit être conservée. Il peut y avoir une part d’interprétation pour faire des choix et décrire correctement cette structure.


**Types autorisés dans la `<StructMap>`**

1. _Types de la classe textes_
* editorial
* article
* compterendu
* notedelecture
* chronique
* actualite
                
2. _Types de la classe fichiers_
* imageaccroche
* fichierannexe

3. _Types de la classe publications_
* souspartie
* numero




***

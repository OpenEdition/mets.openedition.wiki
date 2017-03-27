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
3. Les différentes versions des documents (xml, pdf) doivent être décrits dans la `<structMap>` avec la balise `<mets:fptr>`.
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
### `<fileSec>`
Chaque fichier contenu dans l’archive zip doit être décrit dans cette section dans une balise <mets:file>. 
1. Les attributs obligatoires de `<mets:file>` sont :
* ID : un identifiant unique 
* MIMETYPE : le type mime du fichier
* GROUPID : un identifiant commun à tous les fichiers représentant le même document et à toutes les images contenue dans ce document (ex. un même GROUPID pour les versions pdf, word et xml/tei + les images appelées dans le fichier xml/tei)
2. Les attributs optionnels sont :
* CHECKSUM : la valeur du checksum MD5 du fichier 
* CHECKSUMTYPE : 'MD5'

3.Chaque balise `<mets:file>` doit contenir une balise `<mets:FLocat>` pointant vers le fichier. 
Deux attributs obligatoires :
* LOCTYPE : URL
* xlink:href : chemin relatif vers le fichier dans l'archive zip


_Exemple : fac-similé d’un document :_

    `<mets:fileSec>`
          
        `<mets:fileGrp ID="pdf_files">`

            `<mets:file ID="ID7-24-pdf1" MIMETYPE="application/pdf" GROUPID="7_24" CHECKSUM="0780cf4909d721838276a2e812859cf9" CHECKSUMTYPE="MD5">`

               `<mets:FLocat LOCTYPE="URL" xlink:href="sources/7-24.pdf"/>`

            `</mets:file>`

        `</mets:fileGrp>`

    `</mets:fileSec>`

Le fichier décrit ici est un PDF nommée “7-24”. L'identifiant de la section `<fileSec>` de ce PDF (soit "ID7-24-pdf1")  est également présent dans `<structmap>`:


    `<mets:structMap>`

       `<mets:div TYPE="numero" DMDID="ID_2001_05_1">`

            `<mets:div TYPE="souspartie" ORDER="2" LABEL="Antropologia e profisses" DMDID="ID_2001_05_1-section1">`

                `<mets:div TYPE="article" ORDER="1" LABEL="Trabalho">`

                    `<mets:fptr FILEID="ID7-24-tei1"/>`

                    `<mets:fptr FILEID="ID7-24-pdf1"/>`

                `</mets:div>`

            `</mets:div>`

        `</mets:div>`

    `</mets:structMap>`

***
### `<amdSec>`
Il faut renseigner une balise amdSec si l’on souhaite indiquer la source utilisée pour l’encodage qui pourra être soit « ocr », soit n’importe quelle autre valeur (indiquera qu’il ne s’agit pas d’OCR). 
Il faudra ajouter dans le 1er cas :

  `<mets:amdSec>`

    `<mets:digiprovMD ID="AMDID_XXX">`

        `<mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">`

            `<mets:xmlData>`

                `<mods:note type="sourcetype">ocr</mods:note>`

            `</mets:xmlData>`

        `</mets:mdWrap>`

    `</mets:digiprovMD>`

  `</mets:amdSec>`


Ou dans le 2e cas :

` <mets:amdSec>`

    `<mets:digiprovMD ID="AMDID_XXX">`

        `<mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">`

            `<mets:xmlData>`

                `<mods:note type="sourcetype">publisher pdf</mods:note>`

            `</mets:xmlData>`

        `</mets:mdWrap>`

    `</mets:digiprovMD>`

 `</mets:amdSec>`


La <dmdSec> décrivant le volume devra faire référence à l’aide de l’attribut AMDID à l’ID spécifié dans la balise <amdSec>.

_Exemple :_

`<mets:dmdSec ID="IDLIVRE" ADMID="AMDID_XXX">`



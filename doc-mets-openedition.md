# ATTENTION, CE DOCUMENT N'EST PAS ENCORE VALIDÉ (statut : DRAFT) : Import METS/TEI pour Revues.org et OpenEditionBooks
## Description de l’archive ZIP contenant les fichiers 
À sa racine, l’archive ZIP doit contenir :
* **un répertoire "files"** contenant les illustrations utilisées dans les articles/chapitres, ainsi que l’image de couverture du volume.  
_Remarque :_ pour les images, les formats admis par Lodel sont le JPG et le PNG. Les images de couverture doivent, de plus, posséder une résolution de 300 dpi et mesurer au minimum 1400 pixels de large.
* **un répertoire "sources"** contenant les fichiers de chaque article/chapitre au format XML/TEI, Word le cas échéant, et PDF. Ces PDF (nommés "fac-similés" dans Lodel) doivent être en basse définition si le volume est issu de la numérisation ; dans les autres cas, il doit s'agir des PDF éditeurs en mode texte. Ce répertoire peut également contenir le PDF complet du volume ; 
* **un fichier METS** nommé **"MANIFEST.xml"**.

La suite de cette documentation présente le contenu du fichier METS.

## Description du fichier METS décrivant l’ouvrage

1. Trois sections sont obligatoires :
* `<structMap>`,
* `<filSec>`,
* `<dmdSec>`.
2. Une section est optionnelle : `<amdSec>`

***
### Déclaration des schémas METS et MODS dans l’élément racine

    <?xml version="1.0" encoding="utf-8"?>

      <mets:mets

         xmlns:mets="http://www.loc.gov/METS/)"

         xmlns:xlink="http://www.w3.org/1999/xlink"
 
         xmlns:marcrel="http://www.loc.gov/loc.terms/relators"

         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

         xmlns:mods="http://www.loc.gov/mods/v3"

         xsi:schemaLocation="http://www.loc.gov/METS/  http://lodel.org/ns/mets/mets.openedition.1.1/mets.openedition.1.1.xsd http://www.loc.gov/mods/v3 http://lodel.org/ns/mods/mods.openedition.1.1/mods.openedition.1.1.xsd"

      >

***


### `<structMap>`
La `<structMap>` décrit l'arborescence du volume.

**I. Les balises `<mets:div>` doivent s’imbriquer pour décrire l’arborescence volume/sous-parties/texte.**
1. Pour chaque balise `<mets:div>`, les attributs obligatoires sont :
* TYPE  : voir la liste des types autorisés ci-dessous (le schéma XML METS restreint l’utilisation des types possibles);
* ORDER : numéro d'ordre qui doit représenter l'ordre d'apparition de l'élément dans son parent (volume ou sous-partie).
2. Pour chaque balise `<mets:div>` les attributs facultatifs sont :
* DMDID : doit être égal à l’identifiant de la `<dmdSec>` décrivant l'élément /mets:mets/mets:dmdSec/@ID (s’il n’y a pas d’élément `<dmdSec>` relatif à un élément `<div>`, il ne faut pas indiquer cet attribut);
* LABEL : titre du document (facultatif mais très utile pour faciliter la lecture de la `<structMap>` et repérer les erreurs).
3. Les différentes versions des documents (.xml, .pdf, .doc) doivent être décrites dans la `<structMap>` avec la balise `<mets:fptr>`.
Le seul attribut obligatoire de `<mets:fptr>` est :
* FILEID : identifiant du fichier utilisé dans la section /mets:mets/mets:fileSec/mets:fileGrp/mets:file/@ID.



**II. La `<structMap>` doit refléter la structure complète du volume**

Ce n’est pas un encodage de la table des matières.

Les volumes comportent souvent des incohérences entre la table des matières et le corps de l'ouvrage. Par exemple : pour les chapitres/articles, les titres de la table des matières peuvent différer de ceux indiqués en début de chapitres/articles. Il faut donc utiliser les titres des documents et des parties disponibles dans le corps du volume, et non ceux de la table de matières. La table des matières sert à comprendre la structure du volume, mais en cas d’incohérence entre la table des matières et le contenu du volume, c’est l’organisation du contenu du volume qui doit être conservée. Il peut y avoir une part d’interprétation pour faire des choix et décrire correctement cette structure.


**III. Types autorisés dans la `<structMap>`**

**A. Pour Revues.org**  

**1. _Types de la classe "textes"_**
* editorial
* article
* compterendu
* notedelecture
* chronique
* actualite

_Remarque :_ "notedelecture" n'est plus utilisé (excepté par les revues ayant un historique avec ce type de document). Aujourd'hui c'est "compterendu" qui remplace "notedelecture".
                
**2. _Types de la classe "fichiers"_**
* couverture1
* imageaccroche
* facsimile  

_Remarque :_ au niveau du volume, Revues.org admet le type "couverture1", "imageaccroche" et "facsimile". Au niveau de l'unité éditoriale, Revues.org admet les types "imageaccroche" et "facsimile".

**3. _Types de la classe "publications"_**
* souspartie
* numero

**B. Pour OpenEdition Books**

**1. _Types de la classe "textes"_**
* avantpropos
* preface
* chapitre
* source
* postface
* bibliographie
* index
* annexe
* adressebibliographique
* pageliminaire

_Remarque :_ les types "index" et "adressebibliographique" sont réservés aux ouvrages issus de la numérisation.

**2. _Types de la classe "fichiers"_**
* couverture1
* couverture4
* facsimile
* tdm

_Remarque :_ au niveau du volume, OpenEdition Books admet les types "couverture1", "couverture4", "tdm" et "facsimile". Au niveau de l'unité éditoriale, OpenEdition Books admet le type "facsimile".

**3. _Types de la classe "publications"_**
* livre
* souspartie




***
### `<fileSec>`
Chaque fichier contenu dans l’archive ZIP doit être décrit dans cette section dans une balise `<mets:file>`. 
1. Les attributs obligatoires de `<mets:file>` sont :
* ID : un identifiant unique ;
* MIMETYPE : le type MIME du fichier ;
* GROUPID : un identifiant commun à tous les fichiers représentant le même document et à toutes les images contenues dans ce document (par exemple : un même GROUPID pour les versions PDF, Word et XML/TEI, ainsi que pour les images appelées dans le fichier XML/TEI).
2. Les attributs optionnels sont :
* CHECKSUM : la valeur du checksum MD5 du fichier ;
* CHECKSUMTYPE : MD5.

3. Chaque balise `<mets:file>` doit contenir une balise `<mets:FLocat>` pointant vers le fichier. 
Deux attributs sont obligatoires :
* LOCTYPE : URL ;
* xlink:href. Il s'agit du chemin relatif vers le fichier dans l'archive ZIP.


_Exemple : fac-similé d’un article (pour Revues.org) :_

    <mets:fileSec>
          
        <mets:fileGrp ID="pdf_files">

            <mets:file ID="ID7-24-pdf1" MIMETYPE="application/pdf" GROUPID="7_24" CHECKSUM="0780cf4909d721838276a2e812859cf9" CHECKSUMTYPE="MD5">

               <mets:FLocat LOCTYPE="URL" xlink:href="sources/7-24.pdf"/>

            </mets:file>

        </mets:fileGrp>

    </mets:fileSec>

Le fichier décrit ici est un PDF nommé “7-24”. L'identifiant de la section `<fileSec>` de ce PDF (soit "ID7-24-pdf1")  est présent dans `<structMap>`:


    <mets:structMap>

       <mets:div TYPE="numero" DMDID="ID_2001_05_1">

            <mets:div TYPE="souspartie" ORDER="2" LABEL="titre de la sous-partie" DMDID="ID_2001_05_1-section1">

                <mets:div TYPE="article" ORDER="1" LABEL="Titre de l'article">

                    <mets:fptr FILEID="ID7-24-tei1"/>

                    <mets:fptr FILEID="ID7-24-pdf1"/>

                </mets:div>

            </mets:div>

        </mets:div>

    </mets:structMap>

***
### `<amdSec>`
Il faut renseigner une balise `<amdSec>` si l’on souhaite indiquer la source utilisée pour l’encodage. Cette source est soit « ocr », soit n’importe quelle autre valeur (qui indique qu’il ne s’agit pas d’OCR). 

Il faudra ajouter

■ _dans le 1er cas :_

    <mets:amdSec>

      <mets:digiprovMD ID="AMDID_XXX">

         <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

            <mets:xmlData>

                <mods:note type="sourcetype">ocr</mods:note>

            </mets:xmlData>

        </mets:mdWrap>

      </mets:digiprovMD>

    </mets:amdSec>


■ _ou dans le 2e cas :_

    <mets:amdSec>

       <mets:digiprovMD ID="AMDID_XXX">

          <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

              <mets:xmlData>

                  <mods:note type="sourcetype">publisher pdf</mods:note>

              </mets:xmlData>

          </mets:mdWrap>

       </mets:digiprovMD>

    </mets:amdSec>


La `<dmdSec>` de ce volume devra faire référence, à l’aide de l’attribut AMDID, à l’ID spécifié dans la balise `<amdSec>`.

_Exemple :_

`<mets:dmdSec ID="IDLIVRE" ADMID="AMDID_XXX">`


***
### `<dmdSec>`

**I) Présentation**

Chaque élément `<div>` utilisé dans la `<strucMap>` peut être décrit dans une `<dmdSec>` en MODS ([http://www.loc.gov/standards/mods](http://www.loc.gov/standards/mods)). La balise `<mets:dmdSec>` doit contenir un attribut obligatoire :
* ID : un identifiant unique correspondant à l'attribut DMDID utilisé dans la `<structMap>`

Les éléments `<dmdSec>` sont nécessaires pour : 
* tous les objets de classe "fichiers" : types “imageaccroche”, "couverture1" et “facsimile” pour Revues.org / "couverture1", "couverture4", "facsimile", "tdm" pour OpenEdition Books
* et toutes les publications : “numero” et “souspartie” pour Revues.org / "livre" et "souspartie" pour OpenEdition Books

qui sont présents dans `<structMap>` et auxquels des métadonnées sont associées. 


En revanche, les éléments `<dmdSec>` peuvent être omis pour les éléments de la classe "textes" (types “editorial", "article", "compterendu", "chronique", "actualite" pour Revues.org / "chapitre", "preface", etc. pour OpenEdition Books) ou pour les objets sans métadonnées.

Toutes les informations descriptives du volume doivent être présentées au format MODS dans l'élément METS suivant :
/mets:mets/mets:dmdSec[@ID="IDNUMERO"]/mets:mdWrap/mets:xmlData

_Exemple_ : _le fac-similé du volume pour OpenEditon Books :_

    <mets:dmdSec ID="livre1-facsimile">

        <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

            <mets:xmlData>

                <mods:titleInfo>

                    <mods:title>Titre du fac-similé</mods:title>

                </mods:titleInfo>

            </mets:xmlData>

        </mets:mdWrap>

    </mets:dmdSec>

Où l'ID="XXXX" de cette section renvoie dans la `<structMap>` à `<mets:div DMDID >` :

_Par exemple :_

     <mets:structMap>

            <mets:div TYPE="facsimile" ORDER="2" LABEL="fac-similé" DMDID="livre1-facsimile">

                <mets:fptr FILEID="livre1-pdf"/>

            </mets:div>
 
     </mets:structMap>

On retrouve l'identifiant de ce PDF (FILEID="YYYY") dans `<mets:fileSec>`:

    <mets:fileSec>

      <mets:fileGrp ID="pdf_files">

         <mets:file ID="livre1-pdf" MIMETYPE="application/pdf" GROUPID="livre1" CHECKSUM="527373ff4d089fdf38d4d2794ecd8787" CHECKSUMTYPE="MD5">

                <mets:FLocat LOCTYPE="URL" xlink:href="livre1.pdf" />

         </mets:file>

      </mets:fileGrp>

    </mets:fileSec>


**II) Les éléments du format MODS**

Dans `</mets:dmdSec>`, il faut placer tous les éléments descriptifs du volume au format MODS.

* Pour les éléments uniquement valables pour les livres, veuillez consulter [la documentation MODS spécifique à Openedition Books](doc-mods-openedition-Books).
* Pour les éléments qui ne sont acceptés que sur Revues.org, veuillez consulter [la documentation MODS spécifique à Revues.org](doc-mods-revues.org). 

Vous trouverez ci-dessous les règles concernant les éléments communs aux volumes d'OpenEdition Books et de Revues.org :

■ **Titre du volume**  

xpath : ./mods:titleInfo[not(@type)]/mods:title


■ **Sous-titre du volume**  

xpath : ./mods:titleInfo/mods:subTitle



■ **Titre(s) traduit(s) du volume**  

xpath : ./mods:titleInfo[@type="translated"]/mods:title[@xml:lang="LANG-ISO639-1"]
où LANG-ISO639-1 correspond à la langue du titre traduit selon la norme ISO639-1 (fr, en, de...). L’élément `<mods:title>` est répétable avec des valeurs de xml:lang différentes si le titre est traduit dans plusieurs langues.


■ **Directeur(s) de la publication**  

* Nom de famille :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="director"]/mods:namePart[@type="family"]
* Prénom :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="director"]/mods:namePart[@type="given"]
* Description :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="director"]/mods:description
Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.
_Exemple_ : `<`![CDATA[ `<p>`Lorem `<em>`Ipsum`</em></p>` ]]`>`


■ **Description physique de l’ouvrage**  

_Inusité sur Revues.org comme sur OpenEdition Books. Sur cette dernière plateforme, cette information ne s'affiche pas._

Contient la description physique de l’édition papier.  
xpath : ./mets:xmlData/mods:physicalDescription/mods:note


■ **Indexation**

Les éléments d'indexations doivent être placés dans des balises `<mods:subjects>`, distingués par un attribut "authority" et parfois "xml:lang" 
* Mots-clés en français :  
xpath : ./mods:subject[@authority="motsclesfr"]/mods:topic
* Keywords :  
xpath : ./mods:subject[@authority="motsclesen"]/mods:topic
* Parole chiave :  
xpath : ./mods:subject[@authority="motsclesit"]/mods:topic
* Schlagwortindex :  
xpath : ./mods:subject[@authority="motsclesde"]/mods:topic
* Palabras claves :  
xpath : ./mods:subject[@authority="motscleses"]/mods:topic
* Palavras chaves :  
xpath : ./mods:subject[@authority="motsclespt"]/mods:topic


■ **Les métadonnées des unités éditoriales (article, chapitre, etc.)**

Elles ne sont pas nécessaires, car elles sont déjà incluses dans les fichiers TEI de ces unités éditoriales.

■ **Les sous-parties**

Les métadonnées du type “souspartie” sont nécessaires, mais réduites. Dans la plupart des cas il n’y aura que le titre.  
Xpath : //mods:titleInfo/mods:title


_Par exemple pour une sous-partie dans une revue :_ 

    <mets:dmdSec ID="Z">

	   <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

		<mets:xmlData>

			<mods:titleInfo>

				<mods:title>Titre de la sous-partie</mods:title>

			</mods:titleInfo>

		</mets:xmlData>

	   </mets:mdWrap>

    </mets:dmdSec>

Lorsqu'est déclaré dans la `<structMap>` un élément de TYPE "souspartie" :

    <mets:structMap>

	   <mets:div TYPE="numero" DMDID="X">		
							
		<mets:div TYPE="souspartie" ORDER="1" LABEL="Titre de la sous-partie" DMDID="Z">

			<mets:div TYPE="article" ORDER="1" LABEL="Titre du premier article de la sous-partie">

				<mets:fptr FILEID="Y-tei1"/>

				<mets:fptr FILEID="Y-pdf1"/>

			</mets:div>

		</mets:div>

	   </mets:div>			
	
    </mets:structMap> 

■ **Les fichiers annexes : couverture, quatrième de couverture, image d'accroche, fac-similé et table des matières**

Les métadonnées des types "couverture1", "couverture4", "tdm", “imageaccroche” et "facsimile" sont nécessaires mais réduites. Dans la plupart des cas il n’y aura que le titre. 
 
Xpath : //mods:titleInfo/mods:title


_Par exemple :_ 

**Pour la couverture :**

    <mets:dmdSec ID="X">

      <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

        <mets:xmlData>

          <mods:titleInfo>

            <mods:title>Titre de l'image de couverture</mods:title>

          </mods:titleInfo>

        </mets:xmlData>

      </mets:mdWrap>

    </mets:dmdSec>

Lorsqu'est déclaré dans la `<structMap>` un élément de TYPE "couverture1" :

    <mets:structMap>

       ...

         <mets:div TYPE="couverture1" ORDER="Z" LABEL="Titre de l'image de couverture" DMDID="X">

             <mets:fptr FILEID="Y" />

         </mets:div>
      
      ...
   
    <mets:structMap>



Et que l'on retrouve dans la `<mets:fileSec>`:

    <mets:fileSec>

        ...

          <mets:fileGrp ID="img_files">

	        <mets:file ID="Y" MIMETYPE="image/png" CHECKSUM="W" CHECKSUMTYPE="WW">

				<mets:FLocat LOCTYPE="URL" xlink:href="files/Y.png" />

		</mets:file>

	 </mets:fileGrp>

       ...

    </mets:fileSec>


  




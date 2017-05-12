# La documentation MODS spécifique à OpenEdition Books

■ **Auteurs**

* Nom de famille :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:namePart[@type="family"]
* Prénom :   
xpath : ./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:namePart[@type="given"]
* Description :   
xpath : ./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:description.  
Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`).     
Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA. _Exemple_ : `<`![CDATA[ `<p>`Lorem `<em>`Ipsum`</em></p>` ]]`>`



■ **Editeur scientifique**

* Nom de famille :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:namePart[@type="family"]
* Prénom :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:namePart[@type="given"]
* Description :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:description



■ **Traducteur**

* Nom de famille :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:namePart[@type="family"]
* Prénom :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:namePart[@type="given"]
* Description :  
xpath : ./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:description


■ **ISBN HTML**

_Il ne s'agit pas d'un véritable ISBN, mais d'un code qui est fourni uniquement par OpenEdition._

xpath : ./mods:identifier[@type="htmlisbn"]

■ **Co-éditeur**

On n'indique pas dans le fichier METS l'éditeur principal du livre car celui-ci est défini à un niveau plus général dans le système d'information.
On renseigne par contre les éventuels co-éditeurs sous la forme suivante :  
xpath : ./mods:originInfo/mods:publisher

■ **Année d'édition**

xpath : ./mods:originInfo/mods:dateIssued[@encoding="w3cdtf"]

■ **Lieu d'édition**

xpath : ./mods:originInfo/mods:place/mods:placeTerm

■ **Numéro du livre dans la collection**

xpath : ./mods:part/mods:detail/mods:number

■ **Pagination**

 xpath : ./mods:physicalDescription/mods:extent

■ **Langue principale du livre**

La langue doit être exprimée selon la norme ISO639-1 (fr, en, de...)  
xpath : ./mods:language[@usage="primary"]/mods:languageTerm[@type="code"]

■ **Langue secondaire du livre**

La langue doit être exprimée selon la norme ISO639-1 (fr, en, de...)  
xpath : ./mods:language[not(@usage)]/mods:languageTerm[@type="code"]

■ **Licence**

xpath : ./mods:accessCondition

Cet élément ne peut contenir que les licences retenues par OpenEdition : 
* CC BY 3.0
* CC BY-NC 3.0
* CC BY-NC-ND 3.0
* CC BY-NC-SA 3.0
* CC BY-ND 3.0
* CC BY-SA 3.0
* OpenEdition Licence for Books

■ **Résumé du livre**

xpath : ./mods:abstract[@xml:lang="LANG-ISO639-1"][not(@type="excerpt")]
où LANG-ISO639-1 correspond à la langue du résumé selon la norme ISO639-1 (fr, en, de...).

Le champ est répétable avec des valeurs de xml:lang différentes si le texte est traduit dans plusieurs langues.
Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.

_Exemple_ : `<`![CDATA[ `<p>`Lorem `<em>`Ipsum`</em></p>` ]]`>`

■ **Extrait du livre**

xpath : ./mods:abstract[@type="excerpt"]

L’extrait du livre est utilisé en l’absence de résumé. Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.

_Exemple_ : `<`![CDATA[ `<p>`Lorem `<em>`Ipsum`</em></p>` ]]`>`

■ **Note de l’éditeur**

xpath : ./mods:note[@type="publisher"]

Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.


_Exemple_ : `<`![CDATA[ `<p>`Lorem `<em>`Ipsum`</em></p>` ]]`>`


■ **Introduction de la publication** 

_(Ce champ ne s'affiche pas dans la maquette.)_

xpath : ./mods:note[@xml:lang="LANG-ISO639-1"][not(@type="publisher")]
où LANG-ISO639-1 correspond à la langue de la note selon la norme ISO639-1 (fr, en, de...).

Le champ est répétable avec des valeurs de xml:lang différentes si le texte est traduit dans plusieurs langues.
Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.

_Exemple_ : `<`![CDATA[ `<p>`Lorem `<em>`Ipsum`</em></p>` ]]`>`

■ **Indexation**

Les éléments d'indexation doivent être placés dans des balises `<mods:subjects>`, distingués par un attribut "authority" :

* Bisac : xpath : ./mods:subject[@authority="bisac"]/mods:topic
(Ne peut contenir que les codes Bisac retenus par OpenEdition)
* ISI : xpath : ./mods:subject[@authority="isi"]/mods:topic
(Ne peut contenir que les éléments ISI retenus par OpenEdition)
* Openedition : xpath : ./mods:subject[@authority="openedition"]/mods:topic
(Ne peut contenir que les codes OpenEdition définis par OpenEdition)
* Personnes citées :

  ► Nom de famille : xpath : ./mods:subject[@authority="personnescitees"]/mods:name/mods:namePart[@type="family"]

  ► Prénom : xpath : ./mods:subject[@authority="personnescitees"]/mods:name/mods:namePart[@type="given"]


■ **Les documents annexes**

Il en existe quatre types pour OpenEdition Books : "couverture1", "couverture4", "tdm" et "facsimile".

Il faut créer une `<dmdSec>` toujours identique et définie par le type de document (cf ci-dessous) et y faire référence via l'attribut DMDID des éléments `<div>` correspondants.

♦ **Couverture :**

    <mets:dmdSec ID="XXX1">

      <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

        <mets:xmlData>

          <mods:titleInfo>

            <mods:title>Image de couverture</mods:title>

          </mods:titleInfo>

        </mets:xmlData>

      </mets:mdWrap>

    </mets:dmdSec>

Lorsqu'est déclaré dans la `<structMap>` un élément de TYPE "couverture1" :

    <mets:structMap>

       ...

         <mets:div TYPE="couverture1" ORDER="12" LABEL="image de couverture" DMDID="XXX1">

_Pour rappel : _
La couverture doit être au format image JPG ou PNG. La taille minimale des images de couverture doit être de 1400 px de large et la résolution de 300 dpi. Une image de couverture trop lourde ne sera pas correctement
prise en charge par Lodel : vous pouvez cependant proposer des fichiers allant jusqu’à
3000 px de large.

♦ **Quatrième de couverture :**

    <mets:dmdSec ID="XXX2">

       <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

         <mets:xmlData>

           <mods:titleInfo>

             <mods:title>Quatrième de couverture</mods:title>

           </mods:titleInfo>

         </mets:xmlData>

       </mets:mdWrap>

     </mets:dmdSec>

Lorsqu'est déclaré dans la `<structMap>` un élément de TYPE "couverture4" :
  
    <mets:structMap>

       ...

         <mets:div TYPE="couverture4" ORDER="12" LABEL="Quatrième de couverture" DMDID="XXX2">

♦ **Fac-similé :**

    <mets:dmdSec ID="XXX3">

       <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

         <mets:xmlData>

           <mods:titleInfo>

             <mods:title>Fac-similé</mods:title>

           </mods:titleInfo>

         </mets:xmlData>

       </mets:mdWrap>

    </mets:dmdSec>

Lorsqu'est déclaré dans la `<structMap>` un élément de TYPE "facsimile" :

    <mets:structMap>

       ...

         <mets:div TYPE="facsimile" ORDER="12" LABEL="fac_similé" DMDID="XXX3">

♦ **Table des matières :**

    <mets:dmdSec ID="XXX4">

       <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

         <mets:xmlData>

           <mods:titleInfo>

             <mods:title>Table des matières</mods:title>

           </mods:titleInfo>

         </mets:xmlData>

       </mets:mdWrap>`

    </mets:dmdSec>`

Lorsqu'est déclaré dans la `<structMap>` un élément de TYPE "tdm" :

    <mets:structMap>

       ...

         <mets:div TYPE="tdm" ORDER="12" LABEL="Table des matières" DMDID="XXX4">



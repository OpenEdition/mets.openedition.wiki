# La documentation MODS spécifique à Revues.org

■ **ISBN**

xpath : ./mods:identifier[@type="isbn"]

■ **Date de publication électronique**

xpath : ./mods:originInfo/mods:dateIssued[@encoding="w3cdtf"]

Sous la forme YYYY-MM-DD.

■ **Date de publication papier**

xpath : ./mods:originInfo/mods:dateOther[@encoding="w3cdtf"]

Sous la forme YYYY-MM-DD.

■ **Numéro du volume dans la revue**

xpath : ./mods:identifier[@type="issue number"]

■ **Langue du volume**

xpath : ./mods:language[@usage="primary"]/mods:languageTerm

La langue doit être exprimée selon la norme ISO639-1 (fr, en, de...).

■ **Licence**

_(Habituellement la licence est choisie au niveau du site et s'applique à tous les volumes. Si vous désirez une licence spécifique pour un volume particulier, nous vous remercions de contacter revues@openedition.org.)_

xpath : ./mods:accessCondition

■ **Introduction du volume (4e de couverture)**

xpath : './mets:xmlData/mods:note[not(@type="publisher")]'[@xml:lang="LANG-ISO639-1"]

Où LANG-ISO639-1 correspond à la langue de l'introduction selon la norme ISO639-1 (fr, en, de...).
Le champ est répétable avec des valeurs de xml:lang différentes si le titre est traduit dans plusieurs langues.
Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.

_Exemple_ : `<`![CDATA[ `<p>`Lorem `<em>`Ipsum`</em></p>` ]]`>`

■ **Note de la rédaction au sujet de la publication**

xpath : './mets:xmlData/mods:note[@type="publisher"]'


■ **Indexation**

Les éléments d'indexation doivent être placés dans des balises `<mods:subjects>`, distingués par un attribut "authority" :

* Entrée d'index thématique :  xpath : ./mods:subject[@authority="theme"]/mods:topic
* Entrée d'index géographique :  xpath : ./mods:subject[@authority="geographie"]/mods:topic
* Entrée d'index chronologique  : xpath : ./mods:subject[@authority="chrono"]/mods:topic


■ **Introduction d'une sous-partie**

La balise `<mods:note>` permettra de renseigner l'éventuel texte d’introduction d'une sous-partie.
 
■ **Image d'accroche**

Pour le type "imageaccroche", on peut créer une `<dmdSec>` avec seulement le titre de cette image d'accroche :

    <mets:dmdSec ID="XXX5">

      <mets:mdWrap MDTYPE="MODS" MIMETYPE="text/xml">

        <mets:xmlData>

          <mods:titleInfo>

            <mods:title>Image d'accroche</mods:title>

          </mods:titleInfo>

        </mets:xmlData>

      </mets:mdWrap>

    </mets:dmdSec>

Lorsque l'image d'accroche est déclarée dans la `<structMap>` de cette manière :

    <mets:structMap>

        ...

          <mets:div TYPE="imageaccroche" ORDER="12" LABEL="Image d’accroche" DMDID="XXX5">

  

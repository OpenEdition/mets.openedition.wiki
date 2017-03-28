# La documentation MODS spécifique à Openedition Books

* **Auteurs**

* Nom de famille : xpath : ./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:namePart[@type="family"]
* Prénom : xpath : ./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:namePart[@type="given"]
* Description : xpath : ./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:description. Le contenu de ce champ peut contenir du texte brut ou des éléments html simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code html dans un CDATA.

_Exemple_ : `<`![CDATA[ `<p>`Lorem `<em>`Ipsum`</em></p>` ]]`>`



■ **Editeur scientifique**

* Nom de famille : xpath : ./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:namePart[@type="family"]
* Prénom : xpath : ./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:namePart[@type="given"]
* Description : xpath : ./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:description



■ **Traducteur**

* Nom de famille : xpath : ./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:namePart[@type="family"]
* Prénom : xpath : ./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:namePart[@type="given"]
* Description : xpath : ./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:description


■ **ISBN HTML** (version en ligne html : ISBN fourni uniquement par OpenEdition)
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

■**Pagination**

 xpath : ./mods:physicalDescription/mods:extent

■**Langue principale du livre**

 la langue doit être exprimée selon la norme ISO639-1 (fr, en, de...)
xpath : ./mods:language[@usage="primary"]/mods:languageTerm[@type="code"]

■ **Langue secondaire du livre**

La langue doit être exprimée selon la norme ISO639-1 (fr, en, de...)
xpath : ./mods:language[not(@usage)]/mods:languageTerm[@type="code"]

■ **Licence**

xpath : ./mods:accessCondition
(Ne peut contenir que les licences retenus par OpenEdition)


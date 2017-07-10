# La documentation MODS spécifique à OpenEdition Books

Se référer à [la documentation Mets pour OpenEdition](doc-mets-openedition#dmdsec) pour les éléments Mods communs à OpenEdition Books et à Revues.org.

**Cette page détaille les éléments spécifiques à OpenEdition Books.**

## Auteur

* Nom de famille :  

xpath : `./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:namePart[@type="family"]`
* Prénom :   
xpath : `./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:namePart[@type="given"]`
* Description :   
xpath : `./mods:name[mods:role/mods:roleTerm/text()="author"]/mods:description`
Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.  
_Exemple_ : `<![CDATA[ <p>Lorem <em>Ipsum</em></p> ]]>`



## Éditeur scientifique

* Nom de famille :  
xpath : `./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:namePart[@type="family"]`
* Prénom :  
xpath : `./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:namePart[@type="given"]`
* Description :  
xpath : `./mods:name[mods:role/mods:roleTerm/text()="editor"]/mods:description`



## Traducteur

* Nom de famille :  
xpath : `./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:namePart[@type="family"]`
* Prénom :  
xpath : `./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:namePart[@type="given"]`
* Description :  
xpath : `./mods:name[mods:role/mods:roleTerm/text()="translator"]/mods:description`


## ISBN HTML

xpath : `./mods:identifier[@type="htmlisbn"]` _(fourni uniquement par OpenEdition)._

## Co-éditeur 

On n'indique pas dans le fichier METS l'éditeur principal du livre, car celui-ci est défini à un niveau plus général dans le système d'information.
On renseigne par contre les éventuels co-éditeurs sous la forme suivante :  
xpath : `./mods:originInfo/mods:publisher`


## Année d'édition  

Au format : YYYY
xpath : `./mods:originInfo/mods:dateIssued[@encoding="w3cdtf"]`

## Lieu d'édition

xpath : `./mods:originInfo/mods:place/mods:placeTerm`

## Numéro du livre dans la collection

xpath : `./mods:part/mods:detail/mods:number`

## Pagination

 xpath : `./mods:physicalDescription/mods:extent`

## Langue principale du livre

xpath : `./mods:language[@usage="primary"]/mods:languageTerm[@type="code"]`  
La langue doit être exprimée selon la norme ISO639-1 (fr, en, de...)  

## Langue secondaire du livre

xpath : `./mods:language[not(@usage)]/mods:languageTerm[@type="code"]`
La langue doit être exprimée selon la norme ISO639-1 (fr, en, de...)  

## Licence

xpath : `./mods:accessCondition`

Cet élément ne peut contenir que les licences retenues par OpenEdition :   
* CC BY 3.0
* CC BY-NC 3.0
* CC BY-NC-ND 3.0
* CC BY-NC-SA 3.0
* CC BY-ND 3.0
* CC BY-SA 3.0
* OpenEdition Licence for Books

## Résumé du livre

xpath : `./mods:abstract[@xml:lang="LANG-ISO639-1"][not(@type="excerpt")]`  
où LANG-ISO639-1 correspond à la langue du résumé selon la norme ISO639-1 (fr, en, de...).

Le champ est répétable avec des valeurs de "xml:lang" différentes si le texte est traduit dans plusieurs langues.
Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.

_Exemple_ : `<![CDATA[ <p>Lorem <em>Ipsum</em></p> ]]>`

## Extrait du livre

xpath : ./mods:abstract[@type="excerpt"]

L’extrait du livre est utilisé en l’absence de résumé. Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.

_Exemple_ : `<![CDATA[ <p>Lorem <em>Ipsum</em></p> ]]>`

## Note de l’éditeur

xpath : `./mods:note[@type="publisher"]`

Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.


_Exemple_ : `<![CDATA[ <p>Lorem <em>Ipsum</em></p> ]]>`


## Introduction de la publication

_(Ce champ ne s'affiche pas dans la maquette.)_

xpath : `./mods:note[@xml:lang="LANG-ISO639-1"][not(@type="publisher")]`
où LANG-ISO639-1 correspond à la langue de la note selon la norme ISO639-1 (fr, en, de...).

Le champ est répétable avec des valeurs de "xml:lang" différentes si le texte est traduit dans plusieurs langues.
Ce champ peut contenir du texte brut ou des éléments HTML simples  (`<p>`, `<em>`, `<strong>`, `<br/>`). Pour des raisons de commodité dans la validation XML du fichier METS, il faut placer le code HTML dans un CDATA.

_Exemple_ : `<![CDATA[ <p>Lorem <em>Ipsum</em></p> ]]>`

## Indexation

Les éléments d'indexation doivent être placés dans des balises `<mods:subjects>`, distingués par un attribut "authority".
Les différents index sont :  

### Index des personnes citées :

* Nom de famille :  
xpath : `./mods:subject[@authority="personnescitees"]/mods:name/mods:namePart[@type="family"]`  
* Prénom :  
xpath : `./mods:subject[@authority="personnescitees"]/mods:name/mods:namePart[@type="given"]`

### Bisac :   
xpath : `./mods:subject[@authority="bisac"]/mods:topic`

_Remarque :_  
* cet index ne doit contenir qu'une seule entrée pour Lodel ;  
* cet index ne peut contenir que [les codes Bisac retenus par OpenEdition](entrees-bisac-openedition).


### ISI :  
xpath : `./mods:subject[@authority="isi"]/mods:topic`

_Attention : la saisie des entrées de cet index est réservée à l'équipe d'OpenEdition._  
(Cet index ne peut contenir que les éléments ISI retenus par OpenEdition)

### Index Openedition :  
xpath : `./mods:subject[@authority="openedition"]/mods:topic`

_Attention : la saisie des entrées de cet index est réservée à l'équipe d'OpenEdition._  
(cet index ne peut contenir que les codes OpenEdition définis par OpenEdition)


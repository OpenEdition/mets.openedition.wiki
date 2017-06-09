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

* Personnes citées :

  ► Nom de famille : xpath : ./mods:subject[@authority="personnescitees"]/mods:name/mods:namePart[@type="family"]

  ► Prénom : xpath : ./mods:subject[@authority="personnescitees"]/mods:name/mods:namePart[@type="given"]

* Bisac : xpath : ./mods:subject[@authority="bisac"]/mods:topic

**Attention :**

► cet index ne doit contenir qu'une seule entrée **

► cet index ne peut contenir que [les codes Bisac retenus par OpenEdition](entrees-bisac-openedition)

**entrées**             **description**
ARC		ARCHITECTURE
ARC000000		ARCHITECTURE / General
ARC001000		ARCHITECTURE / Criticism
ARC002000		ARCHITECTURE / Decoration & Ornament
ARC003000		ARCHITECTURE / Buildings / Residential
ARC004000		ARCHITECTURE / Design, Drafting, Drawing & Presentation
ARC005000		ARCHITECTURE / History / General
ARC005010		ARCHITECTURE / History / Prehistoric & Primitive
ARC005020		ARCHITECTURE / History / Ancient & Classical
ARC005030		ARCHITECTURE / History / Medieval
ARC005040		ARCHITECTURE / History / Renaissance
ARC005050		ARCHITECTURE / History / Baroque & Rococo
ARC005060		ARCHITECTURE / History / Romanticism
ARC005070		ARCHITECTURE / History / Modern (late 19th Century to 1945)
ARC005080		ARCHITECTURE / History / Contemporary (1945-)
ARC006000		ARCHITECTURE / Individual Architects & Firms / General
ARC006010		ARCHITECTURE / Individual Architects & Firms / Essays
ARC006020		ARCHITECTURE / Individual Architects & Firms / Monographs
ARC007000		ARCHITECTURE / Interior Design / General
ARC007010		ARCHITECTURE / Interior Design / Lighting
ARC008000		ARCHITECTURE / Landscape
ARC009000		ARCHITECTURE / Methods & Materials
ARC010000		ARCHITECTURE / Urban & Land Use Planning
ARC011000		ARCHITECTURE / Buildings / Public, Commercial & Industrial
ARC012000		ARCHITECTURE / Reference
ARC013000		ARCHITECTURE / Study & Teaching
ARC014000		ARCHITECTURE / Historic Preservation / General
ARC014010		ARCHITECTURE / Historic Preservation / Restoration Techniques
ARC015000		ARCHITECTURE / Professional Practice
ARC016000		ARCHITECTURE / Buildings / Religious
ARC017000		ARCHITECTURE / Project Management
ARC018000		ARCHITECTURE / Sustainability & Green Design
ARC019000		ARCHITECTURE / Codes & Standards
ARC020000		ARCHITECTURE / Regional
ARC021000		ARCHITECTURE / Security Design
ARC022000		ARCHITECTURE / Adaptive Reuse & Renovation
ARC023000		ARCHITECTURE / Annuals
ARC024000		ARCHITECTURE / Buildings / General
ARC024010		ARCHITECTURE / Buildings / Landmarks & Monuments
ART		ART
ART000000		ART / General
ART002000		ART / Techniques / Airbrush
ART003000		ART / Techniques / Calligraphy
ART004000		ART / Techniques / Cartooning
ART006000		ART / Collections, Catalogs, Exhibitions / General
ART006010		ART / Collections, Catalogs, Exhibitions / Group Shows
ART006020		ART / Collections, Catalogs, Exhibitions / Permanent Collections
ART007000		ART / Color Theory
ART008000		ART / Conceptual
ART009000		ART / Criticism & Theory
ART010000		ART / Techniques / Drawing
ART013000		ART / Folk & Outsider Art
ART015000		ART / History / General
ART015010		ART / African
ART015020		ART / American / General
ART015030		ART / European
ART015040		ART / Canadian
ART015050		ART / History / Prehistoric & Primitive
ART015060		ART / History / Ancient & Classical
ART015070		ART / History / Medieval
ART015080		ART / History / Renaissance
ART015090		ART / History / Baroque & Rococo
ART015100		ART / History / Modern (late 19th Century to 1945)
ART015110		ART / History / Contemporary (1945-)
ART015120		ART / History / Romanticism
ART016000		ART / Individual Artists / General
ART016010		ART / Individual Artists / Artists' Books
ART016020		ART / Individual Artists / Essays
ART016030		ART / Individual Artists / Monographs
ART017000		ART / Mixed Media
ART018000		ART / Techniques / Oil Painting
ART019000		ART / Asian
ART020000		ART / Techniques / Painting
ART021000		ART / Techniques / Pastel Drawing
ART023000		ART / Popular Culture
ART024000		ART / Techniques / Printmaking
ART025000		ART / Reference
ART026000		ART / Sculpture & Installation
ART027000		ART / Study & Teaching
ART028000		ART / Techniques / General
ART029000		ART / Techniques / Watercolor Painting
ART031000		ART / Techniques / Acrylic Painting
ART033000		ART / Techniques / Pen & Ink Drawing
ART034000		ART / Techniques / Pencil Drawing
ART035000		ART / Subjects & Themes / Religious
ART037000		ART / Art & Politics
ART038000		ART / American / African American
ART039000		ART / American / Asian American
ART040000		ART / American / Hispanic American
ART041000		ART / Native American
ART042000		ART / Australian & Oceanian
ART043000		ART / Business Aspects
ART044000		ART / Caribbean & Latin American
ART045000		ART / Ceramics
ART046000		ART / Digital
ART047000		ART / Middle Eastern
ART048000		ART / Prints
ART049000		ART / Russian & Former Soviet Union
ART050000		ART / Subjects & Themes / General
ART050010		ART / Subjects & Themes / Human Figure
ART050020		ART / Subjects & Themes / Landscapes & Seascapes
ART050030		ART / Subjects & Themes / Plants & Animals
ART050040		ART / Subjects & Themes / Portraits
ART050050		ART / Subjects & Themes / Erotica
ART051000		ART / Techniques / Color
ART052000		ART / Techniques / Life Drawing
ART053000		ART / Techniques / Sculpting
ART054000		ART / Annuals
ART055000		ART / Body Art & Tattooing
ART056000		ART / Conservation & Preservation
ART057000		ART / Film & Video
ART058000		ART / Graffiti & Street Art
ART059000		ART / Museum Studies
ART060000		ART / Performance

BIO		BIOGRAPHY & AUTOBIOGRAPHY
BIO007000		BIOGRAPHY & AUTOBIOGRAPHY / Literary
BIO022000		BIOGRAPHY & AUTOBIOGRAPHY / Women
BIO026000		BIOGRAPHY & AUTOBIOGRAPHY / Personal Memoirs

BUS		BUSINESS & ECONOMICS
BUS000000		BUSINESS & ECONOMICS / General
BUS001000		BUSINESS & ECONOMICS / Accounting/General
BUS001010		BUSINESS & ECONOMICS / Accounting / Financial
BUS001020		BUSINESS & ECONOMICS / Accounting / Governmental
BUS001030		BUSINESS & ECONOMICS / International / Accounting
BUS001040		BUSINESS & ECONOMICS / Accounting / Managerial
BUS001050		BUSINESS & ECONOMICS / Accounting / Standards (GAAP, IFRS, etc.)
BUS002000		BUSINESS & ECONOMICS / Advertising & Promotion
BUS003000		BUSINESS & ECONOMICS / Auditing
BUS004000		BUSINESS & ECONOMICS / Banks & Banking
BUS005000		BUSINESS & ECONOMICS / Bookkeeping
BUS006000		BUSINESS & ECONOMICS / Budgeting
BUS007000		BUSINESS & ECONOMICS / Business Communication / General
BUS007010		BUSINESS & ECONOMICS / Business Communication / Meetings & Presentations
BUS008000		BUSINESS & ECONOMICS / Business Ethics
BUS009000		BUSINESS & ECONOMICS / Business Etiquette
BUS010000		BUSINESS & ECONOMICS / Business Law
BUS011000		BUSINESS & ECONOMICS / Business Writing
BUS012000		BUSINESS & ECONOMICS / Careers / General
BUS012010		BUSINESS & ECONOMICS / Careers / Internships
BUS013000		BUSINESS & ECONOMICS / Commercial Policy
BUS014000		BUSINESS & ECONOMICS / Investments & Securities / Commodities
BUS015000		BUSINESS & ECONOMICS / Mergers & Acquisitions
BUS016000		BUSINESS & ECONOMICS / Consumer Behavior
BUS017000		BUSINESS & ECONOMICS / Corporate Finance
BUS018000		BUSINESS & ECONOMICS / Customer Relations
BUS019000		BUSINESS & ECONOMICS / Decision-Making & Problem Solving
BUS020000		BUSINESS & ECONOMICS / Development / Business Development
BUS021000		BUSINESS & ECONOMICS / Econometrics
BUS022000		BUSINESS & ECONOMICS / Economic Conditions
BUS023000		BUSINESS & ECONOMICS / Economic History
BUS024000		BUSINESS & ECONOMICS / Education
BUS025000		BUSINESS & ECONOMICS / Entrepreneurship
BUS026000		BUSINESS & ECONOMICS / Exports & Imports
BUS027000		BUSINESS & ECONOMICS / Finance
BUS028000		BUSINESS & ECONOMICS / Foreign Exchange
BUS029000		BUSINESS & ECONOMICS / Free Enterprise
BUS030000		BUSINESS & ECONOMICS / Human Resources & Personnel Management
BUS031000		BUSINESS & ECONOMICS / Inflation
BUS032000		BUSINESS & ECONOMICS / Infrastructure
BUS033000		BUSINESS & ECONOMICS / Insurance / General
BUS033010		BUSINESS & ECONOMICS / Insurance / Automobile
BUS033020		BUSINESS & ECONOMICS / Insurance / Casualty
BUS033040		BUSINESS & ECONOMICS / Insurance / Health
BUS033050		BUSINESS & ECONOMICS / Insurance / Liability
BUS033060		BUSINESS & ECONOMICS / Insurance / Life
BUS033070		BUSINESS & ECONOMICS / Insurance / Risk Assessment & Management
BUS033080		BUSINESS & ECONOMICS / Insurance / Property
BUS034000		BUSINESS & ECONOMICS / Interest
BUS035000		BUSINESS & ECONOMICS / International / General
BUS036000		BUSINESS & ECONOMICS / Investments & Securities / General
BUS036010		BUSINESS & ECONOMICS / Investments & Securities / Bonds
BUS036020		BUSINESS & ECONOMICS / Investments & Securities / Futures
BUS036030		BUSINESS & ECONOMICS / Investments & Securities / Mutual Funds
BUS036040		BUSINESS & ECONOMICS / Investments & Securities / Options
BUS036050		BUSINESS & ECONOMICS / Investments & Securities / Real Estate
BUS036060		BUSINESS & ECONOMICS / Investments & Securities / Stocks
BUS037020		BUSINESS & ECONOMICS / Careers / Job Hunting
BUS038000		BUSINESS & ECONOMICS / Labor
BUS039000		BUSINESS & ECONOMICS / Economics / Macroeconomics
BUS040000		BUSINESS & ECONOMICS / Mail Order
BUS041000		BUSINESS & ECONOMICS / Management
BUS042000		BUSINESS & ECONOMICS / Management Science
BUS043000		BUSINESS & ECONOMICS / Marketing / General
BUS043010		BUSINESS & ECONOMICS / Marketing / Direct
BUS043020		BUSINESS & ECONOMICS / Marketing / Industrial
BUS043030		BUSINESS & ECONOMICS / International / Marketing
BUS043040		BUSINESS & ECONOMICS / Marketing / Multilevel
BUS043050		BUSINESS & ECONOMICS / Marketing / Telemarketing
BUS043060		BUSINESS & ECONOMICS / Marketing / Research
BUS044000		BUSINESS & ECONOMICS / Economics / Microeconomics
BUS045000		BUSINESS & ECONOMICS / Money & Monetary Policy
BUS046000		BUSINESS & ECONOMICS / Motivational
BUS047000		BUSINESS & ECONOMICS / Negotiating
BUS048000		BUSINESS & ECONOMICS / New Business Enterprises
BUS049000		BUSINESS & ECONOMICS / Operations Research
BUS050000		BUSINESS & ECONOMICS / Personal Finance / General
BUS050010		BUSINESS & ECONOMICS / Personal Finance / Budgeting
BUS050020		BUSINESS & ECONOMICS / Personal Finance / Investing
BUS050030		BUSINESS & ECONOMICS / Personal Finance / Money Management
BUS050040		BUSINESS & ECONOMICS / Personal Finance / Retirement Planning
BUS050050		BUSINESS & ECONOMICS / Personal Finance / Taxation
BUS051000		BUSINESS & ECONOMICS / Public Finance
BUS052000		BUSINESS & ECONOMICS / Public Relations
BUS053000		BUSINESS & ECONOMICS / Quality Control
BUS054000		BUSINESS & ECONOMICS / Real Estate / General
BUS054010		BUSINESS & ECONOMICS / Real Estate / Buying & Selling Homes
BUS054020		BUSINESS & ECONOMICS / Real Estate / Commercial
BUS054030		BUSINESS & ECONOMICS / Real Estate / Mortgages
BUS055000		BUSINESS & ECONOMICS / Reference
BUS056030		BUSINESS & ECONOMICS / Careers / Resumes
BUS057000		BUSINESS & ECONOMICS / Industries / Retailing
BUS058000		BUSINESS & ECONOMICS / Sales & Selling / General
BUS058010		BUSINESS & ECONOMICS / Sales & Selling / Management
BUS059000		BUSINESS & ECONOMICS / Skills
BUS060000		BUSINESS & ECONOMICS / Small Business
BUS061000		BUSINESS & ECONOMICS / Statistics
BUS062000		BUSINESS & ECONOMICS / Structural Adjustment
BUS063000		BUSINESS & ECONOMICS / Strategic Planning
BUS064000		BUSINESS & ECONOMICS / Taxation / General
BUS064010		BUSINESS & ECONOMICS / Taxation / Corporate
BUS064020		BUSINESS & ECONOMICS / International / Taxation
BUS064030		BUSINESS & ECONOMICS / Taxation / Small Business
BUS065000		BUSINESS & ECONOMICS / Total Quality Management
BUS066000		BUSINESS & ECONOMICS / Training
BUS067000		BUSINESS & ECONOMICS / Urban & Regional
BUS068000		BUSINESS & ECONOMICS / Development / Economic Development
BUS069000		BUSINESS & ECONOMICS / Economics / General
BUS069010		BUSINESS & ECONOMICS / Economics / Comparative
BUS069020		BUSINESS & ECONOMICS / International / Economics
BUS069030		BUSINESS & ECONOMICS / Economics / Theory
BUS070000		BUSINESS & ECONOMICS / Industries / General
BUS070010		BUSINESS & ECONOMICS / Industries / Agribusiness
BUS070020		BUSINESS & ECONOMICS / Industries / Automobile Industry
BUS070030		BUSINESS & ECONOMICS / Industries / Computer Industry
BUS070040		BUSINESS & ECONOMICS / Industries / Energy
BUS070050		BUSINESS & ECONOMICS / Industries / Manufacturing
BUS070060		BUSINESS & ECONOMICS / Industries / Media & Communications
BUS070070		BUSINESS & ECONOMICS / Industries / Park & Recreation Management
BUS070080		BUSINESS & ECONOMICS / Industries / Service
BUS070090		BUSINESS & ECONOMICS / Industries / Fashion & Textile Industry
BUS070100		BUSINESS & ECONOMICS / Industries / Transportation
BUS070110		BUSINESS & ECONOMICS / Industries / Entertainment
BUS070120		BUSINESS & ECONOMICS / Industries / Food Industry
BUS070130		BUSINESS & ECONOMICS / Industries / Pharmaceutical & Biotechnology
BUS071000		BUSINESS & ECONOMICS / Leadership
BUS072000		BUSINESS & ECONOMICS / Development / Sustainable Development
BUS073000		BUSINESS & ECONOMICS / Commerce
BUS074000		BUSINESS & ECONOMICS / Nonprofit Organizations & Charities
BUS075000		BUSINESS & ECONOMICS / Consulting
BUS076000		BUSINESS & ECONOMICS / Purchasing & Buying
BUS077000		BUSINESS & ECONOMICS / Corporate & Business History
BUS078000		BUSINESS & ECONOMICS / Distribution
BUS079000		BUSINESS & ECONOMICS / Government & Business
BUS080000		BUSINESS & ECONOMICS / Home-Based Businesses
BUS081000		BUSINESS & ECONOMICS / Industries / Hospitality, Travel & Tourism
BUS082000		BUSINESS & ECONOMICS / Industrial Management
BUS083000		BUSINESS & ECONOMICS / Information Management
BUS084000		BUSINESS & ECONOMICS / Office Automation
BUS085000		BUSINESS & ECONOMICS / Organizational Behavior
BUS086000		BUSINESS & ECONOMICS / Forecasting
BUS087000		BUSINESS & ECONOMICS / Production & Operations Management
BUS088000		BUSINESS & ECONOMICS / Time Management
BUS089000		BUSINESS & ECONOMICS / Secretarial Aids & Training
BUS090000		BUSINESS & ECONOMICS / E-Commerce / General
BUS090010		BUSINESS & ECONOMICS / E-Commerce / Internet Marketing
BUS090030		BUSINESS & ECONOMICS / E-Commerce / Online Trading
BUS090040		BUSINESS & ECONOMICS / E-Commerce / Auctions & Small Business
BUS091000		BUSINESS & ECONOMICS / Business Mathematics
BUS092000		BUSINESS & ECONOMICS / Development / General
BUS093000		BUSINESS & ECONOMICS / Facility Management
BUS094000		BUSINESS & ECONOMICS / Green Business
BUS095000		BUSINESS & ECONOMICS / Office Equipment & Supplies
BUS096000		BUSINESS & ECONOMICS / Office Management
BUS097000		BUSINESS & ECONOMICS / Workplace Culture
BUS098000		BUSINESS & ECONOMICS / Knowledge Capital
BUS099000		BUSINESS & ECONOMICS / Environmental Economics
BUS100000		BUSINESS & ECONOMICS / Museum Administration & Museology
BUS101000		BUSINESS & ECONOMICS / Project Management
BUS102000		BUSINESS & ECONOMICS / Outsourcing
BUS103000		BUSINESS & ECONOMICS / Organizational Development
BUS104000		BUSINESS & ECONOMICS / Corporate Governance
BUS105000		BUSINESS & ECONOMICS / Franchises
BUS106000		BUSINESS & ECONOMICS / Mentoring & Coaching
BUS107000		BUSINESS & ECONOMICS / Personal Success
BUS108000		BUSINESS & ECONOMICS / Research & Development
BUS109000		BUSINESS & ECONOMICS / Women in Business

COM		COMPUTERS
COM000000		COMPUTERS / General
COM009000		COMPUTERS / CD-DVD Technology

EDU		EDUCATION
EDU015000		EDUCATION / Higher

FOR		FOREIGN LANGUAGE STUDY
FOR033000		FOREIGN LANGUAGE STUDY / Ancient Languages

HIS		HISTORY
HIS000000		HISTORY / General
HIS001000		HISTORY / Africa / General
HIS001010		HISTORY / Africa / Central
HIS001020		HISTORY / Africa / East
HIS001030		HISTORY / Africa / North
HIS001040		HISTORY / Africa / South / General
HIS001050		HISTORY / Africa / West
HIS002000		HISTORY / Ancient / General
HIS002010		HISTORY / Ancient / Greece
HIS002020		HISTORY / Ancient / Rome
HIS002030		HISTORY / Ancient / Egypt
HIS003000		HISTORY / Asia / General
HIS004000		HISTORY / Australia & New Zealand
HIS005000		HISTORY / Europe / Baltic States
HIS006000		HISTORY / Canada / General
HIS006010		HISTORY / Canada / Pre-Confederation (to 1867)
HIS006020		HISTORY / Canada / Post-Confederation (1867-)
HIS007000		HISTORY / Latin America / Central America
HIS008000		HISTORY / Asia / China
HIS009000		HISTORY / Middle East / Egypt
HIS010000		HISTORY / Europe / General
HIS010010		HISTORY / Europe / Eastern
HIS010020		HISTORY / Europe / Western
HIS012000		HISTORY / Europe / Former Soviet Republics
HIS013000		HISTORY / Europe / France
HIS014000		HISTORY / Europe / Germany
HIS015000		HISTORY / Europe / Great Britain
HIS016000		HISTORY / Historiography
HIS017000		HISTORY / Asia / India & South Asia
HIS018000		HISTORY / Europe / Ireland
HIS019000		HISTORY / Middle East / Israel
HIS020000		HISTORY / Europe / Italy
HIS021000		HISTORY / Asia / Japan
HIS022000		HISTORY / Jewish
HIS023000		HISTORY / Asia / Korea
HIS024000		HISTORY / Latin America / General
HIS025000		HISTORY / Latin America / Mexico
HIS026000		HISTORY / Middle East / General
HIS027000		HISTORY / Military / General
HIS027010		HISTORY / Military / Biological & Chemical Warfare
HIS027020		HISTORY / Military / Korean War
HIS027030		HISTORY / Military / Nuclear Warfare
HIS027040		HISTORY / Military / Persian Gulf War (1991)
HIS027050		HISTORY / Military / Pictorial
HIS027060		HISTORY / Military / Strategy
HIS027070		HISTORY / Military / Vietnam War
HIS027080		HISTORY / Military / Weapons
HIS027090		HISTORY / Military / World War I
HIS027100		HISTORY / Military / World War II
HIS027110		HISTORY / Military / United States
HIS027120		HISTORY / Military / Veterans
HIS027130		HISTORY / Military / Other
HIS027140		HISTORY / Military / Aviation
HIS027150		HISTORY / Military / Naval
HIS027160		HISTORY / Military / Canada
HIS027170		HISTORY / Military / Iraq War (2003-)
HIS027180		HISTORY / Military / Special Forces
HIS027190		HISTORY / Military / Afghan War (2001-)
HIS028000		HISTORY / Native American
HIS029000		HISTORY / North America
HIS030000		HISTORY / Reference
HIS031000		HISTORY / Revolutionary
HIS032000		HISTORY / Europe / Russia & the Former Soviet Union
HIS033000		HISTORY / Latin America / South America
HIS035000		HISTORY / Study & Teaching
HIS036000		HISTORY / United States / General
HIS036010		HISTORY / United States / State & Local / General
HIS036020		HISTORY / United States / Colonial Period (1600-1775)
HIS036030		HISTORY / United States / Revolutionary Period (1775-1800)
HIS036040		HISTORY / United States / 19th Century
HIS036050		HISTORY / United States / Civil War Period (1850-1877)
HIS036060		HISTORY / United States / 20th Century
HIS036070		HISTORY / United States / 21st Century
HIS036080		HISTORY / United States / State & Local / Middle Atlantic (DC, DE, MD, NJ, NY, PA)
HIS036090		HISTORY / United States / State & Local / Midwest (IA, IL, IN, KS, MI, MN, MO, ND, NE, OH, SD, WI)
HIS036100		HISTORY / United States / State & Local / New England (CT, MA, ME, NH, RI, VT)
HIS036110		HISTORY / United States / State & Local / Pacific Northwest (OR, WA)
HIS036120		HISTORY / United States / State & Local / South (AL, AR, FL, GA, KY, LA, MS, NC, SC, TN, VA, WV)
HIS036130		HISTORY / United States / State & Local / Southwest (AZ, NM, OK, TX)
HIS036140		HISTORY / United States / State & Local / West (AK, CA, CO, HI, ID, MT, NV, UT, WY)
HIS037000		HISTORY / World
HIS037010		HISTORY / Medieval
HIS037020		HISTORY / Renaissance
HIS037030		HISTORY / Modern / General
HIS037040		HISTORY / Modern / 17th Century
HIS037050		HISTORY / Modern / 18th Century
HIS037060		HISTORY / Modern / 19th Century
HIS037070		HISTORY / Modern / 20th Century
HIS037080		HISTORY / Modern / 21st Century
HIS037090		HISTORY / Modern / 16th Century
HIS038000		HISTORY / Americas (North, Central, South, West Indies)
HIS039000		HISTORY / Civilization
HIS040000		HISTORY / Europe / Austria & Hungary
HIS041000		HISTORY / Caribbean & West Indies / General
HIS041010		HISTORY / Caribbean & West Indies / Cuba
HIS042000		HISTORY / Europe / Greece
HIS043000		HISTORY / Holocaust
HIS044000		HISTORY / Europe / Scandinavia
HIS045000		HISTORY / Europe / Spain & Portugal
HIS046000		HISTORY / Polar Regions
HIS047000		HISTORY / Africa / South / Republic of South Africa
HIS048000		HISTORY / Asia / Southeast Asia
HIS049000		HISTORY / Essays
HIS050000		HISTORY / Asia / Central Asia
HIS051000		HISTORY / Expeditions & Discoveries
HIS052000		HISTORY / Historical Geography
HIS053000		HISTORY / Oceania
HIS054000		HISTORY / Social History
HIS055000		HISTORY / Middle East / Turkey & Ottoman Empire

LAN		LANGUAGE ARTS & DISCIPLINES
LAN000000		LANGUAGE ARTS & DISCIPLINES / General
LAN001000		LANGUAGE ARTS & DISCIPLINES / Alphabets & Writing Systems
LAN002000		LANGUAGE ARTS & DISCIPLINES / Authorship
LAN004000		LANGUAGE ARTS & DISCIPLINES / Communication Studies
LAN005000		LANGUAGE ARTS & DISCIPLINES / Composition & Creative Writing
LAN006000		LANGUAGE ARTS & DISCIPLINES / Grammar & Punctuation
LAN007000		LANGUAGE ARTS & DISCIPLINES / Handwriting
LAN008000		LANGUAGE ARTS & DISCIPLINES / Journalism
LAN009000		LANGUAGE ARTS & DISCIPLINES / Linguistics / General
LAN009010		LANGUAGE ARTS & DISCIPLINES / Linguistics / Historical & Comparative
LAN009020		LANGUAGE ARTS & DISCIPLINES / Linguistics / Morphology
LAN009030		LANGUAGE ARTS & DISCIPLINES / Linguistics / Pragmatics
LAN009040		LANGUAGE ARTS & DISCIPLINES / Linguistics / Psycholinguistics
LAN009050		LANGUAGE ARTS & DISCIPLINES / Linguistics / Sociolinguistics
LAN009060		LANGUAGE ARTS & DISCIPLINES / Linguistics / Syntax
LAN010000		LANGUAGE ARTS & DISCIPLINES / Literacy
LAN011000		LANGUAGE ARTS & DISCIPLINES / Linguistics / Phonetics & Phonology
LAN012000		LANGUAGE ARTS & DISCIPLINES / Readers
LAN013000		LANGUAGE ARTS & DISCIPLINES / Reading Skills
LAN014000		LANGUAGE ARTS & DISCIPLINES / Reference
LAN015000		LANGUAGE ARTS & DISCIPLINES / Rhetoric
LAN016000		LANGUAGE ARTS & DISCIPLINES / Linguistics / Semantics
LAN017000		LANGUAGE ARTS & DISCIPLINES / Sign Language
LAN018000		LANGUAGE ARTS & DISCIPLINES / Speech
LAN019000		LANGUAGE ARTS & DISCIPLINES / Spelling
LAN020000		LANGUAGE ARTS & DISCIPLINES / Study & Teaching
LAN021000		LANGUAGE ARTS & DISCIPLINES / Vocabulary
LAN022000		LANGUAGE ARTS & DISCIPLINES / Editing & Proofreading
LAN023000		LANGUAGE ARTS & DISCIPLINES / Translating & Interpreting
LAN024000		LANGUAGE ARTS & DISCIPLINES / Linguistics / Etymology
LAN025000		LANGUAGE ARTS & DISCIPLINES / Library & Information Science / General
LAN025010		LANGUAGE ARTS & DISCIPLINES / Library & Information Science / Administration & Management
LAN025020		LANGUAGE ARTS & DISCIPLINES / Library & Information Science / Archives & Special Libraries
LAN025030		LANGUAGE ARTS & DISCIPLINES / Library & Information Science / Cataloging & Classification
LAN025040		LANGUAGE ARTS & DISCIPLINES / Library & Information Science / Collection Development
LAN025050		LANGUAGE ARTS & DISCIPLINES / Library & Information Science / School Media
LAN026000		LANGUAGE ARTS & DISCIPLINES / Public Speaking
LAN027000		LANGUAGE ARTS & DISCIPLINES / Publishing
LAN028000		LANGUAGE ARTS & DISCIPLINES / Style Manuals

LAW		LAW
LAW000000		LAW / General
LAW001000		LAW / Administrative Law & Regulatory Practice
LAW002000		LAW / Air & Space
LAW003000		LAW / Alternative Dispute Resolution
LAW004000		LAW / Annotations & Citations
LAW005000		LAW / Antitrust
LAW006000		LAW / Arbitration, Negotiation, Mediation
LAW007000		LAW / Banking
LAW008000		LAW / Bankruptcy & Insolvency
LAW009000		LAW / Business & Financial
LAW010000		LAW / Child Advocacy
LAW011000		LAW / Civil Law
LAW012000		LAW / Civil Procedure
LAW013000		LAW / Civil Rights
LAW014000		LAW / Commercial / General
LAW014010		LAW / Commercial / International Trade
LAW015000		LAW / Communications
LAW016000		LAW / Comparative
LAW017000		LAW / Conflict of Laws
LAW018000		LAW / Constitutional
LAW019000		LAW / Construction
LAW020000		LAW / Consumer
LAW021000		LAW / Contracts
LAW022000		LAW / Corporate
LAW023000		LAW / Court Records
LAW024000		LAW / Court Rules
LAW025000		LAW / Courts
LAW026000		LAW / Criminal Law / General
LAW026010		LAW / Criminal Law / Juvenile Offenders
LAW026020		LAW / Criminal Law / Sentencing
LAW027000		LAW / Criminal Procedure
LAW028000		LAW / Customary
LAW029000		LAW / Depositions
LAW030000		LAW / Dictionaries & Terminology
LAW031000		LAW / Disability
LAW032000		LAW / Emigration & Immigration
LAW033000		LAW / Entertainment
LAW034000		LAW / Environmental
LAW035000		LAW / Estates & Trusts
LAW036000		LAW / Ethics & Professional Responsibility
LAW037000		LAW / Evidence
LAW038000		LAW / Family Law / General
LAW038010		LAW / Family Law / Children
LAW038020		LAW / Family Law / Divorce & Separation
LAW038030		LAW / Family Law / Marriage
LAW039000		LAW / Government / Federal
LAW041000		LAW / Forensic Science
LAW043000		LAW / Gender & the Law
LAW044000		LAW / General Practice
LAW046000		LAW / Health
LAW047000		LAW / Housing & Urban Development
LAW049000		LAW / Insurance
LAW050000		LAW / Intellectual Property / General
LAW050010		LAW / Intellectual Property / Copyright
LAW050020		LAW / Intellectual Property / Patent
LAW050030		LAW / Intellectual Property / Trademark
LAW051000		LAW / International
LAW052000		LAW / Jurisprudence
LAW053000		LAW / Jury
LAW054000		LAW / Labor & Employment
LAW055000		LAW / Land Use
LAW056000		LAW / Law Office Management
LAW059000		LAW / Legal Education
LAW060000		LAW / Legal History
LAW061000		LAW / Legal Profession
LAW062000		LAW / Legal Services
LAW063000		LAW / Legal Writing
LAW064000		LAW / Litigation
LAW066000		LAW / Maritime
LAW067000		LAW / Mental Health
LAW068000		LAW / Military
LAW069000		LAW / Natural Law
LAW070000		LAW / Natural Resources
LAW071000		LAW / Paralegals & Paralegalism
LAW074000		LAW / Property
LAW075000		LAW / Public
LAW076000		LAW / Public Contract
LAW077000		LAW / Public Utilities
LAW078000		LAW / Real Estate
LAW079000		LAW / Reference
LAW080000		LAW / Remedies & Damages
LAW081000		LAW / Research
LAW082000		LAW / Right to Die
LAW083000		LAW / Securities
LAW084000		LAW / Sports
LAW086000		LAW / Taxation
LAW087000		LAW / Torts
LAW088000		LAW / Trial Practice
LAW089000		LAW / Government / State, Provincial & Municipal
LAW090000		LAW / Wills
LAW091000		LAW / Witnesses
LAW092000		LAW / Educational Law & Legislation
LAW093000		LAW / Medical Law & Legislation
LAW094000		LAW / Discrimination
LAW095000		LAW / Malpractice
LAW096000		LAW / Media & the Law
LAW097000		LAW / Personal Injury
LAW098000		LAW / Practical Guides
LAW099000		LAW / Science & Technology
LAW100000		LAW / Living Trusts
LAW101000		LAW / Essays
LAW102000		LAW / Agricultural
LAW103000		LAW / Common
LAW104000		LAW / Computer & Internet
LAW106000		LAW / Defamation
LAW107000		LAW / Elder Law
LAW108000		LAW / Election Law
LAW109000		LAW / Government / General
LAW110000		LAW / Indigenous Peoples
LAW111000		LAW / Judicial Power
LAW112000		LAW / Landlord & Tenant
LAW113000		LAW / Liability
LAW114000		LAW / Mergers & Acquisitions
LAW115000		LAW / Pension Law
LAW116000		LAW / Privacy
LAW117000		LAW / Transportation

LIT		LITERARY CRITICISM
LIT000000		LITERARY CRITICISM / General
LIT003000		LITERARY CRITICISM / Feminist
LIT004010		LITERARY CRITICISM / African
LIT004020		LITERARY CRITICISM / American / General
LIT004030		LITERARY CRITICISM / American / Asian American
LIT004040		LITERARY CRITICISM / American / African American
LIT004050		LITERARY CRITICISM / American / Hispanic American
LIT004060		LITERARY CRITICISM / Native American
LIT004070		LITERARY CRITICISM / Australian & Oceanian
LIT004080		LITERARY CRITICISM / Canadian
LIT004100		LITERARY CRITICISM / Caribbean & Latin American
LIT004110		LITERARY CRITICISM / European / Eastern
LIT004120		LITERARY CRITICISM / European / English, Irish, Scottish, Welsh
LIT004130		LITERARY CRITICISM / European / General
LIT004150		LITERARY CRITICISM / European / French
LIT004160		LITERARY CRITICISM / Gay & Lesbian
LIT004170		LITERARY CRITICISM / European / German
LIT004180		LITERARY CRITICISM / Gothic & Romance
LIT004190		LITERARY CRITICISM / Ancient & Classical
LIT004200		LITERARY CRITICISM / European / Italian
LIT004210		LITERARY CRITICISM / Jewish
LIT004220		LITERARY CRITICISM / Middle Eastern
LIT004230		LITERARY CRITICISM / Mystery & Detective
LIT004240		LITERARY CRITICISM / Russian & Former Soviet Union
LIT004250		LITERARY CRITICISM / European / Scandinavian
LIT004260		LITERARY CRITICISM / Science Fiction & Fantasy
LIT004280		LITERARY CRITICISM / European / Spanish & Portuguese
LIT004290		LITERARY CRITICISM / Women Authors
LIT006000		LITERARY CRITICISM / Semiotics & Theory
LIT007000		LITERARY CRITICISM / Books & Reading
LIT008000		LITERARY CRITICISM / Asian / General
LIT008010		LITERARY CRITICISM / Asian / Chinese
LIT008020		LITERARY CRITICISM / Asian / Indic
LIT008030		LITERARY CRITICISM / Asian / Japanese
LIT009000		LITERARY CRITICISM / Children's Literature
LIT011000		LITERARY CRITICISM / Medieval
LIT012000		LITERARY CRITICISM / Reference
LIT013000		LITERARY CRITICISM / Drama
LIT014000		LITERARY CRITICISM / Poetry
LIT015000		LITERARY CRITICISM / Shakespeare
LIT016000		LITERARY CRITICISM / Humor
LIT017000		LITERARY CRITICISM / Comics & Graphic Novels
LIT018000		LITERARY CRITICISM / Short Stories
LIT019000		LITERARY CRITICISM / Renaissance

MAT		MATHEMATICS
MAT000000		MATHEMATICS / General

MED		MEDICAL
MED000000		MEDICAL / General
MED039000		MEDICAL / History
MED044000		MEDICAL / Immunology
MED112000		MEDICAL / Evidence-Based Medicine

NAT		Nature
NAT011000		NATURE / Environmental Conservation & Protection

PER		PERFORMING ARTS
PER000000		PERFORMING ARTS / General
PER001000		PERFORMING ARTS / Acting & Auditioning
PER002000		PERFORMING ARTS / Circus
PER003000		PERFORMING ARTS / Dance / General
PER003010		PERFORMING ARTS / Dance / Classical & Ballet
PER003020		PERFORMING ARTS / Dance / Folk
PER003030		PERFORMING ARTS / Dance / Jazz
PER003040		PERFORMING ARTS / Dance / Modern
PER003050		PERFORMING ARTS / Dance / Notation
PER003060		PERFORMING ARTS / Dance / Popular
PER003070		PERFORMING ARTS / Dance / Reference
PER003080		PERFORMING ARTS / Dance / Tap
PER004000		PERFORMING ARTS / Film & Video / General
PER004010		PERFORMING ARTS / Film & Video / Direction & Production
PER004020		PERFORMING ARTS / Film & Video / Guides & Reviews
PER004030		PERFORMING ARTS / Film & Video / History & Criticism
PER004040		PERFORMING ARTS / Film & Video / Reference
PER004050		PERFORMING ARTS / Film & Video / Screenwriting
PER006000		PERFORMING ARTS / Theater / Miming
PER007000		PERFORMING ARTS / Puppets & Puppetry
PER008000		PERFORMING ARTS / Radio / General
PER008010		PERFORMING ARTS / Radio / History & Criticism
PER008020		PERFORMING ARTS / Radio / Reference
PER009000		PERFORMING ARTS / Reference
PER010000		PERFORMING ARTS / Television / General
PER010010		PERFORMING ARTS / Television / Direction & Production
PER010020		PERFORMING ARTS / Television / Guides & Reviews
PER010030		PERFORMING ARTS / Television / History & Criticism
PER010040		PERFORMING ARTS / Television / Reference
PER010050		PERFORMING ARTS / Television / Screenwriting
PER011000		PERFORMING ARTS / Theater / General
PER011010		PERFORMING ARTS / Theater / Direction & Production
PER011020		PERFORMING ARTS / Theater / History & Criticism
PER011030		PERFORMING ARTS / Theater / Playwriting
PER011040		PERFORMING ARTS / Theater / Stagecraft
PER013000		PERFORMING ARTS / Theater / Broadway & Musical Revue
PER014000		PERFORMING ARTS / Business Aspects
PER015000		PERFORMING ARTS / Comedy
PER016000		PERFORMING ARTS / Screenplays
PER017000		PERFORMING ARTS / Animation
PER018000		PERFORMING ARTS / Individual Director
PER019000		PERFORMING ARTS / Storytelling
PER020000		PERFORMING ARTS / Monologues & Scenes

PHI		PHILOSOPHY
PHI000000		PHILOSOPHY / General
PHI001000		PHILOSOPHY / Aesthetics
PHI002000		PHILOSOPHY / History & Surveys / Ancient & Classical
PHI003000		PHILOSOPHY / Eastern
PHI004000		PHILOSOPHY / Epistemology
PHI005000		PHILOSOPHY / Ethics & Moral Philosophy
PHI006000		PHILOSOPHY / Movements / Existentialism
PHI007000		PHILOSOPHY / Free Will & Determinism
PHI008000		PHILOSOPHY / Good & Evil
PHI009000		PHILOSOPHY / History & Surveys / General
PHI010000		PHILOSOPHY / Movements / Humanism
PHI011000		PHILOSOPHY / Logic
PHI012000		PHILOSOPHY / History & Surveys / Medieval
PHI013000		PHILOSOPHY / Metaphysics
PHI014000		PHILOSOPHY / Methodology
PHI015000		PHILOSOPHY / Mind & Body
PHI016000		PHILOSOPHY / History & Surveys / Modern
PHI018000		PHILOSOPHY / Movements / Phenomenology
PHI019000		PHILOSOPHY / Political
PHI020000		PHILOSOPHY / Movements / Pragmatism
PHI021000		PHILOSOPHY / Reference
PHI022000		PHILOSOPHY / Religious
PHI023000		PHILOSOPHY / Taoist
PHI025000		PHILOSOPHY / Zen
PHI026000		PHILOSOPHY / Criticism
PHI027000		PHILOSOPHY / Movements / Deconstruction
PHI028000		PHILOSOPHY / Buddhist
PHI029000		PHILOSOPHY / Movements / Structuralism
PHI030000		PHILOSOPHY / Movements / Utilitarianism
PHI031000		PHILOSOPHY / Movements / General
PHI032000		PHILOSOPHY / Movements / Rationalism
PHI033000		PHILOSOPHY / Hindu
PHI034000		PHILOSOPHY / Social
PHI035000		PHILOSOPHY / Essays
PHI036000		PHILOSOPHY / Hermeneutics
PHI037000		PHILOSOPHY / History & Surveys / Renaissance
PHI038000		PHILOSOPHY / Language
PHI039000		PHILOSOPHY / Movements / Analytic
PHI040000		PHILOSOPHY / Movements / Critical Theory
PHI041000		PHILOSOPHY / Movements / Empiricism
PHI042000		PHILOSOPHY / Movements / Idealism
PHI043000		PHILOSOPHY / Movements / Post-Structuralism
PHI044000		PHILOSOPHY / Movements / Realism

PHO		PHOTOGRAPHY
PHO023000		PHOTOGRAPHY / Subjects & Themes / General
POE		
POE005020		POETRY / European / English, Irish, Scottish, Welsh
POE021000		POETRY / Gay & Lesbian

POL		POLITICAL SCIENCE
POL000000		POLITICAL SCIENCE / General
POL001000		POLITICAL SCIENCE / International Relations / Arms Control
POL002000		POLITICAL SCIENCE / Public Policy / City Planning & Urban Development
POL003000		POLITICAL SCIENCE / Civics & Citizenship
POL004000		POLITICAL SCIENCE / Civil Rights
POL005000		POLITICAL SCIENCE / Political Ideologies / Communism, Post-Communism & Socialism
POL006000		POLITICAL SCIENCE / American Government / Legislative Branch
POL007000		POLITICAL SCIENCE / Political Ideologies / Democracy
POL008000		POLITICAL SCIENCE / Political Process / Elections
POL009000		POLITICAL SCIENCE / Comparative Politics
POL010000		POLITICAL SCIENCE / History & Theory
POL011000		POLITICAL SCIENCE / International Relations / General
POL011010		POLITICAL SCIENCE / International Relations / Diplomacy
POL011020		POLITICAL SCIENCE / International Relations / Trade & Tariffs
POL012000		POLITICAL SCIENCE / Security (National & International)
POL013000		POLITICAL SCIENCE / Labor & Industrial Relations
POL014000		POLITICAL SCIENCE / Law Enforcement
POL015000		POLITICAL SCIENCE / Political Process / Political Parties
POL016000		POLITICAL SCIENCE / Political Process / General
POL017000		POLITICAL SCIENCE / Public Affairs & Administration
POL018000		POLITICAL SCIENCE / Reference
POL019000		POLITICAL SCIENCE / Public Policy / Social Services & Welfare
POL020000		POLITICAL SCIENCE / American Government / State & Provincial
POL021000		POLITICAL SCIENCE / International Relations / Treaties
POL022000		POLITICAL SCIENCE / Constitutions
POL023000		POLITICAL SCIENCE / Political Economy
POL024000		POLITICAL SCIENCE / Public Policy / Economic Policy
POL025000		POLITICAL SCIENCE / Political Process / Leadership
POL026000		POLITICAL SCIENCE / Public Policy / Regional Planning
POL027000		POLITICAL SCIENCE / Public Policy / Social Security
POL028000		POLITICAL SCIENCE / Public Policy / General
POL029000		POLITICAL SCIENCE / Public Policy / Social Policy
POL030000		POLITICAL SCIENCE / American Government / National
POL031000		POLITICAL SCIENCE / Political Ideologies / Nationalism & Patriotism
POL032000		POLITICAL SCIENCE / Essays
POL033000		POLITICAL SCIENCE / Globalization
POL034000		POLITICAL SCIENCE / Peace
POL035000		POLITICAL SCIENCE / Political Freedom
POL035010		POLITICAL SCIENCE / Human Rights
POL036000		POLITICAL SCIENCE / Intelligence & Espionage
POL037000		POLITICAL SCIENCE / Terrorism
POL038000		POLITICAL SCIENCE / Public Policy / Cultural Policy
POL039000		POLITICAL SCIENCE / Censorship
POL040000		POLITICAL SCIENCE / American Government / General
POL040010		POLITICAL SCIENCE / American Government / Executive Branch
POL040020		POLITICAL SCIENCE / World / General
POL040030		POLITICAL SCIENCE / American Government / Judicial Branch
POL040040		POLITICAL SCIENCE / American Government / Local
POL041000		POLITICAL SCIENCE / NGOs (Non-Governmental Organizations)
POL042000		POLITICAL SCIENCE / Political Ideologies / General
POL042010		POLITICAL SCIENCE / Political Ideologies / Anarchism
POL042020		POLITICAL SCIENCE / Political Ideologies / Conservatism & Liberalism
POL042030		POLITICAL SCIENCE / Political Ideologies / Fascism & Totalitarianism
POL042040		POLITICAL SCIENCE / Political Ideologies / Radicalism
POL043000		POLITICAL SCIENCE / Political Process / Political Advocacy
POL044000		POLITICAL SCIENCE / Public Policy / Environmental Policy
POL045000		POLITICAL SCIENCE / Colonialism & Post-Colonialism
POL046000		POLITICAL SCIENCE / Commentary & Opinion
POL047000		POLITICAL SCIENCE / Imperialism
POL048000		POLITICAL SCIENCE / Intergovernmental Organizations
POL049000		POLITICAL SCIENCE / Propaganda
POL050000		POLITICAL SCIENCE / Public Policy / Communication Policy
POL051000		POLITICAL SCIENCE / Utopias
POL052000		POLITICAL SCIENCE / Women in Politics
POL053000		POLITICAL SCIENCE / World / African
POL054000		POLITICAL SCIENCE / World / Asian
POL055000		POLITICAL SCIENCE / World / Australian & Oceanian
POL056000		POLITICAL SCIENCE / World / Canadian
POL057000		POLITICAL SCIENCE / World / Caribbean & Latin American
POL058000		POLITICAL SCIENCE / World / European
POL059000		POLITICAL SCIENCE / World / Middle Eastern
POL060000		POLITICAL SCIENCE / World / Russian & Former Soviet Union

REF		REFERENCE
REF000000		REFERENCE / General
REF001000		REFERENCE / Almanacs
REF002000		REFERENCE / Atlases & Gazetteers
REF004000		REFERENCE / Bibliographies & Indexes
REF006000		REFERENCE / Catalogs
REF007000		REFERENCE / Curiosities & Wonders
REF008000		REFERENCE / Dictionaries
REF009000		REFERENCE / Directories
REF010000		REFERENCE / Encyclopedias
REF011000		REFERENCE / Etiquette
REF013000		REFERENCE / Genealogy & Heraldry
REF015000		REFERENCE / Personal & Practical Guides
REF018000		REFERENCE / Questions & Answers
REF019000		REFERENCE / Quotations
REF020000		REFERENCE / Research
REF022000		REFERENCE / Thesauri
REF023000		REFERENCE / Trivia
REF024000		REFERENCE / Weddings
REF025000		REFERENCE / Word Lists
REF026000		REFERENCE / Writing Skills
REF027000		REFERENCE / Yearbooks & Annuals
REF028000		REFERENCE / Handbooks & Manuals
REF030000		REFERENCE / Consumer Guides

REL		RELIGION
REL012020		RELIGION / Christian Life / Devotional
REL032010		RELIGION / Hinduism / History
REL033000		RELIGION / History
REL037000		RELIGION / Islam / General
REL049000		RELIGION / Christianity / Orthodox
REL084000		RELIGION / Religion, Politics & State

SCI		SCIENCE
SCI000000		SCIENCE / General
SCI001000		SCIENCE / Acoustics & Sound
SCI003000		SCIENCE / Applied Sciences
SCI004000		SCIENCE / Astronomy
SCI005000		SCIENCE / Physics / Astrophysics
SCI007000		SCIENCE / Life Sciences / Biochemistry
SCI008000		SCIENCE / Life Sciences / Biology
SCI009000		SCIENCE / Life Sciences / Biophysics
SCI010000		SCIENCE / Biotechnology
SCI011000		SCIENCE / Life Sciences / Botany
SCI012000		SCIENCE / Chaotic Behavior in Systems
SCI013000		SCIENCE / Chemistry / General
SCI013010		SCIENCE / Chemistry / Analytic
SCI013020		SCIENCE / Chemistry / Clinical
SCI013030		SCIENCE / Chemistry / Inorganic
SCI013040		SCIENCE / Chemistry / Organic
SCI013050		SCIENCE / Chemistry / Physical & Theoretical
SCI013060		SCIENCE / Chemistry / Industrial & Technical
SCI013070		SCIENCE / Chemistry / Computational & Molecular Modeling
SCI013080		SCIENCE / Chemistry / Environmental
SCI013090		SCIENCE / Chemistry / Toxicology
SCI015000		SCIENCE / Cosmology
SCI016000		SCIENCE / Physics / Crystallography
SCI017000		SCIENCE / Life Sciences / Cell Biology
SCI018000		SCIENCE / Mechanics / Dynamics
SCI019000		SCIENCE / Earth Sciences / General
SCI020000		SCIENCE / Life Sciences / Ecology
SCI021000		SCIENCE / Physics / Electricity
SCI022000		SCIENCE / Physics / Electromagnetism
SCI023000		SCIENCE / Electron Microscopes & Microscopy
SCI024000		SCIENCE / Energy
SCI025000		SCIENCE / Life Sciences / Zoology / Entomology
SCI026000		SCIENCE / Environmental Science
SCI027000		SCIENCE / Life Sciences / Evolution
SCI028000		SCIENCE / Experiments & Projects
SCI029000		SCIENCE / Life Sciences / Genetics & Genomics
SCI030000		SCIENCE / Earth Sciences / Geography
SCI031000		SCIENCE / Earth Sciences / Geology
SCI032000		SCIENCE / Physics / Geophysics
SCI033000		SCIENCE / Gravity
SCI034000		SCIENCE / History
SCI036000		SCIENCE / Life Sciences / Human Anatomy & Physiology
SCI038000		SCIENCE / Physics / Magnetism
SCI039000		SCIENCE / Life Sciences / Marine Biology
SCI040000		SCIENCE / Physics / Mathematical & Computational
SCI041000		SCIENCE / Mechanics / General
SCI042000		SCIENCE / Earth Sciences / Meteorology & Climatology
SCI043000		SCIENCE / Research & Methodology
SCI045000		SCIENCE / Life Sciences / Microbiology
SCI047000		SCIENCE / Microscopes & Microscopy
SCI048000		SCIENCE / Earth Sciences / Mineralogy
SCI049000		SCIENCE / Life Sciences / Molecular Biology
SCI050000		SCIENCE / Nanoscience
SCI051000		SCIENCE / Physics / Nuclear
SCI052000		SCIENCE / Earth Sciences / Oceanography
SCI053000		SCIENCE / Physics / Optics & Light
SCI054000		SCIENCE / Paleontology
SCI055000		SCIENCE / Physics / General
SCI056000		SCIENCE / Life Sciences / Anatomy & Physiology
SCI057000		SCIENCE / Physics / Quantum Theory
SCI058000		SCIENCE / Radiation
SCI059000		SCIENCE / Radiology
SCI060000		SCIENCE / Reference
SCI061000		SCIENCE / Physics / Relativity
SCI063000		SCIENCE / Study & Teaching
SCI064000		SCIENCE / System Theory
SCI065000		SCIENCE / Mechanics / Thermodynamics
SCI066000		SCIENCE / Time
SCI067000		SCIENCE / Waves & Wave Mechanics
SCI068000		SCIENCE / Weights & Measures
SCI070000		SCIENCE / Life Sciences / Zoology / General
SCI070010		SCIENCE / Life Sciences / Zoology / Ichthyology & Herpetology
SCI070020		SCIENCE / Life Sciences / Zoology / Invertebrates
SCI070030		SCIENCE / Life Sciences / Zoology / Mammals
SCI070040		SCIENCE / Life Sciences / Zoology / Ornithology
SCI070050		SCIENCE / Life Sciences / Zoology / Primatology
SCI072000		SCIENCE / Life Sciences / Developmental Biology
SCI073000		SCIENCE / Life Sciences / Horticulture
SCI074000		SCIENCE / Physics / Atomic & Molecular
SCI075000		SCIENCE / Philosophy & Social Aspects
SCI076000		SCIENCE / Scientific Instruments
SCI077000		SCIENCE / Physics / Condensed Matter
SCI078000		SCIENCE / Spectroscopy & Spectrum Analysis
SCI079000		SCIENCE / Mechanics / Statics
SCI080000		SCIENCE / Essays
SCI081000		SCIENCE / Earth Sciences / Hydrology
SCI082000		SCIENCE / Earth Sciences / Seismology & Volcanism
SCI083000		SCIENCE / Earth Sciences / Limnology
SCI084000		SCIENCE / Mechanics / Aerodynamics
SCI085000		SCIENCE / Mechanics / Fluids
SCI086000		SCIENCE / Life Sciences / General
SCI087000		SCIENCE / Life Sciences / Taxonomy
SCI088000		SCIENCE / Life Sciences / Biological Diversity
SCI089000		SCIENCE / Life Sciences / Neuroscience
SCI090000		SCIENCE / Cognitive Science
SCI091000		SCIENCE / Earth Sciences / Sedimentology & Stratigraphy
SCI092000		SCIENCE / Global Warming & Climate Change
SCI093000		SCIENCE / Laboratory Techniques
SCI094000		SCIENCE / Life Sciences / Mycology
SCI095000		SCIENCE / Mechanics / Hydrodynamics
SCI096000		SCIENCE / Mechanics / Solids
SCI097000		SCIENCE / Physics / Polymer
SCI098000		SCIENCE / Space Science

SOC		SOCIAL SCIENCE
SOC000000		SOCIAL SCIENCE / General
SOC001000		SOCIAL SCIENCE / Ethnic Studies / African American Studies
SOC002000		SOCIAL SCIENCE / Anthropology / General
SOC002010		SOCIAL SCIENCE / Anthropology / Cultural
SOC002020		SOCIAL SCIENCE / Anthropology / Physical
SOC003000		SOCIAL SCIENCE / Archaeology
SOC004000		SOCIAL SCIENCE / Criminology
SOC005000		SOCIAL SCIENCE / Customs & Traditions
SOC006000		SOCIAL SCIENCE / Demography
SOC007000		SOCIAL SCIENCE / Emigration & Immigration
SOC008000		SOCIAL SCIENCE / Ethnic Studies / General
SOC010000		SOCIAL SCIENCE / Feminism & Feminist Theory
SOC011000		SOCIAL SCIENCE / Folklore & Mythology
SOC012000		SOCIAL SCIENCE / Gay Studies
SOC013000		SOCIAL SCIENCE / Gerontology
SOC014000		SOCIAL SCIENCE / Holidays (non-religious)
SOC015000		SOCIAL SCIENCE / Human Geography
SOC016000		SOCIAL SCIENCE / Human Services
SOC017000		SOCIAL SCIENCE / Lesbian Studies
SOC018000		SOCIAL SCIENCE / Men's Studies
SOC019000		SOCIAL SCIENCE / Methodology
SOC020000		SOCIAL SCIENCE / Minority Studies
SOC021000		SOCIAL SCIENCE / Ethnic Studies / Native American Studies
SOC022000		SOCIAL SCIENCE / Popular Culture
SOC023000		SOCIAL SCIENCE / Reference
SOC024000		SOCIAL SCIENCE / Research
SOC025000		SOCIAL SCIENCE / Social Work
SOC026000		SOCIAL SCIENCE / Sociology / General
SOC026010		SOCIAL SCIENCE / Sociology / Marriage & Family
SOC026020		SOCIAL SCIENCE / Sociology / Rural
SOC026030		SOCIAL SCIENCE / Sociology / Urban
SOC027000		SOCIAL SCIENCE / Statistics
SOC028000		SOCIAL SCIENCE / Women's Studies
SOC029000		SOCIAL SCIENCE / People with Disabilities
SOC030000		SOCIAL SCIENCE / Penology
SOC031000		SOCIAL SCIENCE / Discrimination & Race Relations
SOC032000		SOCIAL SCIENCE / Gender Studies
SOC033000		SOCIAL SCIENCE / Philanthropy & Charity
SOC034000		SOCIAL SCIENCE / Pornography
SOC035000		SOCIAL SCIENCE / Volunteer Work
SOC036000		SOCIAL SCIENCE / Death & Dying
SOC037000		SOCIAL SCIENCE / Future Studies
SOC038000		SOCIAL SCIENCE / Freemasonry & Secret Societies
SOC039000		SOCIAL SCIENCE / Sociology of Religion
SOC040000		SOCIAL SCIENCE / Disasters & Disaster Relief
SOC041000		SOCIAL SCIENCE / Essays
SOC042000		SOCIAL SCIENCE / Developing & Emerging Countries
SOC043000		SOCIAL SCIENCE / Ethnic Studies / Asian American Studies
SOC044000		SOCIAL SCIENCE / Ethnic Studies / Hispanic American Studies
SOC045000		SOCIAL SCIENCE / Poverty & Homelessness
SOC046000		SOCIAL SCIENCE / Abortion & Birth Control
SOC047000		SOCIAL SCIENCE / Children's Studies
SOC048000		SOCIAL SCIENCE / Islamic Studies
SOC049000		SOCIAL SCIENCE / Jewish Studies
SOC050000		SOCIAL SCIENCE / Social Classes
SOC051000		SOCIAL SCIENCE / Violence in Society
SOC052000		SOCIAL SCIENCE / Media Studies
SOC053000		SOCIAL SCIENCE / Regional Studies
SOC054000		SOCIAL SCIENCE / Slavery
SOC055000		SOCIAL SCIENCE / Agriculture & Food
SOC056000		SOCIAL SCIENCE / Black Studies (Global)
SOC057000		SOCIAL SCIENCE / Disease & Health Issues
SOC058000		SOCIAL SCIENCE / Conspiracy Theories
SOC059000		SOCIAL SCIENCE / Prostitution & Sex Trade
SOC060000		SOCIAL SCIENCE / Sexual Abuse & Harassment

SPO		SPORTS & RECREATION
SPO066000		SPORTS & RECREATION / Sociology of Sports


* ISI : xpath : ./mods:subject[@authority="isi"]/mods:topic
**Attention : la saisie des entrées de cet index est réservée à l'équipe d'OpenEdition**
(Ne peut contenir que les éléments ISI retenus par OpenEdition)

* Openedition : xpath : ./mods:subject[@authority="openedition"]/mods:topic
**Attention : la saisie des entrées de cet index est réservée à l'équipe d'OpenEdition**
(Ne peut contenir que les codes OpenEdition définis par OpenEdition)






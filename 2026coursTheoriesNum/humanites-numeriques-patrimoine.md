<style display="none">
.flex-1 {
  flex: 1;
}
.flex-1-5 {
  flex: 1.5;
}
#ouvroir {
  position: relative;
  right: 10%;
}
#cieco {
  max-width: 50%;
  position: relative;
	left: 5%;
}
#udem {
  margin-top: 0;
  postion: relative;
  bottom: 15%;
}
.reveal h3 {
  margin-top: 1em;  
  }


.reveal .logos {
  margin-top: 2em;
}
</style>


# Humanités numériques et patrimoine culturel : enjeux et perspectives


/** Notes **/

Je vous propose une introduction aux enjeux et aux perspectives des humanités numériques en patrimoine. Mon approche est surtout muséale, mais bien des points valent pour les autres types de patrimoines, et j'ai intégré des exemples de plusieurs domaines des GLAM+. Je ne présenterai pas toutes les applications d'humanités numériques du domaine : je vous introduirai quelques notions et quelques projets auxquels je suis attachée.

plan

ajouter https://bso.swissartresearch.net/resource/Default:Start
iiif
https://bso.swissartresearch.net/resource/?view=page&uri=https%3A%2F%2Fresource.swissartresearch.net%2Fartwork%2Fnb-480605

===vvvvvv===

### Généalogie de l'informatique et le patrimoine

<img src="../img/image1.png" style="height: 300px; width: auto;">

"Computers and their potential applications in museums : a conference sponsored by the Metropolitan Museum of Art, April 15, 16, 17, 1968." New-York : Arno Press. 

/** Notes **/

Concernant la généalogie de l'informatique et du patrimoine, l'informatique au musée ne date pas d'hier. Dès la fin des années 1960, à peine quinze ans après l'apparition de l'ordinateur commercial, des professionnels des musées se réunissent au Met pour réfléchir aux « applications potentielles » de ces machines : catalogage, inventaire, recherche documentaire et publient ces actes. 

===vvvvvv===

<!-- .slide: class="compact" -->

<div class="flex">
  <div class="flex-1">
    <figure>
      <img data-src="../img/image2.png" style="height: 500px; width: auto;">
      <figcaption>« Census. Computerization in the history of art. » In Scuola Normale Superiore, Pisa, 24 au 27 septembre 1984. Laura Corti, éd. Pise / Los Angeles : Scuola normale superiore / The J. Paul Getty Trust, September 1984. 
      Site web : https://www.census.de/it/exhibition/</p>
      </figcaption>
      <figcaption>
        Jacques Thuillier, « Éditorial », dans H.A.M.I. Histoire de l'art et moyens informatiques, 34 (15 août 1989), p. 1-4, INHA, Archives 51/148. Cliché INHA
      </figcaption>
    </figure>
  </div>
</div>





/** Notes **/

Second exemple, en histoire de l'art cette fois. Le Census of Antique Works of Art and Architecture Known to the Renaissance est lancé en 1946 par des historiens de l'art qui souhaitaient recenser les œuvres antiques connues des artistes de la Renaissance. Au début des années 1980, avec la Bibliotheca Hertziana, le Warburg Institute et le soutien de l'Art History Information Program du Getty, le projet passe des fiches cartonnées à une base de données informatisée. Ils ont fait un site web pour les 75 ans du projet (https://www.census.de/it/exhibition/)
Édité par Laura Corti, ce volume de travail documente précisément l'état de l'art, les modèles de données et la méthodologie technique employés pour numériser ces milliers d'œuvres et de connexions iconographiques.

À droite, Jacques Thuillier (1928-2011), historien de l'art français, plaide dès les années 1970 pour la constitution de banques de données en histoire de l'art. Sa revue H.A.M.I. (1983-1996) sert de réseau d'échange aux chercheurs francophones. Dans cet éditorial de 1989, il analyse les possibilités de partage des savoirs, mais aussi les résistances institutionnelles : crainte de perdre le contrôle des données, hiérarchies académiques, coûts. [Les mêmes questions reviennent aujourd'hui pour l'IA]

===vvvvvv===

<img src="../img/image4.png" style="height: 600px; width: auto;">  

AHWA-AWHA (1997-2003) https://unites.uqam.ca/AHWA

/** Notes **/

AHWA, l'Art History Webmasters Association (1997-2003), l'un des premiers réseaux de recherche en histoire de l'art assistée par ordinateur. Son ancrage est québécois, puisque la revue était hébergée à l'UQAM. 

===vvvvvv===

#### Six décennies d'informatique muséale

- **1970** premiers développements de l'informatique muséale
- **1980** généralisation avec la micro-informatique
- **1990** société de l'information et standardisation
- **2000** numérisation de masse et diffusion sur le web
- **2010** ouverture, interfaces généreuses, participation, biais
- **2020** intelligence artificielle

/** Notes **/

Cette frise résume les grandes tendances des dernières décennies de l'informatique muséal pour vous donner une idée. 

- **1970, premiers développements.** Les musées doivent démontrer leur responsabilité envers leurs collections (*accountability*) : on voit apparaître des services d'audit et les premiers systèmes informatiques dans les universités et les collectivités. Au Royaume-Uni, la Museum Documentation Association (MDA, 1977) produit des standards, des manuels, des systèmes de catalogage sur fiches. La priorité va à l'inventaire, au contrôle et à la responsabilité, et les premiers spécialistes de l'information arrivent dans les musées.
- **1980, micro-informatique.** L'informatique se généralise, souvent par des systèmes conçus en interne, et les rôles se spécialisent. La première conférence sur la gestion des collections dans les musées a lieu en 1987.
- **1990, société de l'information et standardisation.** travaux sur la terminologie et les normes, création du consortium Consortium for Computer Interchange of Museum Information (CIMI), une initiative pour les IT de musées, initiatives européennes (EMII), convergence entre musées, bibliothèques et archives (GLAM). Les plus grands musées se dotent de départements de documentation, et SPECTRUM est très largement adopté au Royaume-Uni.
- **2000, numérisation de masse et diffusion web.** Les politiques gouvernementales visent l'accès et les attentes du public augmentent. On passe d'une logique d'inventaire à une logique d'information, avec des systèmes actifs tournés vers l'accès et des collaborations avec le monde académique.
- **2010, ouverture et participation.** Les musées adoptent des politiques d'Open Access et d'Open Data : Rijksstudio (2012-2013, 125 000 images, puis près de 200 000), programme Open Access du Met (2017, 375 000 images en CC0), Louvre (480 000 notices, réserves comprises). Les visiteurs participent à l'enrichissement des données (étiquetage, transcription, annotation : Zooniverse, Wikimedia Commons, *Tag! You're It* du Brooklyn Museum). Les enjeux deviennent les licences des reproductions numériques. Engagement reflexion sur les biais coloniaux des catalogues (*Words Matter*) et les restitutions numériques (Benin Dialogue Group).
- **2020, IA, personnalisation et pérennité.** Nous sommes en plein dedans mais le grand sujet est l'IA qui entre notament dans les catalogues et dans la médiation. L'unesco vient de sortir un rapport sur les usages en musée. 

===vvvvvv===

### Le numérique : copie ou réécriture ?

* Cameron, Fiona, et Sarah Kenderdine, dir. 2010. Theorizing Digital Cultural Heritage : A Critical Discourse. MIT Press.
* Drucker, Johanna. 2013. « Is There a “Digital” Art History? » Visual Resources 29 (1‑2): 5‑13. https://doi.org/10.1080/01973762.2013.761106.
* Bishop, Claire. 2018. « Against Digital Art History ». International Journal for Digital Art History, no 3 (juillet). https://doi.org/10.11588/dah.2018.3.49915.
* Impett, Leonardo, et Fabian Offert. 2022. « There Is a Digital Art History ». *Visual Resources* 38 (2) : 186-209. https://doi.org/10.1080/01973762.2024.2362466.

/** Notes **/

Quand on photographie un tableau, on ne produit pas « le tableau en ligne ». On produit un objet nouveau, avec sa propre échelle, son propre cadrage, ses propres métadonnées et ses propres conditions d'accès. Le numérique reconfigure l'objet patrimonial (ce qu'on en voit, la manière dont on le décrit, les personnes qui y accèdent) au lieu de simplement le reproduire.

Cameron et Kenderdine (2010) proposent une approche critique du patrimoine numérique et théorisent cette reconfiguration : comment les environnements numériques transforment l'objet, le visiteur et l'institution. 

En 2013, Johanna Drucker distinguait déjà une histoire de l'art « numérisée » d'une histoire de l'art « numérique », et constatait qu'aucune percée de recherche ne montrait encore que les méthodes numériques changent notre compréhension des objets.

En 2018, Claire Bishop publie « Against Digital Art History ». Son argument est volontairement provocateur : l'histoire de l'art numérique a beaucoup investi dans la numérisation des images et dans les outils d'analyse visuelle, mais très peu dans l'interprétation. Bishop nous invite à ne pas confondre la quantité de données numérisées avec la qualité de l'analyse historique.

Le numérique est un moyen, pas une fin.

Leonardo Impett et Fabian Offert reprennent sa question dans « There Is a Digital Art History ». Leur thèse est qu'une histoire de l'art numérique, au sens de Drucker, est bel et bien à l'horizon, grâce aux grands modèles de vision, mais pas de la manière attendue.

Ces modèles ont « vu » de vastes pans de la culture visuelle en ligne, qui privilégie un canon visuel exclusif, et ils renforcent ce canon par leur usage généralisé. La contribution de l'histoire de l'art numérique aujourd'hui est donc moins d'employer l'IA pour étudier les œuvres que d'étudier l'IA elle-même comme culture visuelle : comprendre, exposer et critiquer son idéologie visuelle. Là où Bishop s'inquiète de voir l'outil primer sur l'interprétation, Impett et Offert déplacent la question : l'outil devient lui-même un objet d'interprétation.

===vvvvvv===

### Patrimoine, patrimonialisation

- Le patrimoine n'est pas donné : il est constitué
- Patrimonialiser, c'est choisir ce qui mérite d'être conservé, décrit et transmis
- Qui choisit ? Selon quels critères ? Avec quelles absences ?

/** Notes **/

Rien n'est patrimoine « en soi ». Le patrimoine résulte d'un processus social et institutionnel, que l'on nomme la patrimonialisation : une société, à un moment donné, décide de ce qui mérite d'être conservé, décrit et transmis.

Ce point de départ constructiviste prépare la lecture critique du numérique que je vous proposerai. Numériser, c'est opérer une sélection supplémentaire, avec ses critères et ses angles morts. Je vous invite toujours à vous demander qui choisit, selon quels critères, et avec quelles absences ?

===vvvvvv===

### Qui conserve le patrimoine ? Les GLAM

**GLAM** : _Galleries, Libraries, Archives, Museums_  
**+** : universités, collections publiques et privées, centres d'art...

- Galeries et musées : des objets, des œuvres
- Bibliothèques : des documents publiés
- Archives : des fonds, des documents produits par des personnes ou des organisations
- Ce qui les rapproche : décrire, conserver, donner accès

/** Notes **/

La patrimonialisation s'opère par des institutions. Le sigle GLAM désigne les galeries, les bibliothèques, les archives et les musées, et le « + » signale que le périmètre s'élargit à d'autres institutions de mémoire (universités, collections publiques et privées, centres d'art).

Ces institutions n'ont pas les mêmes objets ni les mêmes traditions de description : le musée décrit des objets, la bibliothèque des documents publiés, les archives des fonds. Mais elles partagent trois fonctions, décrire, conserver et donner accès, et c'est pourquoi le numérique les a rapprochées depuis les années 1990 (convergence évoquée dans la frise).

Je reviendrai sur chacune dans la dernière partie, avec des exemples. D'ici là, retenez que quand je parle de « collections » ou de « catalogues », ce sont ces institutions qui les produisent, avec leurs choix.

On distingue maintenant différents types de patrimoines.

===vvvvvv===

### Patrimoine matériel

![Une image contenant texte, capture d'écran, art Description générée automatiquement](../img/image54.png) Closer to Van Eyck, The Ghent Altarpiece Restored http://closertovaneyck.kikirpa.be

/** Notes **/

Le premier type est le plus intuitif : le patrimoine matériel, soit les objets, les œuvres, les bâtiments, les sites archéologiques et les paysages.

Prenons l'exemple de Closer to Van Eyck, où le retable de Gand est documenté à très haute résolution avant, pendant et après sa restauration. Ce projet donne accès à la numérisation haute résolution, imagerie scientifique (infrarouge, radiographie, reflectance transformation imaging), photogrammétrie, modèles 3D. On peut zoomer jusqu'aux craquelures, observer le dessin sous-jacent et suivre les campagnes de restauration. C'est à la fois un instrument de recherche et un outil de médiation remarquable.

Demandons-nous toutefois ce que fait cette reproduction. Elle donne accès aux personnes qui ne peuvent se rendre à Gand et permet l'étude, puisqu'elle rend visible ce que l'œil nu ne voit pas. Mais elle perd la matérialité et l'échelle : la dimension physique de l'objet, sa présence, son environnement, la manière dont il s'impose au corps du visiteur. Sur écran, le retable mesure une trentaine de centimètres; en réalité, plus de trois mètres. L'expérience n'est pas la même, mais ne s'annulent pas cependant.

===vvvvvv===
<!-- .slide:
data-background-iframe="http://closertovaneyck.kikirpa.be" data-background-interactive class="stack"
-->
===vvvvvv===

### Patrimoine immatériel

<img src="../img/unesco.png" style="height: 300px; width: auto;"> 
<img src="../img/unesco9.png" style="height: 300px; width: auto;"> 

https://ich.unesco.org/dive/constellation/?language=en

/** Notes **/

Le deuxième type est le patrimoine immatériel : pratiques, savoir-faire, traditions orales, rituels, musiques, langues. La Convention de l'UNESCO date de 2003, comme la Charte sur le patrimoine numérique. Ces deux textes forment des concepts jumeaux : la sauvegarde d'un côté, la conservation numérique de l'autre.

La difficulté change ici de nature. Le patrimoine immatériel est vivant : il n'existe que dans l'exécution, la transmission et la répétition. Enregistrer une performance la fige, filmer un rituel l'isole de son contexte, transcrire une tradition orale la sépare de sa voix. La documentation numérique produit des traces, mais la trace n'est pas la pratique. Les projets vont donc chercher des solutions pour faire vivre ces archives. 

Pour illustrer la visualisation de données dans ce champ, je propose la visualisation « constellation » du site de l'UNESCO, qui propose une navigation visuelle dans les éléments inscrits au patrimoine immateriel. Mais aussi le projet Palestine Open Maps, une carte produite hors institution. L'une est un inventaire institutionnel, l'autre une cartographie communautaire.

===vvvvvv===
<!-- .slide:
data-background-iframe="https://ich.unesco.org/dive/constellation/?language=en" data-background-interactive class="stack"
-->
===vvvvvv===

### Patrimoine documentaire et archivistique

![Une image contenant texte, Appareils électroniques, capture d'écran, Site web Description générée automatiquement](../img/image65.png) Vincent van Gogh, The Letters, 2009 http://www.vangoghletters.org

/** Notes **/

Le troisième type est le patrimoine documentaire et archivistique : archives, manuscrits, correspondances, sources primaires. C'est le terrain le plus ancien des humanités numériques, puisque la numérisation documentaire a précédé la modélisation des œuvres.

L'exemple canonique est l'édition savante en ligne. Van Gogh, The Letters, mis en ligne en 2009 par le Van Gogh Museum, présente la correspondance complète du peintre : chaque lettre dans sa langue originale, avec sa transcription, sa traduction, sa reproduction, ses annotations et des liens entre lettres, œuvres et personnes. On peut, par exemple, reconstituer la bibliothèque de Vincent ou consulter l'esquisse qu'il dessine en marge d'une lettre.

Cet exemple montre que le numérique transforme les méthodes de recherche, et pas seulement l'accès. Les éditions numériques de sources enrichies lient le texte, l'image et l'annotation. L'appareil savant (notes, index, concordances) devient une infrastructure interrogeable. La note de bas de page n'est plus à sens unique : c'est un lien qui se parcourt dans les deux directions, et à grande échelle.

===vvvvvv===
<!-- .slide:
data-background-iframe="http://www.vangoghletters.org" data-background-interactive class="stack"
-->
===vvvvvv===

### Patrimoine numérique natif

![Une image contenant texte, ordinateur, fournitures de bureau, intérieur Description générée automatiquement](../img/image10.png) Guez, Emmanuel. 2019. « La conservation-restauration des arts numériques en résumé(s) ».

/** Notes **/

Le quatrième type est le patrimoine numérique natif, différent du patrimoine numérisé : art numérique, œuvres variables, installations interactives, jeux vidéo, sites web, logiciels. 

Ce patrimoine n'a plus de support stable. Une installation vidéo existe par des composants matériels et logiciels qui deviennent obsolètes : un projecteur abandonné par son fabricant, un codec disparu, un système d'exploitation qui n'est plus maintenu. Une œuvre en ligne dépend du serveur qui l'héberge.

Les théoriciens de la conservation, comme Emmanuel Guez ici, ou le travail du ZKM à Karlsruhe sur la restauration de l'art électronique et numérique, en tirent une conséquence essentielle : conserver, c'est documenter les conditions d'existence de l'œuvre autant que l'objet lui-même. Que faut-il conserver : le code, la machine, le comportement, l'expérience ? Pour une œuvre variable, il faut documenter les versions, les paramètres et l'intention. Ce que le patrimoine matériel résout par l'objet, le patrimoine numérique natif doit le résoudre par la description.

Un réflexe à garder pour votre propre recherche : vos matériaux numériques (données, scripts, sites) sont déjà du patrimoine numérique natif, et il est fragile.

Cf. Guez 2019, et le travail du ZKM (https://zkm.de/en/restoration-of-electronic-and-digital-art).

===vvvvvv===

#### Patrimoines communautaires et autochtones

Srinivasan, Becvar, Boast et Enote. 2010. « Diverse Knowledges and Contact Zones within the Digital Museum ». *Science, Technology, & Human Values* 35 (5).

Coalition for Canadian Digital Heritage Principles (CCDH). 2024.

TK Labels

The Great Lakes Research Alliance for the Study of Aboriginal Arts & Cultures (GRASAC) https://grasac.artsci.utoronto.ca/

/** Notes **/

Le cinquième type est sans doute le plus sensible : les patrimoines communautaires et autochtones, c'est-à-dire les savoirs situés, les droits des communautés et la gouvernance des données.

Le numérique peut reproduire des rapports de pouvoir coloniaux ou, au contraire, redistribuer l'autorité de description. Il les reproduit lorsqu'une institution numérise des collections constituées à l'époque coloniale et publie ses propres descriptions sans consultation, prolongeant ainsi l'acte d'appropriation initial. Il les redistribue lorsque la communauté reprend la main sur le catalogage, sur les conditions d'accès et sur la description.

L'article de Srinivasan, Becvar, Boast et Enote (2010) documente une collaboration avec la communauté zuni et montre qu'un objet n'a pas une mais plusieurs ontologies : ce qu'il est pour le musée n'est pas ce qu'il est pour la communauté. La « zone de contact » du musée numérique est alors un lieu où ces savoirs peuvent coexister plutôt que de s'écraser mutuellement.

Au Canada, la question est d'actualité, notamment avec les principes de la Coalition for Canadian Digital Heritage (2024). La dimension autochtone est incontournable. La Déclaration des Nations Unies sur les droits des peuples autochtones exige un consentement préalable, donné librement et en connaissance de cause, pour l'accès et la réutilisation. Les principes de gouvernance des données autochtones (CARE, PCAP®) redéfinissent ce que signifie une « collection ouverte ».

les étiquettes de savoirs traditionnels (TK Labels) 

GRASAC

Site Passamaquoddy
===vvvvvv===
<!-- .slide:
data-background-iframe="https://passamaquoddypeople.com/passamaquoddy-traditional-knowledge-labels
" data-background-interactive class="stack"
-->
===vvvvvv===

#### Applications des humanités numériques

- **Numériser et documenter** : imagerie scientifique (multispectrale, rayons X), modélisation 3D, reconnaissance de texte (OCR, HTR)
- **Décrire et structurer** : éditions numériques savantes, bases de données reliées, ontologies, Linked Open Data
- **Analyser** : analyse d'images, réseaux et prosopographie, SIG historiques, fouille de textes
- **Donner accès, médiatiser, faire participer** : visualisation, expositions virtuelles, interfaces conversationnelles, crowdsourcing
- **Conserver et pérenniser** : formats d'archivage, émulation, archives du web, documentation des œuvres numériques natives

/** Notes **/

Avant de cadrer la notion, un panorama de ce que font concrètement les humanités numériques en histoire de l'art, en muséologie et dans les institutions de mémoire. Je les regroupe en cinq grandes familles d'usages. Ce sont des repères, un même projet relève souvent de plusieurs familles.

**Numériser et documenter.** L'imagerie scientifique (multispectrale, rayons X, infrarouge) permet d'analyser les pigments et de voir sous la couche picturale. La modélisation 3D sert à documenter des objets et à reconstituer des sites disparus. La reconnaissance de texte imprimé (OCR) et manuscrit (HTR, par exemple avec Transkribus) permet de transcrire et d'indexer de vastes corpus. Exemples vus plus tard : Closer to Van Eyck, Notre-Dame, Venice Time Machine.

**Décrire et structurer.** Il s'agit de transformer sources et collections en données puis de les structurer : éditions critiques enrichies (correspondances, carnets de dessins) avec annotations liées, bases de données reliées par des ontologies comme le CIDOC CRM, web sémantique et Linked Open Data (Schema.org, Europeana Data Model, Wikidata). On y range aussi l'enrichissement automatique des métadonnées. Exemples : Van Gogh, The Letters, PENSE, data.bnf.fr.

**Analyser.** Le calcul permet de traiter des corpus trop vastes pour une lecture individuelle. Pour les images : détection de styles, attribution automatique, reconnaissance de motifs iconographiques à grande échelle. Pour les personnes : modélisation des réseaux d'artistes, de collectionneurs et de marchands (prosopographie), afin de reconstituer des cercles de sociabilité. Pour l'espace : on va faire de la cartographie numérique pour géolocaliser des ateliers, parcours d'artistes, corpus d'oeuvres. Pour les textes : fouille de textes, détection d'entités nommées. Les musées analysent aussi les flux de visiteurs, les historiens retrace le chemin du regard sur une oeuvre. Exemples : Mapping Art Markets, Newspaper Navigator. 

**Donner accès, médiatiser, faire participer.** Cartographies dynamiques, frises interactives, graphes de provenance, expositions virtuelles et visites immersives. Côté publics : parcours personnalisés, contenus adaptatifs, gamification, interfaces conversationnelles pour l'accessibilité. Côté participation il y a de nombreuse initiative de crowdsourcing pour étiqueter, transcrire ou géolocaliser (Zooniverse). Exemples : Cleveland, MNBAQ, Cooper Hewitt, BAnQ.

**Conserver et pérenniser.** Formats d'archivage à long terme, émulation logicielle, dépôt légal du web, documentation des conditions d'existence des œuvres numériques natives, archives communautaires. Les questions y sont la pérennité, mais aussi l'autorité de description : qui garde la main ? Exemples : Digital Benin, archives communautaires.

===vvvvvv===

## Enjeux

/** Notes **/

Ces projets présentent des enjeux, je vous propose d'en lister quelques uns pour vous donner des pistes de reflexions si vous êtes amenés à utiliser des outils numériques dans votre recherche. 

===vvvvvv===

## Enjeu 1 : pérennité

- Obsolescence des formats, des logiciels, des matériels
- Coût du stockage et de la maintenance
- Un fichier n'est pas une conservation

/** Notes **/

Premier enjeu : la pérennité. Le constat est sévère : le numérique est le support le plus fragile que l'on ait inventé. Une tablette mésopotamienne vieille de quatre mille ans se lit encore. Une disquette de 1991 se lit difficilement. Un fichier dans un format propriétaire abandonné ne se lit peut-être plus du tout.

On distingue trois familles d'obsolescence : celle des formats (un fichier devient illisible lorsqu'aucun logiciel ne le comprend), celle des logiciels (l'environnement d'exécution disparaît) et celle des matériels (plus rien ne permet de lire le support physique).

La seconde dimension est le coût. Stocker coûte peu, maintenir coûte cher. Migrer les formats, répliquer les copies, contrôler l'intégrité des fichiers et refondre les interfaces représentent un travail humain continu, et non une dépense unique. La numérisation 3D en est un bon exemple : coût de capture élevé, volumes massifs, obsolescence des formats presque assurée, chaîne de traitement à refaire tous les cinq à dix ans.

La conservation est un processus, pas un état. Une institution qui numérise sans plan de pérennité se contente de créer un problème futur.

===vvvvvv===

## Enjeu 2 : droits et ouverture

- Domaine public, licences (CC0), Open Access
- Ouvrir : pour qui, à quelles conditions, avec quels effets ?
- Réutilisation et IA générative

/** Notes **/

Deuxième enjeu : les droits et l'ouverture. Depuis les années 2010, un mouvement puissant encourage les institutions culturelles à ouvrir leurs collections : le Rijksmuseum, le Met avec son Open Access en 2017, le Smithsonian en 2020, et, pour les images du domaine public, les licences CC0 par lesquelles on renonce à l'ensemble des droits.

L'ouverture transforme la relation au public. Les collections ne sont plus seulement visitables, elles deviennent réutilisables par Wikipédia, par la recherche, par les artistes, par les entreprises et par les moteurs de recherche d'images. Les musées qui ont ouvert constatent souvent un effet de retour : trafic, visibilité, nouvelles collaborations.

Il faut cependant lire l'ouverture avec les lunettes critiques de la première partie. Ouvrir ne règle ni la qualité des descriptions ni les droits des communautés. Une collection ouverte avec des métadonnées médiocres, coloniales ou lacunaires propage ces défauts à grande échelle. Pourtant ces métadonnées ne doivent pas non plus être cachées, mais leur problématique doivent être adressée et réparée. 

Une référence utile : Hamilton et Saunderson, *Open Licensing for Cultural Heritage* (2017), un guide pragmatique sur les licences adaptées aux collections.

===vvvvvv===

## Enjeu 3 : éthique, restitution, savoirs situés

![Une image contenant texte, ordinateur, fournitures de bureau, intérieur Description générée automatiquement](../img/rrn.png)

RRN : Reciprocal Research Network, Musée anthropologique UBC https://rrncommunity.org

/** Notes **/

Troisième enjeu : l'éthique, la restitution et les savoirs situés. Dans la meme vague que GRASAC, le Reciprocal Research Network (RRN), a été développé à partir du Musée d'anthropologie de l'Université de la Colombie-Britannique.

Son principe est celui d'un portail qui rassemble en ligne des œuvres autochtones dispersées dans des institutions du monde entier. Un objet peut être conservé physiquement à Berlin ou à New York et documenté à Vancouver, dans une fiche partagée. La communauté source, les institutions et les chercheurs collaborent autour de la description.

Le RRN montre le numérique comme outil de reconstitution d'un ensemble dispersé, dispersion qui est souvent le produit de la colonisation. Une communauté séparée de ses objets peut retrouver un accès documentaire à l'ensemble de son patrimoine, où qu'il soit conservé.

Le point critique est que cela laisse ouvertes les questions de la restitution physique et de l'autorité de description. Un objet en ligne n'est pas un objet restitué. Le numérique peut adoucir, différer ou accélérer les négociations de restitution, mais il ne les remplace jamais. L'autorité de description reste elle aussi à négocier : qui rédige la fiche, qui la valide, qui peut la corriger ?

Je reprends ici la distinction posée en première partie : reconfigurer n'est pas restaurer. Le numérique déplace les rapports de force, et il nous revient de décider dans quel sens.

Il est important de s'interesser à la notion de Digital Labor articulée dès le début des années 2010, ce travail invisible, mais qui se manifeste au travers de nos traces numériques. Son émergence formule une critique de la patrimonialisation des contenus générés par les utilisateurs, de l’embrigadement marchand de l’effervescence des commons qui finit par nourrir les profits des industriels. 

===vvvvvv===

## Enjeu 4 : infrastructures et datafication

- Les données patrimoniales sont produites, stockées et partagées par des infrastructures
- Ces infrastructures ne sont pas neutres : elles formatent ce qu'on peut dire

Belteki, Rees et Sichani. 2025. « Datafication and cultural heritage collections data infrastructures ». *Journal of Open Humanities Data*.

/** Notes **/

Quatrième enjeu : les infrastructures et la datafication. Derrière chaque « collection en ligne », il y a une chaîne : un système de gestion, des serveurs, des formats d'échange, des portails. Ce sont ces infrastructures qui produisent, stockent et partagent les données patrimoniales, et elles ne sont pas neutres.

Belteki, Rees et Sichani (2025) le montrent bien : les infrastructures de données patrimoniales formatent ce qu'on peut dire. Le catalogue, la base de données et le portail relèvent de choix de modélisation, et non d'évidences techniques. Un champ « culture » plutôt qu'un champ « nation », un champ unique pour le « créateur » plutôt que des rôles multiples, la présence ou l'absence d'un champ pour les communautés sources : chaque décision de schéma est une décision épistémologique.

La formule à retenir : ce qui n'a pas de champ n'a pas de place. Si votre base ne prévoit pas de champ pour une information, celle-ci n'existera pas dans le système. Elle disparaîtra du portail, de la recherche, de l'agrégateur national, puis des modèles entraînés sur ces données.

Turner (2016), sur l'informatisation des catalogues du Smithsonian, en offre une illustration historique : les contraintes techniques des années 1960 et 1970 ont durablement façonné ce que le musée peut dire de ses objets aujourd'hui.

L'infrastruture pose aussi la question de l'écologie et la matérialité du numérique. Stockage, calcul, IA : il est important de se questionner sur le coût énergétique et matériel de son projet.

===vvvvvv===

## Enjeu 5 : modélisation et interopérabilité

- Décrire pour que d'autres systèmes puissent comprendre
- Ontologies : CIDOC CRM (ISO 21127), vocabulaires contrôlés
- Standard d'images : IIIF

Doerr, Martin. 2009. « Ontologies for Cultural Heritage ». Bruseker, Carboni et Guillem. 2017. « Cultural Heritage Data Management : The Role of Formal Ontology and CIDOC CRM ».

/** Notes **/

Cinquième enjeu, le plus technique, que j'essaierai de rendre concret : la modélisation et l'interopérabilité.

Interopérer, c'est décrire de manière à ce que d'autres systèmes, et pas seulement des humains, puissent comprendre. Cela suppose des langages communs. Trois familles d'outils se distinguent : les ontologies, dont le CIDOC CRM (norme ISO 21127), qui modélise les entités du monde patrimonial (objets, personnes, événements, lieux, temps) et leurs relations; les vocabulaires contrôlés, c'est-à-dire les listes d'autorité et les thésaurus; et les standards d'images, notamment IIIF, qui permet d'échanger des images haute résolution entre institutions.

Le point critique est que modéliser, c'est prendre position sur ce qu'est un objet, un événement, une attribution. Le CIDOC CRM conçoit la création comme un événement qui relie un acteur, un objet, un lieu et une date. C'est une position philosophique, pas seulement un schéma technique.

Interopérer suppose en effet d'accepter une structure commune, parfois au prix de nuances locales : tout cela doit se plier au modèle commun pour circuler. Mais en même temps, c'est le seul moyen de rendre ces données utilisables et trouvables. 

Posez-vous la questions de comment publier votre travail pour qu'il soit utilisble par d'autres personnes. C'est le fondement de la sciences et ce qui permet les avancées. 

===vvvvvv===

## Enjeu 6 : biais, absences et IA

- Ce qui n'est pas numérisé n'existe pas en ligne
- Ce qui n'est pas décrit n'est pas trouvable
- Les modèles d'IA héritent des biais des données

/** Notes **/

Et le dernier enjeux qui rejoins certains deja cité. 

Premier énoncé : ce qui n'est pas numérisé n'existe pas en ligne. Rappelons-nous la patrimonialisation : tout tri crée des absences. Le web patrimonial hérite de ces tris, et en ajoute.

Deuxième énoncé : ce qui n'est pas décrit n'est pas trouvable. Un objet numérisé sans métadonnées est une image orpheline, invisible à la recherche. La description est la condition d'existence en ligne.

Il est important de documenter l'incertitude et les lacunes, ca fait partie du travail patrimonial : dire ce que l'on ne sait pas, signaler les silences, critiquer ses propres données. 

Troisième énoncé : les modèles d'IA héritent des biais des données. Un modèle de reconnaissance d'images ou un modèle génératif, entraîné sur un corpus lacunaire qui surreprésente l'art occidental, les artistes masculins et les collections déjà bien cataloguées, reproduira et amplifiera ces déséquilibres.

===vvvvvv===

## Conclusion

- Ouvrir une collection ne suffit pas : il faut la décrire, la relier et la maintenir
- Chaque projet fait des choix de modélisation qui déterminent ce qu'on pourra y trouver
- L'IA déplace les questions de responsabilité sur la description
- Les relations entre institutions et équipes de recherche font partie de l'infrastructure

/** Notes **/

Quatre idées à retenir de cette première partie.

Ouvrir une collection ne suffit pas : il faut aussi la décrire, la relier et la maintenir. Chaque projet fait des choix de modélisation, et ces choix déterminent ce qu'on pourra y trouver. L'IA déplace les questions de responsabilité sur la description : qui valide, qui corrige, qui répond ? Enfin, les relations entre institutions et équipes de recherche font partie de l'infrastructure.

===vvvvvv===    

## Pour aller plus loin

Cameron, Fiona, et Sarah Kenderdine, dir. 2010. Theorizing Digital Cultural Heritage : A Critical Discourse. Cambridge, Mass. : MIT Press.

Srinivasan, Ramesh, Katherine M. Becvar, Robin Boast et Jim Enote. 2010. « Diverse Knowledges and Contact Zones within the Digital Museum ». Science, Technology, & Human Values 35, no 5 : 735-68. https://doi.org/10.1177/0162243910371920.

Belteki, Daniel, Arran J. Rees et Anna-Maria Sichani. 2025. « Datafication and cultural heritage collections data infrastructures ». Journal of Open Humanities Data. https://doi.org/10.5334/johd.277.

Doerr, Martin. 2009. « Ontologies for Cultural Heritage ». Dans Handbook on Ontologies. Springer. https://doi.org/10.1007/978-3-540-92673-3_21.

Parry, Ross. 2007. Recoding the Museum : Digital Heritage and the Technologies of Change. London : Routledge. https://doi.org/10.4324/9780203347485.

Guez, Emmanuel. 2019. « La conservation-restauration des arts numériques en résumé(s) ». Dans Architectures de mémoire, 68-81. Presses universitaires de Paris Nanterre. https://doi.org/10.4000/books.pupo.25852.

Lee, Benjamin Charles Germain. « Compounded Mediation: A Data Archaeology of the Newspaper Navigator Dataset ». *Digital Humanities Quarterly*.

Impett, Leonardo, et Fabian Offert. 2022. « There Is a Digital Art History ». *Visual Resources* 38 (2) : 186-209. https://doi.org/10.1080/01973762.2024.2362466.

Wenz, Romain. 2013. « Linked Open Data for New Library Services: the Example of data.bnf.fr ». *JLIS.it* 4 (1) : 403. https://doi.org/10.4403/jlis.it-5509.

Time Machine Organisation. « Venice Time Machine project: current state of affairs ». https://timemachine.eu/venice-time-machine-project-current-state-of-affairs

Schnapp, Jeffrey, Jeff Steward et metaLAB. 2022. « Computer Vision and Cultural Heritage: A Case Study ». *Information Design Journal*, décembre.

Prot, Myriam. 2003. « Naissance du projet Cim@ise de refonte du site Internet du Louvre ». ICHIM 03, Paris. https://www.archimuse.com/publishing/ichim03/119C.pdf

/** Notes **/

Ces références sont celles sur lesquelles je me suis appuyée. Les deux premières (Cameron et Kenderdine, Srinivasan et collègues) constituent un bon point d'entrée théorique. Belteki, Rees et Sichani et Doerr éclairent plus particulièrement les enjeux 4 et 5.

===vvvvvv===

<!-- .slide: class="text-small" -->

## Où discuter, où publier

| Communauté          | Rôle                                                         |
| ------------------- | ------------------------------------------------------------ |
| **ICOM, CIDOC**     | Comité international pour la documentation des musées        |
| **CIDOC CRM SIG**   | Évolution de l'ontologie de référence du patrimoine          |
| **Consortium IIIF** | Interopérabilité des images                                  |
| **GLAM-Wiki**       | Collaboration entre institutions patrimoniales et projets Wikimedia |
| **Huma-Num**        | Infrastructure française pour les sciences humaines et sociales |
| **Time Machine**    | Réseau européen de numérisation et de modélisation           |
| **ADHO, CSDH-SCHN** | Organisations des humanités numériques                       |

/** Notes **/

Une communauté de pratique se reconnaît à ses lieux de discussion (listes, groupes de travail, conférences) et à ses lieux de publication. Voici ceux qui nous concernent le plus. Si vous souhaitez poursuivre l'un de ces sujets, ce sont autant de portes d'entrée.

===vvvvvv===

## Laboratoires et groupes de recherche

- DHVLab (2016)
- Digital Art History Research Group, Courtauld Institute of Art (2016)
- Digital art history, Max-Planck-Institut für Kunstgeschichte (2018)
- Institute in Digital Art History, King's College Londres (2018)
- LAB-A, UQAM (2018)
- Ouvroir d'histoire de l'art et de muséologie numériques, Université de Montréal (2021)

/** Notes **/

Ces laboratoires montrent que l'histoire de l'art numérique s'institutionnalise à partir du milieu des années 2010. À Montréal, l'Ouvroir d'histoire de l'art et de muséologie numériques, fondé en 2021, s'inscrit dans ce mouvement.

===>>>>>>===

## Exemples pratiques dans les GLAM+

**GLAM+** : _Galleries, Libraries, Archives, Museums_  
**+** : Universités, Collections publiques et privées, Centres d'art...

/** Notes **/

Réserve d'exemples : je n'ai pas l'intention de tout présenter. Les quatre premiers (Venice Time Machine, Digital Benin, Notre-Dame, Newspaper Navigator) sont ceux que je rattache aux enjeux 1, 3, 5 et 6, dans cet ordre. Les suivants sont là pour répondre aux questions ou pour illustrer un enjeu au besoin. Le sigle GLAM a été défini plus tôt, dans la section sur la patrimonialisation.

Je parcours les bibliothèques, les archives et les musées, puis des projets communautaires et le mouvement Open GLAM. Pour chaque cas, je vous invite à repérer quel enjeu est en jeu.

Pour un panorama d'outils et de méthodes, voir le GLAM Workbench de Tim Sherratt :

Sherratt, Tim. (2025). GLAM Workbench (version v2.0.0). Zenodo. https://doi.org/10.5281/zenodo.15597489 

https://glam-workbench.net/

===vvvvvv===

### Exemples prioritaires, par enjeu

- **Enjeu 1, pérennité** : Venice Time Machine
- **Enjeu 3, éthique et restitution** : Digital Benin
- **Enjeu 5, modélisation et interopérabilité** : Notre-Dame
- **Enjeu 6, biais, absences et IA** : Newspaper Navigator

===vvvvvv===

#### Venice Time Machine (enjeu 1)

![alt text](../img/venicetm.png)

EPFL, Université Ca' Foscari, Archivio di Stato di Venezia (depuis 2013)
https://edu.ge.ch/site/ressources-enseignement-histoire/non-classe/venice-time-machine/

/** Notes **/

- Objectif : transformer environ 80 km de documents d'archives, couvrant mille ans d'histoire vénitienne, en système d'information ouvert.
- Dispositif : une chaîne de numérisation installée dans les Archives, une méthode de numérisation, de métadonnées et d'annotation définie avec les archivistes, et des outils de reconnaissance de l'écriture manuscrite.
- Principe : images diffusées sous licence ouverte; documents numérisés remis aux Archives pour leur conservation.
- Premiers résultats annoncés en 2017 : accès à des centaines de milliers de documents numérisés.

Point critique : en septembre 2019, la collaboration entre l'EPFL et les Archives de Venise a été suspendue temporairement (communiqué de l'organisation Time Machine). Un projet de grande échelle dépend autant de relations institutionnelles que de technologies.

Lien avec l'enjeu 1 et la conclusion : la pérennité d'un projet tient aussi à ses relations. Les relations entre institutions et équipes de recherche font partie de l'infrastructure.

===vvvvvv===

## Digital Benin (enjeu 3)

![Digital Benin](../img/image38.png) ![Digital Benin](../img/image39.png)

Digital Benin, Reconnecting Royal Art Treasures, 2022 https://digitalbenin.org

/** Notes **/

Digital Benin (2022) prend place dans un contexte historique précis. En 1897, une expédition punitive britannique pille le royaume du Bénin, aujourd'hui situé au Nigeria, et disperse les bronzes royaux dans des musées d'Europe et d'Amérique du Nord. C'est l'un des cas emblématiques des demandes de restitution actuelles.

La plateforme réunit en ligne les objets dispersés dans plus de 130 institutions du monde entier, alors même qu'aucun de ces objets n'a été restitué. Faute de pouvoir rassembler les objets, on construit un lieu de rencontre documentaire. Chaque objet est documenté à partir des descriptions de toutes les institutions qui le détiennent, et des savoirs de spécialistes béninois et de la cour royale. Le catalogue intègre des noms, des inscriptions et des récits en langue edo.

Ce cas prolonge ce que nous avons vu avec le RRN à l'enjeu 3 : un objet documenté n'est pas un objet restitué, mais la description peut être partagée autrement.

===vvvvvv===

#### Notre-Dame (enjeu 5)

![Une image contenant texte, capture d'écran, graphisme, Graphique Description générée automatiquement](../img/image56.png)


/** Notes **/

Le chantier de Notre-Dame de Paris, après l'incendie de 2019, est un cas particulièrement instructif. Ce qui nous intéresse ici n'est pas la numérisation spectaculaire de la cathédrale, mais un aspect moins visible : une infrastructure documentaire complète, pensée dès le départ pour la réutilisation des données scientifiques et de restauration.

L'écosystème numérique n-dame a été construit par le groupe de travail Données numériques du Chantier scientifique Notre-Dame de Paris, réunissant le CNRS et le ministère de la Culture. Coordonné par Livio De Luca au laboratoire MAP (Modèles et simulations pour l'Architecture et le Patrimoine), il rassemble 12 unités de recherche, s'appuie sur 2 consortiums de la TGIR Huma-Num et coopère avec 2 laboratoires internationaux.

Son ambition résume plusieurs points de la séance : intégrer progressivement les données, les informations et les connaissances provenant des acteurs de la recherche scientifique (historiens, archéologues, architectes, ingénieurs, physiciens, chimistes) et des acteurs de la restauration (maîtrise d'ouvrage, maîtrise d'œuvre, conservateurs, restaurateurs). Il s'agit de faire dialoguer des communautés épistémiques qui n'avaient jamais travaillé ensemble à cette échelle.

La chaîne technique illustre nos six enjeux :

- Le dépôt se fait par Esmeralda, une interface web qui permet de déposer les données sur le serveur Huma-Num Box et de structurer les métadonnées selon leur nature : documents, photos, modèles 3D. On retrouve l'enjeu 4 : la structure de métadonnées est un choix de modélisation, ici adapté à chaque type de production.
- La base de données est ArcheoGRID, un outil collaboratif développé par Archeovision pour partager, exposer et enrichir les données selon les principes FAIR (Findable, Accessible, Interoperable, Reusable). L'interopérabilité de l'enjeu 5 y est un cahier des charges explicite.
- L'indexation passe par Opentheso, développé à la Maison de l'Orient et de la Méditerranée. Les données sont indexées avec les termes de thésauri définis par les groupes de travail, donc par les disciplines elles-mêmes plutôt que par un schéma imposé d'en haut. Chaque concept reçoit un identifiant pérenne, indispensable pour relier les composantes de l'écosystème.
- Pour la 3D, trois outils : une application de manipulation des claveaux développée par le Visual Computing Lab (ISTI-CNR) avec 3DHOP, pour la visualisation, la mesure et l'annotation collaborative; la plateforme Aïoli, du laboratoire MAP, qui permet de dessiner des zones d'intérêt sur des images 2D reprojetées sur la représentation 3D, avec des descripteurs libres ou issus des vocabulaires contrôlés d'Opentheso; et le nd-Viewer 3D, qui centralise et spatialise dans un référentiel commun les données de la cathédrale produites avant et après l'incendie. Chaque élément reste lié à ses métadonnées, donc aux termes de vocabulaire qui le documentent, ce qui garantit son exploitation et sa traçabilité.

La leçon à retenir : la restauration devient elle-même un événement patrimonial documenté, avec un niveau de détail et de traçabilité sans précédent. Le chantier est une production de connaissances, et l'écosystème numérique en constitue la mémoire. La corrélation de ces données, selon le groupe de travail, fera émerger de nouvelles connaissances sur l'édifice. C'est la thèse de la séance : le numérique ne copie pas Notre-Dame, il produit un objet de connaissance nouveau.

Le cas pose aussi une question très concrète : comment faire dialoguer des métiers qui n'emploient pas les mêmes mots ? Le tailleur de pierre, l'ingénieur de structure et l'historien du bâtiment ne décrivent pas la même pierre de la même manière. La réponse de n-dame est autant institutionnelle que technique : thésauri négociés par groupes disciplinaires, identifiants pérennes partagés, référentiel spatial commun. C'est l'enjeu 5 en situation réelle, sous contrainte de temps et avec des enjeux de mémoire collective exceptionnels.

===vvvvvv===

## Newspaper Navigator (Library of Congress) (enjeu 6)

![alt text](../img/newspapernavigator.png)

Benjamin Charles Germain Lee, Innovator in Residence 2020, LC Labs

/** Notes **/

[À FAIRE : fournir l'image ../img/newspapernavigator.png.]

Newspaper Navigator est un projet mené en 2020 par Benjamin Charles Germain Lee, alors « Innovator in Residence » au LC Labs, le laboratoire d'expérimentation de la Library of Congress.

- Matière : environ 16,3 millions de pages de journaux historiques de Chronicling America, programme de numérisation mené par la Library of Congress et le National Endowment for the Humanities (NEH). Ces pages sont numérisées avec reconnaissance de texte (OCR), mais les images n'y sont pas repérées.
- Méthode : un modèle d'apprentissage automatique, entraîné sur les annotations de bénévoles du projet Beyond Words (2017), extrait photographies, illustrations, cartes, bandes dessinées, caricatures, titres et publicités.
- Résultat : un jeu de données publié en mai 2020 et une interface de recherche par similarité visuelle. On peut chercher « les photos qui ressemblent à celle-ci », et non seulement par mots-clés. Les images sont dans le domaine public.

C'est un bel exemple de crowdsourcing au service de l'apprentissage automatique : le travail des bénévoles devient le jeu d'entraînement du modèle, et il en résulte un accès inédit à la culture visuelle de la presse américaine.

Le point critique : Lee publie lui-même une « archéologie des données » (*Compounded Mediation*, DHQ) qui montre comment la page imprimée est transformée, décontextualisée et biaisée à chaque étape de la chaîne : numérisation, recadrage, reconnaissance, classification. Le chercheur qui conçoit l'outil documente ses limites avec lucidité, ce qui correspond exactement à la posture évoquée à l'enjeu 6.

**Question** : quand un modèle d'IA décrit une collection, qui est responsable des erreurs et des biais des métadonnées produites ?

===vvvvvv===

### Autres exemples (réserve)

===vvvvvv===

# Bibliothèques

===vvvvvv===

BAnQ numérique https://numerique.banq.qc.ca : la porte d'entrée du patrimoine documentaire québécois (2015)

Données ouvertes : jeux de données BAnQ sur le portail Données Québec

/** Notes **/

BAnQ numérique, créée en 2015 dans le cadre du Plan culturel numérique du Québec, est la porte d'entrée en ligne du patrimoine documentaire québécois. Elle donne accès gratuitement à des millions de documents : journaux (de 1764 à nos jours), revues, cartes et plans, registres de l'état civil, archives de notaires, images, partitions, enregistrements audio et vidéo.

BAnQ publie aussi ses jeux de données sur le portail gouvernemental Données Québec.

Enfin, au titre du dépôt légal, BAnQ collecte le web québécois. Il s'agit de patrimoine numérique natif, encadré par la Loi sur la Bibliothèque et Archives nationales du Québec. Vos propres publications numériques en font déjà partie.

===vvvvvv===

Gutenberg, Gallica : deux modèles d'accès massif, deux modèles de description.

/** Notes **/

Deux bibliothèques numériques, deux philosophies de la description.

Le projet Gutenberg naît le 4 juillet 1971, lorsque Michael Hart saisit la Déclaration d'indépendance des États-Unis sur l'ordinateur central auquel il a accès à l'Université de l'Illinois. Un choix de format définit le projet : des textes en simple ASCII, lisibles par n'importe quelle machine. Le travail repose sur des bénévoles et, depuis 2000, sur Distributed Proofreaders, une relecture répartie entre de nombreux volontaires, qui est l'un des premiers exemples de crowdsourcing. Le texte est privilégié, au prix de la mise en page, des notes et de l'appareil critique, qui se prêtent mal au texte brut.

Gallica, la bibliothèque numérique de la BnF, est ouverte au public à la fin de 1997, avec quelques milliers de textes consultables seulement en mode image. Une nouvelle version, en 2000, ajoute le mode texte. Le basculement vers la reconnaissance optique de caractères accompagne ensuite la numérisation de masse, à partir du milieu des années 2000. Gallica part donc du document tel qu'il se présente, avec sa mise en page et son support, et enrichit progressivement l'accès au texte.

L'un privilégie la lisibilité et la réutilisation du texte, l'autre la fidélité au document. Ce sont deux choix de description, donc deux manières de configurer ce que l'on peut faire avec les sources. Ils rappellent l'enjeu 4 : le format est déjà une décision.

===vvvvvv===

## data.bnf.fr (Bibliothèque nationale de France)

![alt text](../img/databnf.png)

En ligne depuis 2011

/** Notes **/

[À FAIRE : fournir l'image ../img/databnf.png.]

- Principe : rassembler des données issues de plusieurs systèmes (catalogue général en MARC, archives et manuscrits en EAD, Gallica) et en faire des pages et des données structurées reliées entre elles.
- Les identifiants et les fichiers d'autorité sont la base du dispositif.
- Les données sont diffusées en RDF sous Licence ouverte, avec des API et un point d'accès SPARQL. La BnF organise un hackathon annuel.

Lien avec la première partie : c'est un exemple concret de modélisation et d'interopérabilité (enjeu 5).

**Question** : qu'est-ce qu'on gagne et qu'est-ce qu'on perd quand on passe de la « notice » à la « donnée » ?

===vvvvvv===

### Archives

===vvvvvv===

#### PENSE : sources enrichies

![Une image contenant texte, capture d'écran, Police, conception Description générée automatiquement](../img/image66.png) PENSE Plateforme d'édition numérique de sources enrichies https://pense.inha.fr

/** Notes **/

PENSE est une plateforme pour publier des sources en histoire de l'art avec leurs annotations. Le contraste avec Venice est instructif : ici, l'échelle est modeste, l'édition est savante et la description est fine. Ce projet illustre le modèle des sources enrichies évoqué avec Van Gogh, The Letters.

===vvvvvv===

#### Autres exemples

- **Census of Antique Works of Art and Architecture Known to the Renaissance** : des fiches cartonnées à la base de données (années 1980)
- **Mapping Art Markets in Europe 1500-1800** : cartographier des données de vente
- **Van Gogh, The Letters** et **Blake Archive** : éditions numériques de sources
- **ResearchSpace** (Late Hokusai) : plateforme de recherche en données liées

/** Notes **/

Le Census, nous l'avons déjà croisé en introduction : fiches cartonnées à l'origine, base de données dès les années 1980, en ligne aujourd'hui. C'est l'une des plus anciennes bases savantes d'histoire de l'art encore vivantes, ce qui montre que la pérennité est possible lorsqu'une communauté porte le projet.

Mapping Art Markets in Europe 1500-1800 relève de l'histoire de l'art quantitative : cartographier des données de ventes et de circulation pour comprendre le marché de l'art ancien. Le numérique y sert d'instrument d'analyse économique et spatiale.

Van Gogh, The Letters et le Blake Archive sont les deux références classiques de l'édition numérique de sources, l'une pour les lettres, l'autre pour les manuscrits illustrés de Blake.

ResearchSpace, avec le projet Late Hokusai, est une plateforme de recherche en données liées. Il met en pratique le CIDOC CRM dont nous avons parlé, pour relier les œuvres, les archives et les lieux de production de Hokusai.

===vvvvvv===

## Musées 

===vvvvvv===

#### Les musées en ligne

**1992** France, base Joconde sur Minitel

**1994** une vingtaine de musées disposent de sites web

**1995** 70 musées disposent de sites web

**1996** plus de 200 musées en ligne

**2004-2008** émergence du web social

/** Notes **/

- **1992** : en France, la base Joconde sur Minitel (3614 Joconde) compte plus de 120 000 descriptions de peintures, dessins et gravures dans plus de 60 musées.
- **Fin 1994** : une vingtaine de musées ont un site web; plus de 70 en février 1995, plus de 130 en mai, plus de 200 début 1996. L'année 1996 est un point de bascule : tous les musées nationaux canadiens et la plupart des musées provinciaux sont en ligne.
- **1994** : le musée des Arts et Métiers investit le web, et l'exposition *Le Siècle des Lumières dans les musées de France* (ministère de la Culture, INRIA) propose une dimension pédagogique et l'idée d'un musée virtuel.
- **2004-2008** : émergence du web social.

Ces débuts se font souvent sans personnel qualifié, avec un recours fréquent à des prestataires et à des logiciels libres pour assurer la continuité. Les soutiens institutionnels viennent de la Direction des musées de France, de la RMN et du plan gouvernemental de 1998 pour la société de l'information.

Notons le choix d'interface, que les chercheurs appellent *generous interface* : une interface qui expose d'emblée la richesse de la collection et donne à voir les objets et leurs relations dès la page d'accueil, au lieu d'une boîte de recherche vide. Elle ne demande pas à l'usager ce qu'il cherche, elle lui montre ce qui existe.

===vvvvvv===

### Le cas du musée du Louvre

<!-- .slide: class="text-small" -->

- **1994** CD-ROM du Louvre ; le site indépendant Web-Louvre, développé par un jeune polytechnicien, pousse le musée à réagir (problème de nom de domaine)
- **1995** (juillet) ouverture du site [Le Louvre](http://web.archive.org/web/20000620205710/http://www.louvre.fr/)
- **1996** site Louvre.fr et réservations en ligne
- **1999** cyberboutique
- **2000** près de 6 millions de visites en ligne, soit autant que de visiteurs réels ; crise de croissance
- **2000-2002** projet Cim@ise : étude d'opportunité (mécénat de compétence d'Accenture), puis mécénat tripartite (Crédit Lyonnais, 4 M€ sur 5 ans ; Accenture ; Blue Martini)
- **2005** (juin) nouveau site louvre.fr, soutenu par ce mécénat
- **2010** partenariat avec Orange : « communauté Louvre » (site fermé le 18 octobre 2011)
- **2021** (26 mars) collections.louvre.fr : plus de 480 000 notices (plus de 500 000 aujourd'hui), œuvres exposées, réserves, musée Delacroix, sculptures des Tuileries ; refonte du site louvre.fr, pensé d'abord pour le smartphone
- **2026** refonte des outils de gestion des collections en cours

Voir : <https://web.archive.org/web/*/https://www.louvre.fr>

/** Notes **/

Le cas du Louvre permet de suivre trente ans d'évolution : de la vitrine au service (billetterie, boutique), puis au catalogue exhaustif.

Trois moments méritent d'être soulignés. En 1994, c'est un site indépendant, Web-Louvre, qui pousse le musée à occuper le web : l'initiative vient de l'extérieur. En 2000, les visites en ligne égalent les visites physiques, ce qui change le statut du site, qui n'est plus un accessoire. Enfin, en 2021, collections.louvre.fr ouvre plus de 480 000 notices, réserves comprises, ce qui rend visible ce qui ne l'avait jamais été.

La fermeture de la « communauté Louvre » en 2011 rappelle que les plateformes participatives sont elles aussi soumises à l'enjeu de la pérennité.

Le projet de refonte, baptisé Cim@ise, est documenté par Myriam Prot (service Internet du Louvre) dans une communication à ICHIM 2003. Il naît de la crise de croissance de 2000 : un partenaire, Andersen Consulting (devenu Accenture), propose un mécénat de compétence et mène une étude d'opportunité entre septembre 2000 et mai 2001. Le financement est conclu en 2002 par un mécénat tripartite : 4 millions d'euros en numéraire du Crédit Lyonnais sur cinq ans, un accompagnement de conseil d'Accenture et la plateforme logicielle de Blue Martini, avec sa maintenance. Le site, annoncé pour fin 2004, est lancé en juin 2005.

Notons le choix institutionnel : le musée confie la réalisation technique à des prestataires, mais garde la conception des services et la rédaction des contenus, de manière transversale entre tous ses métiers. Selon la même source, le nom de domaine louvre.fr est récupéré en 1995 auprès d'un étudiant d'école d'ingénieurs qui l'avait pris pour un site personnel, ce qui conduit le musée à créer son propre site.

| Année     | Événement                                                    |
| --------- | ------------------------------------------------------------ |
| 1994      | CD-ROM; le site indépendant Web-Louvre pousse le musée à réagir |
| 1995      | Ouverture du site (juillet)                                  |
| 1996      | Louvre.fr et réservations en ligne                           |
| 1999      | Cyberboutique                                                |
| 2000      | Près de 6 millions de visites en ligne, autant que de visiteurs réels; crise de croissance |
| 2000-2002 | Projet Cim@ise : étude d'opportunité, puis mécénat tripartite (Crédit Lyonnais, Accenture, Blue Martini) |
| 2005      | Nouveau site louvre.fr (juin)                                |
| 2010      | Partenariat avec Orange, « communauté Louvre » (fermée en octobre 2011) |
| 2021      | collections.louvre.fr (plus de 480 000 notices) et refonte *mobile-first* |
| 2026      | Refonte des outils de gestion des collections en cours       |

===vvvvvv===

![Une image contenant texte, capture d’écran, conception Description générée automatiquement](../img/image35.png) « [premier site web Musée des beaux-arts du Canada 1996] ». https://web.archive.org/web/19961221235731/http://musee.beaux-arts.ca:80/.

/** Notes **/

Voici le premier site du Musée des beaux-arts du Canada, tel que la Wayback Machine l'a conservé en décembre 1996. Cette année est, comme nous l'avons vu, un point de bascule au Canada : tous les musées nationaux et la plupart des musées provinciaux sont alors en ligne. La capture donne à voir ce qu'était une vitrine de musée en ligne à l'époque, que l'on peut comparer à l'exemple du Louvre.

Elle rappelle aussi que nous ne connaissons ces sites que parce qu'un acteur extérieur aux musées, l'Internet Archive, les a conservés. Le patrimoine numérique natif dépend souvent d'infrastructures qui ne relèvent pas des institutions concernées, ce qui renvoie à l'enjeu 1.

===vvvvvv===

#### Agent conversationnel du MNBAQ

![4e232d6b2eb78f8eeee5f739c2b2b2b2?v=5](../img/image16.jpeg)
Agent conversationnel du MNBAQ

/** Notes **/

Le Musée national des beaux-arts du Québec a déployé un agent conversationnel conçu par la jeune entreprise française Ask Mona, dans le cadre de son Incubateur d'innovations muséales. Après une phase pilote à l'été 2023 sur une dizaine d'œuvres, le dispositif en couvre aujourd'hui près de cinquante, avec une option vocale. Le visiteur peut interroger l'agent sur une œuvre ou lui confier ses émotions.

Le principe annoncé est que les réponses reposent sur des contenus produits par le musée, et non sur le web ouvert. Les avantages avancés sont l'inclusion (poser des questions à son rythme, sans gêne), la personnalisation (contenus faciles à lire ou adaptés aux enfants) et la disponibilité sans présence de personnel.

Le fournisseur affirme que le temps passé devant une œuvre passerait de quelques secondes à plusieurs minutes. C'est une affirmation commerciale, à lire avec prudence en l'absence d'évaluation indépendante.

===vvvvvv===

### Cleveland Museum of Art

<div style="display: flex">
  <div class="flex-1">
  <img src="../img/image17.jpeg" style="height: 30vh; width: auto;">
  </div>
  <div class="flex-1">
  <img src="../img/image18.jpeg" style="height: 30vh; width: auto;">
  </div>
</div>



Gallery One (2012-2013), Open Access (2019)

/** Notes **/

Le Cleveland Museum of Art illustre un passage de la plateforme aux galeries, puis aux données. Gallery One est un espace interactif ouvert aux membres en décembre 2012 et au public le 21 janvier 2013, avec le Collection Wall, un mur tactile d'une douzaine de mètres qui affiche des milliers d'œuvres de la collection, et l'application ArtLens. Le programme Open Access est lancé le 23 janvier 2019 : environ 30 000 images d'œuvres du domaine public sont versées en CC0, avec une API, et des métadonnées sont publiées pour plus de 61 000 œuvres. Le musée passe ainsi de l'interprétation dans les salles à la publication de ses données.

Pour la date de Gallery One, retenir 2012-2013 : 2012 pour l'ouverture aux membres, 2013 pour l'ouverture au public.

===vvvvvv===

<div style="display: flex">
  <div class="flex-1">
  <img src="../img/image17.jpeg" style="height: 30vh; width: auto;">
  </div>
  <div class="flex-1">
  <img src="../img/image18.jpeg" style="height: 30vh; width: auto;">
  </div>
</div>


Galerie One  Cleveland Museum of Art Projet dirigé par Jane Alexander

/** Notes **/

Gallery One est un espace de médiation numérique installé près de l'entrée principale du musée, conçu avec l'agence Local Projects. Il réunit plusieurs dispositifs : le Collection Wall, un mur tactile qui affiche plusieurs milliers d'œuvres de la collection; Studio Play, un espace pour les enfants; une série d'écrans tactiles (les « lenses »); et ArtLens, l'application qui relie la galerie aux salles du musée. Un des dispositifs, « Make a Face », utilise la reconnaissance faciale pour associer l'expression du visiteur à l'une des 189 œuvres de la collection.

Le projet est dirigé par Jane Alexander, directrice de l'information numérique du musée, avec Caroline Goeser pour l'éducation et l'interprétation. Il vise à rendre l'art plus accessible à des visiteurs qui ne se sentent pas à l'aise dans une galerie traditionnelle. Le musée l'a aussi présenté comme un banc d'essai de sa stratégie numérique.

Dans la diapositive, je remplacerais « réalité augmentée » par une description plus exacte : écrans tactiles, mur de collection, reconnaissance faciale et application mobile. Je n'ai pas vérifié l'affirmation sur l'augmentation de la fréquentation. Il faudrait la sourcer ou la retirer.

Pour aller plus loin : l'article « Transforming the Art Museum Experience: Gallery One » (Museums and the Web 2013), cité ci-dessous, et la vidéo.

[https://youtu.be/wwVj0beF0g4](https://youtu.be/wwVj0beF0g4)

Transforming the Art Museum Experience: Gallery One, [http://mw2013.museumsandtheweb.com/paper/transforming-the-art-museum-experience-gallery-one-2/](http://mw2013.museumsandtheweb.com/paper/transforming-the-art-museum-experience-gallery-one-2/)

===vvvvvv===

![img](../img/image22.png)

/** Notes **/

Série d'images de Gallery One et d'ArtLens : je les laisse défiler en commentant brièvement le Collection Wall, Studio Play, les écrans tactiles et l'application. [À ajuster selon ce que montrent les images.]

===vvvvvv===

![Une image contenant habits, chaussures, intérieur, personne Description générée automatiquement](../img/image23.jpeg)

===vvvvvv===

![img](../img/image24.png)

===vvvvvv===

![Une image contenant habits, intérieur, personne, mur Description générée automatiquement](../img/image25.jpeg)

===vvvvvv===

![A CMA visitor in the ARTLENS Gallery. Courtesy of the Cleveland Museum of Art. Photo: Scott Shaw Photography.](../img/image26.jpeg)

===vvvvvv===

<div style="display: flex">
  <div class="flex-1">
  <img src="../img/image19.png" style="height: 30vh; width: auto;">
  </div>
  <div class="flex-1">
  <img src="../img/image21.png" style="height: 30vh; width: auto;">
  </div>
</div>


===vvvvvv===

## Cooper Hewitt 

![img](../img/image31.png) 

Application Programming Interface (API) Cooper Hewitt, Smithsonian Design Museum Projet dirigé par Sebastian Chan

/** Notes **/

Le Cooper Hewitt, Smithsonian Design Museum offre un exemple de musée qui traite sa collection comme une infrastructure. Sebastian Chan y dirige le numérique et les médias émergents, et l'équipe de Cooper Hewitt Labs, créée en 2012, documente son travail publiquement. Dès 2012, le musée ouvre en version alpha une API de ses collections. Les métadonnées sont aujourd'hui publiées en CC0, avec un dépôt de code sur GitHub. D'autres peuvent ainsi construire des usages que l'institution n'avait pas prévus.

Le musée rouvre en décembre 2014 après sa rénovation, avec un stylet connecté qui permet de collectionner des œuvres pendant la visite. L'API alimente aussi des dispositifs dans les salles, comme l'Immersion Room, qui projette des papiers peints d'archive sur les murs. En 2016, le musée annonce avoir numérisé l'ensemble de sa collection en dix-huit mois.

À mettre en regard de Cleveland : ici, l'ouverture des données est pensée comme un service pour les développeurs, et pas seulement pour le public.

===vvvvvv===

![img](../img/image27.png) Application Programming Interface (API) Cooper Hewitt, Smithsonian Design Museum Projet dirigé par Sebastian Chan

/** Notes **/

===vvvvvv===

<div style="display: flex">
  <div class="flex-1">
  <img src="../img/image28.png" style="height: 30vh; width: auto;">
  </div>
  <div class="flex-1">
  <img src="../img/image29.jpeg" style="height: 30vh; width: auto;">
  </div>
</div>


===vvvvvv===

## Harvard Art Museums

![4e232d6b2eb78f8eeee5f739c2b2b2b2?v=5](../img/harvard.jpeg)
https://ai.harvardartmuseums.org/about

/** Notes **/

Les Harvard Art Museums offrent deux exemples du rapport entre musée et apprentissage automatique.

L'étiquetage automatique des images, mené par Jeff Steward, directeur de l'infrastructure numérique et des technologies émergentes. Depuis plus de dix ans, selon le musée, les images sont soumises à plusieurs services commerciaux de vision par ordinateur (Microsoft, Google Vision, Clarifai, Imagga, puis d'autres, dont des modèles de langage). Les annotations produites sont publiées dans l'API et sur un site dédié, l'AI Explorer, à côté des descriptions rédigées par les historiens de l'art. Selon le résumé d'une communication de Steward à MCN 2026, plus de 500 000 images ont été traitées et plus de 120 millions d'annotations produites. Le principe annoncé est de laisser la machine regarder la collection comme si elle entrait dans un musée pour la première fois, sans formation en histoire de l'art, ce qui la rend plus accessible aux non-spécialistes. Les services divergent d'ailleurs fortement entre eux, et le musée fait de ces divergences un objet d'étude.

les annotations de la machine ne remplacent pas les descriptions humaines, elles sont publiées à côté d'elles, avec leur origine. La question demeure : qui valide, et selon quel vocabulaire ?

Curatorial A(i)gents, une exposition du metaLAB (Harvard) présentée dans la Lightbox Gallery du musée du 1er mars au 15 mai 2022. Elle réunit une dizaine d'expériences d'artistes, de designers et de chercheurs, qui utilisent les données du musée, accessibles par une API ouverte, pour explorer l'apprentissage automatique de manière tantôt ludique, tantôt analytique, tantôt critique. Le texte de présentation rappelle que le musée est une machine qui rend des objets interopérables, mais aussi un moteur de biais, de pouvoir et d'invisibilité.

Référence : Schnapp, Steward et metaLAB, « Computer Vision and Cultural Heritage: A Case Study », *Information Design Journal*, décembre 2022.

===vvvvvv===

### +

===vvvvvv===

#### Mona

![Une image contenant texte, capture d’écran, logiciel, Système d’exploitation Description générée automatiquement](../img/maisonmona.png) 

/** Notes **/

===vvvvvv===

#### Display

![alt text](./img/displayInterface.png)

https://display.ouvroir.ca/auth/login

https://colab.research.google.com/drive/18lpZeQSCxyDpjQwI2IRV8ym_sVPrf4jR#scrollTo=900a6881 

/** Notes **/

Display est l'ontologie que nous avons développé à l'Ouvroir pour décrire les accrochages d'expositions.

===vvvvvv===

#### Distant Viewing Lab

![alt text](../img/imageDistant.png)

/** Notes **/

Le Distant Viewing Lab (hébergé à l'Université de Richmond et codirigé par Taylor Arnold et Lauren Tilton) développe des méthodes informatiques et des outils open-source basés sur l'intelligence artificielle pour analyser de très grandes collections d'images et de vidéos.

• Distant Viewing Explorer : Un logiciel web intuitif permettant d'appliquer des modèles d'IA sur des collections visuelles.
• Distant Viewing Toolkit (DVT) : Une bibliothèque logicielle qui extrait automatiquement des données structurées à partir de vidéos et de films (détection des visages, reconnaissance des objets, découpage automatique des plans, identification des couleurs dominantes)

• Photogrammar : Une plateforme cartographique pour naviguer parmi les 170 000 photographies américaines des années 1935 à 1943 (issues de la FSA et de l'OWI).
• Digital Documerica : Un outil d'exploration des archives photographiques de l'environnement américain des années 1970.

===vvvvvv===

### Community Digital Archives

https://guides.library.utoronto.ca/c.php?g=250519&p=5254961

Chugach Heritage Archives https://chugachmiutheritagearchive.org/

Genoa Indian School Digital Reconciliation Project https://genoaindianschool.org/home

Huna Heritage Digital Archives http://archives.hunaheritage.org/

![alt text](../img/palestine.png)

/** Notes **/

Je termine avec des archives numériques communautaires, qui reprennent la question posée au début de la séance : qui garde la main sur la description ? Ces projets ne répondent pas tous de la même manière, et la différence est instructive.

Les Chugachmiut (Alaska) tiennent une bibliothèque et des archives qui appartiennent aux communautés tribales de la région. L'organisme est un consortium sans but lucratif, dirigé par un conseil composé d'un représentant de chacune des sept communautés. Chaque notice invite les visiteurs à partager un savoir complémentaire.

La Huna Heritage Foundation (Hoonah, Alaska) gère des archives numériques lancées en janvier 2018 sur Mukurtu, un système libre de gestion de contenu pensé pour les communautés autochtones, qui intègre les étiquettes de savoirs traditionnels (TK Labels) vues plus tôt. L'archive a reçu en 2019 un prix de l'Association of Tribal Archives, Libraries, and Museums.

Le Genoa Indian School Digital Reconciliation Project relève d'un autre modèle. Il est porté par l'Université du Nebraska à Lincoln, avec un conseil consultatif de leaders autochtones et des descendants. Il numérise des dossiers fédéraux sur un pensionnat autochtone (1884-1934) pour les rendre accessibles aux familles et aux nations concernées. L'initiative est universitaire, et la communauté conseille.

Comparer ces trois cas permet de poser la question : gouvernance communautaire, collaboration, ou projet institutionnel avec consultation ? Cela rejoint la question de discussion de la section sur les patrimoines autochtones.

La dernière diapositive présente Palestine Open Maps, lancé en 2018 par le collectif Visualizing Palestine. La plateforme rend consultables et téléchargeables, en arabe et en anglais, des cartes de la période du Mandat britannique, géoréférencées et placées en libre accès, avec les noms arabes des villages et les limites des parcelles. C'est un cas de contre-cartographie : des archives produites par une puissance coloniale sont réutilisées, hors de l'institution, pour documenter l'état du territoire avant 1948. L'un des participants au projet a lui-même relevé l'ironie d'utiliser les cartes de l'ancien colonisateur. Le cas se prête à la discussion sur les archives coloniales et leur réutilisation par des communautés.

[À confirmer : que la capture « palestine.png » correspond bien à Palestine Open Maps.]

===vvvvvv===

#### Le mouvement Open GLAM et AI4LAM

**Open GLAM+** : mouvement international plaidant pour l'ouverture des données culturelles

**Principes** :

- Les données culturelles publiques sont un **bien commun**
- Leur diffusion relève de l'**intérêt général**
- L'ouverture favorise l'innovation, la recherche, la participation citoyenne

**Chronologie récente** :

- 2010-2011 : Bibliothèques nationales (Allemagne, UK, Suède) publient en CC0
- 2012 : Europeana adopte CC0, Rijksmuseum libère 125 000 œuvres
- 2013-2015 : Getty, British Library, National Gallery Washington
- 2015-présent : Démocratisation, de plus en plus d'institutions suivent

Plusieurs musées publient leurs données sur **GitHub** (Cooper Hewitt, MoMA, Tate, Rijksmuseum, Carnegie Museum).

/** Notes **/

Pour terminer les exemples, je situe ces projets dans deux mouvements internationaux.

Open GLAM naît autour de 2010, lorsque l'Open Knowledge Foundation reçoit un financement de la Commission européenne dans le cadre de DM2E (Digitised Manuscripts to Europeana). Creative Commons et la Fondation Wikimedia participent dès le début à la discussion. L'initiative est relancée en 2018 sous l'égide de Creative Commons, autour d'une déclaration sur l'accès ouvert au patrimoine culturel. Son principe est que les données culturelles publiques sont un bien commun. La chronologie de la diapositive en donne les jalons, de la CC0 adoptée par des bibliothèques nationales à l'ouverture d'Europeana et du Rijksmuseum. Plusieurs musées publient aussi leurs données sur GitHub, comme le Cooper Hewitt, que nous avons vu.

AI4LAM (Artificial Intelligence for Libraries, Archives and Museums) est une communauté internationale née en 2018 d'une collaboration entre la Bibliothèque nationale de Norvège et les bibliothèques de l'Université Stanford, sur le modèle de la coordination qu'a permise IIIF. Elle organise chaque année la conférence Fantastic Futures, dont la première édition a eu lieu à Oslo en 2018, et s'est constituée en organisation formelle en décembre 2025, à Londres. Elle défend un développement responsable, transparent et centré sur les usagers de l'IA dans les institutions patrimoniales. C'est le prolongement naturel de l'enjeu 6.



===>>>>>>===

## projet Time Machine

![Une image contenant texte, capture d'écran, conception Description générée automatiquement](../img/image85.png) Time Machine Europe https://www.timemachine.eu/about-us/

/** Notes **/

Diapositive de réserve, à utiliser en discussion si la question des grands systèmes d'information se pose.

Le projet Time Machine vise à construire un système d'information numérique collectif qui cartographie l'évolution économique, sociale, culturelle et géographique de l'Europe. La numérisation n'en est que la première étape, suivie d'une chaîne d'extraction et de modélisation.

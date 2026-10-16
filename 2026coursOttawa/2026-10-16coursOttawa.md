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

Zoë Renaudie  
Université d'Ottawa  
16 octobre 2026  

/** Notes **/

Introduction

I am Zoë Renaudie, a contemporary art conservator-restorer specializing in exhibition documentation and the conservation of complex works. I have more than a decade of experience in cultural institutions: I was head of conservation at the Collection Lambert in Avignon, then in charge of complex works in the exhibition production department at Luma Arles. I question the logics of accumulation and preservation in Western conservation, in order to think through practices attentive to change, disappearance and non-linear temporalities. As a queer researcher, I am interested in the intersections of conservation, documentation and digital technologies, from a perspective open to open GLAM+ practices and attentive to marginalized communities. I am a doctoral candidate in art history, museology option, at the Université de Montréal, under the supervision of Emmanuel Château-Dutier. My thesis, « Conserver l'éphémère : pour la documentation de l'exposition », is part of the partnership Nouveaux usages des collections dans les musées d'art (CIÉCO).

I would like to offer you an introduction to the issues and perspectives of the digital humanities in heritage. My approach is mainly museological, but many points hold for other types of heritage, and I have included examples from several GLAM+ domains. I will not present every digital humanities application in the field: I will introduce a few notions and a few projects I am attached to.

Outline

===vvvvvv===

## Les Humanités Numériques (DH)

- À l'intersection des sciences humaines et de l'informatique
- Utiliser les technologies numérique pour étudier les objets des humanités
- Et questionner ces technologies elles-mêmes

/** Notes **/

The digital humanities sit at the crossroads of the humanities and computer science. They use digital methods and tools to study our corpora, but they also question these technologies themselves.

This second dimension is essential. It is not only a matter of equipping ourselves with software, otherwise today it would include everyone, since I know few people who make no use of digital tools in their research. The digital humanities are a field that takes a critical look at its own instruments. If you integrate these reflections into your work, you are, in effect, part of this field. The digital humanities are a community of practice rather than a specialty. In this community, we work alongside historians, literary scholars and anthropologists, but also computer scientists and engineers. You do not specifically need to know how to code, but you should at least understand and learn how the technologies you use work.

===vvvvvv===

### Manifestes des humanités numériques

- Manifeste des Digital humanities, Paris 2010 https://hypotheses.org/318
- The digital humanities manifesto, 2008-2009 https://www.digitalmanifesto.net/manifestos/collections/6/
- Digital Humanities Manifesto 2.0 http://www.humanitiesblast.com/manifesto/Manifesto_V2.pdf

/** Notes **/

These founding texts are manifestos that orient our practices. Three principles emerge from them:

- openness, that is, free access to data and tools;
- interdisciplinarity;
- the use of technologies to enrich both research and mediation.

===vvvvvv===

### Généalogie de l'informatique et le patrimoine

<img src="../img/image1.png" style="height: 300px; width: auto;">

"Computers and their potential applications in museums : a conference sponsored by the Metropolitan Museum of Art, April 15, 16, 17, 1968." New-York : Arno Press. 

/** Notes **/

Regarding the genealogy of computing and heritage, computers in museums are nothing new. As early as the late 1960s, barely fifteen years after the appearance of the commercial computer, museum professionals gathered at the Met to reflect on the "potential applications" of these machines: cataloguing, inventory, documentary research, and they published the proceedings.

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

A second example, this time in art history. The Census of Antique Works of Art and Architecture Known to the Renaissance was launched in 1946 by art historians who wanted to record the antique works known to Renaissance artists. In the early 1980s, with the Bibliotheca Hertziana, the Warburg Institute and the support of the Getty's Art History Information Program, the project moved from index cards to a computerized database. They built a website for the project's 75th anniversary (https://www.census.de/it/exhibition/).
Edited by Laura Corti, this working volume precisely documents the state of the art, the data models and the technical methodology used to digitize these thousands of works and iconographic connections.

On the right, Jacques Thuillier (1928-2011), a French art historian, advocated from the 1970s for the creation of data banks in art history. His journal H.A.M.I. (1983-1996) served as an exchange network for French-speaking researchers. In this 1989 editorial, he analyzes the possibilities of knowledge sharing, but also institutional resistances: fear of losing control over data, academic hierarchies, costs. [The same questions come back today with AI.]

===vvvvvv===

<img src="../img/image4.png" style="height: 600px; width: auto;">  

AHWA-AWHA (1997-2003) https://unites.uqam.ca/AHWA

/** Notes **/

A third milestone, closer to us: AHWA, the Art History Webmasters Association (1997-2003), one of the first research networks in computer-assisted art history. It is anchored in Quebec, since the journal was hosted at UQAM.

===vvvvvv===

#### Six décennies d'informatique muséale

- **1970** premiers développements de l'informatique muséale
- **1980** généralisation avec la micro-informatique
- **1990** société de l'information et standardisation
- **2000** numérisation de masse et diffusion sur le web
- **2010** ouverture, interfaces généreuses, participation, biais
- **2020** intelligence artificielle

/** Notes **/

This timeline summarizes the major trends of the last decades of museum computing, to give you an idea.

- **1970s, first developments.** Museums have to demonstrate their accountability for their collections: audit services appear, along with the first computer systems in universities and local authorities. In the United Kingdom, the Museum Documentation Association (MDA, 1977) produces standards, manuals and card-based cataloguing systems. The priority is inventory, control and accountability, and the first information specialists arrive in museums.
- **1980s, microcomputing.** Computing becomes widespread, often through in-house systems, and roles become specialized. The first conference on collections management in museums takes place in 1987.
- **1990s, information society and standardization.** Work on terminology and standards, creation of the Consortium for Computer Interchange of Museum Information (CIMI), an IT initiative for museums, European initiatives (EMII), convergence between museums, libraries and archives (GLAM). The largest museums set up documentation departments, and SPECTRUM is very widely adopted in the United Kingdom.
- **2000s, mass digitization and web dissemination.** Government policies aim at access and public expectations grow. The shift is from a logic of inventory to a logic of information, with active systems oriented toward access and collaborations with the academic world.
- **2010s, openness and participation.** Museums adopt Open Access and Open Data policies: Rijksstudio (2012-2013, 125,000 images, then nearly 200,000), the Met's Open Access program (2017, 375,000 images under CC0), the Louvre (480,000 records, reserves included). Visitors take part in enriching the data (tagging, transcription, annotation: Zooniverse, Wikimedia Commons, the Brooklyn Museum's *Tag! You're It*). The issues become the licences for digital reproductions. Reflection on the colonial biases of catalogues (*Words Matter*) and on digital restitutions (Benin Dialogue Group).
- **2020s, AI, personalization and longevity.** We are right in the middle of it, but the big subject is AI, which is entering catalogues and mediation in particular. UNESCO has just released a report on its uses in museums.

===vvvvvv===

### Le numérique : copie ou réécriture ?

* Cameron, Fiona, et Sarah Kenderdine, dir. 2010. Theorizing Digital Cultural Heritage : A Critical Discourse. MIT Press.
* Drucker, Johanna. 2013. « Is There a “Digital” Art History? » Visual Resources 29 (1‑2): 5‑13. https://doi.org/10.1080/01973762.2013.761106.
* Bishop, Claire. 2018. « Against Digital Art History ». International Journal for Digital Art History, no 3 (juillet). https://doi.org/10.11588/dah.2018.3.49915.
* Impett, Leonardo, et Fabian Offert. 2022. « There Is a Digital Art History ». *Visual Resources* 38 (2) : 186-209. https://doi.org/10.1080/01973762.2024.2362466.

/** Notes **/

When we photograph a painting, we do not produce "the painting online". We produce a new object, with its own scale, its own framing, its own metadata and its own conditions of access. The digital reconfigures the heritage object (what we see of it, the way we describe it, the people who have access to it) instead of simply reproducing it.

Cameron and Kenderdine (2010) propose a critical approach to digital heritage and theorize this reconfiguration: how digital environments transform the object, the visitor and the institution.

In 2013, Johanna Drucker already distinguished a "digitized" art history from a "digital" art history, and observed that no research breakthrough yet showed that digital methods change our understanding of objects.

In 2018, Claire Bishop published "Against Digital Art History". Her argument is deliberately provocative: digital art history has invested heavily in the digitization of images and in visual analysis tools, but very little in interpretation. Bishop invites us not to confuse the quantity of digitized data with the quality of historical analysis.

The digital is a means, not an end.

Leonardo Impett and Fabian Offert take up her question in "There Is a Digital Art History". Their thesis is that a digital art history, in Drucker's sense, is indeed on the horizon, thanks to large vision models, but not in the way we expected.

These models have "seen" vast swaths of online visual culture, which privileges an exclusive visual canon, and they reinforce this canon through their widespread use. The contribution of digital art history today is therefore less to use AI to study works than to study AI itself as a visual culture: to understand, expose and criticize its visual ideology. Where Bishop worries about seeing the tool take precedence over interpretation, Impett and Offert shift the question: the tool itself becomes an object of interpretation.

===vvvvvv===

### Patrimoine, patrimonialisation

- Le patrimoine n'est pas donné : il est constitué
- Patrimonialiser, c'est choisir ce qui mérite d'être conservé, décrit et transmis
- Qui choisit ? Selon quels critères ? Avec quelles absences ?

/** Notes **/

Nothing is heritage "in itself". Heritage results from a social and institutional process, which we call heritagization (*patrimonialisation*): a society, at a given moment, decides what deserves to be preserved, described and transmitted.

This constructivist starting point prepares the critical reading of the digital that I will propose. To digitize is to carry out an additional selection, with its own criteria and blind spots. I always invite you to ask: who chooses, according to what criteria, and with what absences?

We can distinguish different types of heritage.

===vvvvvv===

### Patrimoine matériel

![Une image contenant texte, capture d'écran, art Description générée automatiquement](../img/image54.png) Closer to Van Eyck, The Ghent Altarpiece Restored http://closertovaneyck.kikirpa.be

/** Notes **/

The first type is the most intuitive: material heritage, that is, objects, artworks, buildings, archaeological sites and landscapes.

Take the example of Closer to Van Eyck, where the Ghent Altarpiece is documented in very high resolution before, during and after its restoration. The project provides access to high-resolution digitization, scientific imaging (infrared, radiography, reflectance transformation imaging), photogrammetry and 3D models. One can zoom in to the cracks, observe the underdrawing and follow the restoration campaigns. It is both a research instrument and a remarkable mediation tool.

Let us ask, however, what this reproduction does. It gives access to people who cannot travel to Ghent and allows study, since it makes visible what the naked eye cannot see. But it loses materiality and scale: the physical dimension of the object, its presence, its environment, the way it imposes itself on the visitor's body. On screen, the altarpiece measures about thirty centimetres; in reality, more than three metres. The experience is not the same, but the two do not cancel each other out.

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

The second type is intangible heritage: practices, know-how, oral traditions, rituals, music, languages. The UNESCO Convention dates from 2003, as does the Charter on the Preservation of Digital Heritage. These two texts form twin concepts: safeguarding on one side, digital preservation on the other.

The difficulty changes in nature here. Intangible heritage is alive: it exists only in performance, transmission and repetition. Recording a performance freezes it, filming a ritual isolates it from its context, transcribing an oral tradition separates it from its voice. Digital documentation produces traces, but the trace is not the practice. Projects therefore look for solutions to keep these archives alive.

To illustrate data visualization in this field, I suggest the "constellation" visualization on the UNESCO site, which offers visual navigation through the elements inscribed on the intangible heritage lists. But also the Palestine Open Maps project, a map produced outside any institution. One is an institutional inventory, the other a community cartography.

===vvvvvv===
<!-- .slide:
data-background-iframe="https://ich.unesco.org/dive/constellation/?language=en" data-background-interactive class="stack"
-->
===vvvvvv===

### Patrimoine documentaire et archivistique

![Une image contenant texte, Appareils électroniques, capture d'écran, Site web Description générée automatiquement](../img/image65.png) Vincent van Gogh, The Letters, 2009 http://www.vangoghletters.org

/** Notes **/

The third type is documentary and archival heritage: archives, manuscripts, correspondence, primary sources. It is the oldest terrain of the digital humanities, since document digitization preceded the modelling of artworks.

The canonical example is the online scholarly edition. Van Gogh, The Letters, put online in 2009 by the Van Gogh Museum, presents the painter's complete correspondence: each letter in its original language, with its transcription, translation, reproduction, annotations, and links between letters, works and people. One can, for example, reconstruct Vincent's library or consult the sketch he draws in the margin of a letter.

This example shows that the digital transforms research methods, and not only access. Digital editions of enriched sources link text, image and annotation. The scholarly apparatus (notes, indexes, concordances) becomes a queryable infrastructure. The footnote is no longer one-way: it is a link that can be followed in both directions, and at large scale.

===vvvvvv===
<!-- .slide:
data-background-iframe="http://www.vangoghletters.org" data-background-interactive class="stack"
-->
===vvvvvv===

### Patrimoine numérique natif

![Une image contenant texte, ordinateur, fournitures de bureau, intérieur Description générée automatiquement](../img/image10.png) Guez, Emmanuel. 2019. « La conservation-restauration des arts numériques en résumé(s) ».

/** Notes **/

The fourth type is born-digital heritage, which differs from digitized heritage: digital art, variable works, interactive installations, video games, websites, software.

This heritage no longer has a stable support. A video installation exists through hardware and software components that become obsolete: a projector discontinued by its manufacturer, a codec that has disappeared, an operating system that is no longer maintained. An online work depends on the server that hosts it.

Conservation theorists, such as Emmanuel Guez here, or the work of the ZKM in Karlsruhe on the restoration of electronic and digital art, draw an essential consequence: to conserve is to document the conditions of existence of the work as much as the object itself. What should be preserved: the code, the machine, the behaviour, the experience? For a variable work, versions, parameters and intention must be documented. What material heritage solves through the object, born-digital heritage must solve through description.

A reflex to keep for your own research: your digital materials (data, scripts, sites) are already born-digital heritage, and it is fragile.

See Guez 2019, and the work of the ZKM (https://zkm.de/en/restoration-of-electronic-and-digital-art).

===vvvvvv===

#### Patrimoines communautaires et autochtones

Srinivasan, Becvar, Boast et Enote. 2010. « Diverse Knowledges and Contact Zones within the Digital Museum ». *Science, Technology, & Human Values* 35 (5).

Coalition for Canadian Digital Heritage Principles (CCDH). 2024.

TK Labels

The Great Lakes Research Alliance for the Study of Aboriginal Arts & Cultures (GRASAC) https://grasac.artsci.utoronto.ca/

/** Notes **/

The fifth type is undoubtedly the most sensitive: community and Indigenous heritage, that is, situated knowledges, community rights and data governance.

The digital can reproduce colonial power relations or, on the contrary, redistribute the authority of description. It reproduces them when an institution digitizes collections built in the colonial period and publishes its own descriptions without consultation, thereby extending the initial act of appropriation. It redistributes them when the community takes back control over cataloguing, conditions of access and description.

The article by Srinivasan, Becvar, Boast and Enote (2010) documents a collaboration with the Zuni community and shows that an object has not one but several ontologies: what it is for the museum is not what it is for the community. The "contact zone" of the digital museum is then a place where these knowledges can coexist rather than crush each other.

In Canada, the question is topical, notably with the principles of the Coalition for Canadian Digital Heritage (2024). The Indigenous dimension is unavoidable. The United Nations Declaration on the Rights of Indigenous Peoples requires free, prior and informed consent for access and reuse. Indigenous data governance principles (CARE, OCAP®) redefine what an "open collection" means.

Traditional Knowledge labels (TK Labels)

GRASAC

Passamaquoddy site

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

Before framing the notion, here is an overview of what the digital humanities concretely do in art history, museology and memory institutions. I group the uses into five major families. These are landmarks; a single project often belongs to several families.

**Digitize and document.** Scientific imaging (multispectral, X-ray, infrared) makes it possible to analyze pigments and see beneath the paint layer. 3D modelling is used to document objects and reconstruct vanished sites. Printed text recognition (OCR) and handwritten text recognition (HTR, for example with Transkribus) make it possible to transcribe and index vast corpora. Examples seen later: Closer to Van Eyck, Notre-Dame, Venice Time Machine.

**Describe and structure.** This means turning sources and collections into data and then structuring them: enriched critical editions (correspondence, sketchbooks) with linked annotations, databases connected by ontologies such as the CIDOC CRM, the semantic web and Linked Open Data (Schema.org, Europeana Data Model, Wikidata). This also includes automatic metadata enrichment. Examples: Van Gogh, The Letters, PENSE, data.bnf.fr.

**Analyze.** Computation makes it possible to process corpora too vast for individual reading. For images: style detection, automatic attribution, recognition of iconographic motifs at scale. For people: modelling networks of artists, collectors and dealers (prosopography), in order to reconstruct circles of sociability. For space: digital mapping to geolocate studios, artists' itineraries, corpora of works. For texts: text mining, named entity detection. Museums also analyze visitor flows, and historians trace the path of the gaze across a work. Examples: Mapping Art Markets, Newspaper Navigator.

**Provide access, mediate, encourage participation.** Dynamic maps, interactive timelines, provenance graphs, virtual exhibitions and immersive visits. On the public side: personalized itineraries, adaptive content, gamification, conversational interfaces for accessibility. On the participation side, there are many crowdsourcing initiatives to tag, transcribe or geolocate (Zooniverse). Examples: Cleveland, MNBAQ, Cooper Hewitt, BAnQ.

**Conserve and sustain.** Long-term archival formats, software emulation, legal deposit of the web, documentation of the conditions of existence of born-digital works, community archives. The questions here are longevity, but also the authority of description: who keeps control? Examples: Digital Benin, community archives.

===vvvvvv===

## Enjeux

/** Notes **/

These projects raise issues. I suggest listing a few of them to give you avenues for reflection in case you use digital tools in your research.

===vvvvvv===

## Enjeu 1 : pérennité

- Obsolescence des formats, des logiciels, des matériels
- Coût du stockage et de la maintenance
- Un fichier n'est pas une conservation

/** Notes **/

First issue: longevity. The finding is harsh: the digital is the most fragile medium ever invented. A four-thousand-year-old Mesopotamian tablet can still be read. A 1991 floppy disk is hard to read. A file in an abandoned proprietary format may not be readable at all.

We distinguish three families of obsolescence: formats (a file becomes unreadable when no software understands it), software (the execution environment disappears) and hardware (nothing remains that can read the physical medium).

The second dimension is cost. Storing is cheap, maintaining is expensive. Migrating formats, replicating copies, checking file integrity and rebuilding interfaces represent continuous human labour, not a one-time expense. 3D digitization is a good example: high capture cost, massive volumes, near-certain format obsolescence, a processing chain to redo every five to ten years.

Conservation is a process, not a state. An institution that digitizes without a longevity plan merely creates a future problem.

===vvvvvv===

## Enjeu 2 : droits et ouverture

- Domaine public, licences (CC0), Open Access
- Ouvrir : pour qui, à quelles conditions, avec quels effets ?
- Réutilisation et IA générative

/** Notes **/

Second issue: rights and openness. Since the 2010s, a powerful movement has encouraged cultural institutions to open their collections: the Rijksmuseum, the Met with its Open Access in 2017, the Smithsonian in 2020, and, for public domain images, CC0 licences by which all rights are waived.

Openness transforms the relationship with the public. Collections are no longer only visitable, they become reusable by Wikipedia, by research, by artists, by companies and by image search engines. Museums that have opened up often observe a feedback effect: traffic, visibility, new collaborations.

However, openness must be read through the critical lenses of the first part. Opening up settles neither the quality of descriptions nor the rights of communities. A collection opened with poor, colonial or lacunary metadata spreads these flaws at scale. Yet this metadata should not be hidden either; rather, its problems must be addressed and repaired.

A useful reference: Hamilton and Saunderson, *Open Licensing for Cultural Heritage* (2017), a pragmatic guide to licences suited to collections.

===vvvvvv===

## Enjeu 3 : éthique, restitution, savoirs situés

![Une image contenant texte, ordinateur, fournitures de bureau, intérieur Description générée automatiquement](../img/rrn.png)

RRN : Reciprocal Research Network, Musée anthropologique UBC https://rrncommunity.org

/** Notes **/

Third issue: ethics, restitution and situated knowledges. In the same wave as GRASAC, the Reciprocal Research Network (RRN) was developed out of the Museum of Anthropology at the University of British Columbia.

Its principle is that of a portal that gathers online Indigenous works scattered across institutions around the world. An object can be physically held in Berlin or New York and documented in Vancouver, in a shared record. The source community, the institutions and the researchers collaborate around the description.

The RRN shows the digital as a tool for reconstituting a dispersed whole, a dispersal that is often the product of colonization. A community separated from its objects can regain documentary access to its entire heritage, wherever it is held.

The critical point is that this leaves open the questions of physical restitution and of the authority of description. An object online is not a restituted object. The digital can soften, defer or accelerate restitution negotiations, but it never replaces them. The authority of description also remains to be negotiated: who writes the record, who validates it, who can correct it?

Here I return to the distinction set out in the first part: reconfiguring is not restoring. The digital shifts power relations, and it is up to us to decide in which direction.

It is important to take an interest in the notion of Digital Labor, articulated from the early 2010s: this invisible work that manifests itself through our digital traces. Its emergence formulates a critique of the heritagization of user-generated content, of the commercial enlistment of the effervescence of the commons, which ends up feeding the profits of industrial players.

===vvvvvv===

## Enjeu 4 : infrastructures et datafication

- Les données patrimoniales sont produites, stockées et partagées par des infrastructures
- Ces infrastructures ne sont pas neutres : elles formatent ce qu'on peut dire

Belteki, Rees et Sichani. 2025. « Datafication and cultural heritage collections data infrastructures ». *Journal of Open Humanities Data*.

/** Notes **/

Fourth issue: infrastructures and datafication. Behind every "online collection" there is a chain: a management system, servers, exchange formats, portals. These infrastructures produce, store and share heritage data, and they are not neutral.

Belteki, Rees and Sichani (2025) show this well: heritage data infrastructures shape what can be said. The catalogue, the database and the portal result from modelling choices, not technical givens. A "culture" field rather than a "nation" field, a single field for the "creator" rather than multiple roles, the presence or absence of a field for source communities: every schema decision is an epistemological decision.

The formula to remember: what has no field has no place. If your database does not provide a field for a piece of information, that information will not exist in the system. It will disappear from the portal, from search, from the national aggregator, and then from the models trained on this data.

Turner (2016), on the computerization of the Smithsonian's catalogues, offers a historical illustration: the technical constraints of the 1960s and 1970s durably shaped what the museum can say about its objects today.

Infrastructure also raises the question of the ecology and materiality of the digital. Storage, computing, AI: it is important to ask about the energy and material cost of your project.

===vvvvvv===

## Enjeu 5 : modélisation et interopérabilité

- Décrire pour que d'autres systèmes puissent comprendre
- Ontologies : CIDOC CRM (ISO 21127), vocabulaires contrôlés
- Standard d'images : IIIF

Doerr, Martin. 2009. « Ontologies for Cultural Heritage ». Bruseker, Carboni et Guillem. 2017. « Cultural Heritage Data Management : The Role of Formal Ontology and CIDOC CRM ».

/** Notes **/

Fifth issue, the most technical, which I will try to make concrete: modelling and interoperability.

To interoperate is to describe in such a way that other systems, and not only humans, can understand. This requires common languages. Three families of tools stand out: ontologies, including the CIDOC CRM (ISO standard 21127), which models the entities of the heritage world (objects, people, events, places, time) and their relations; controlled vocabularies, that is, authority lists and thesauri; and image standards, notably IIIF, which makes it possible to exchange high-resolution images between institutions.

The critical point is that to model is to take a position on what an object, an event, an attribution is. The CIDOC CRM conceives creation as an event that links an actor, an object, a place and a date. This is a philosophical position, not merely a technical schema.

Interoperating indeed requires accepting a common structure, sometimes at the price of local nuances: everything must conform to the common model in order to circulate. But at the same time, it is the only way to make this data usable and findable.

Ask yourself how to publish your work so that it can be used by other people. This is the foundation of science and what allows advances to happen.

===vvvvvv===

## Enjeu 6 : biais, absences et IA

- Ce qui n'est pas numérisé n'existe pas en ligne
- Ce qui n'est pas décrit n'est pas trouvable
- Les modèles d'IA héritent des biais des données

/** Notes **/

And the last issue, which joins some already mentioned.

First statement: what is not digitized does not exist online. Let us remember heritagization: every sorting creates absences. The heritage web inherits these sortings, and adds its own.

Second statement: what is not described cannot be found. A digitized object without metadata is an orphan image, invisible to search. Description is the condition of existence online.

It is important to document uncertainty and gaps; this is part of heritage work: saying what we do not know, signalling silences, criticizing our own data.

Third statement: AI models inherit the biases of the data. An image recognition model or a generative model, trained on a lacunary corpus that overrepresents Western art, male artists and collections that are already well catalogued, will reproduce and amplify these imbalances.

===vvvvvv===

## Conclusion

- Ouvrir une collection ne suffit pas : il faut la décrire, la relier et la maintenir
- Chaque projet fait des choix de modélisation qui déterminent ce qu'on pourra y trouver
- L'IA déplace les questions de responsabilité sur la description
- Les relations entre institutions et équipes de recherche font partie de l'infrastructure

/** Notes **/

Four ideas to take away from this first part.

Opening a collection is not enough: it must also be described, linked and maintained. Every project makes modelling choices, and these choices determine what we will be able to find in it. AI shifts questions of responsibility onto description: who validates, who corrects, who answers? Finally, relations between institutions and research teams are part of the infrastructure, as the case of Venice showed.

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

These are the references I relied on. The first two (Cameron and Kenderdine, Srinivasan and colleagues) are a good theoretical entry point. Belteki, Rees and Sichani and Doerr shed particular light on issues 4 and 5.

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

A community of practice is recognized by its places of discussion (lists, working groups, conferences) and its places of publication. Here are those that concern us most. If you wish to pursue one of these subjects, each is an entry point.

===vvvvvv===

## Laboratoires et groupes de recherche

- DHVLab (2016)
- Digital Art History Research Group, Courtauld Institute of Art (2016)
- Digital art history, Max-Planck-Institut für Kunstgeschichte (2018)
- Institute in Digital Art History, King's College Londres (2018)
- LAB-A, UQAM (2018)
- Ouvroir d'histoire de l'art et de muséologie numériques, Université de Montréal (2021)

/** Notes **/

These laboratories show that digital art history became institutionalized from the mid-2010s. In Montréal, the Ouvroir d'histoire de l'art et de muséologie numériques, founded in 2021, is part of this movement.

===>>>>>>===

## Exemples pratiques dans les GLAM+

**GLAM+** : _Galleries, Libraries, Archives, Museums_  
**+** : Universités, Collections publiques et privées, Centres d'art...

/** Notes **/

Let us now see how these issues manifest concretely. The acronym GLAM stands for galleries, libraries, archives and museums, and the "+", introduced by Maison Mona, as your professor notes, signals that the scope extends to other memory institutions. I will go through libraries, archives and museums, then community projects and the Open GLAM movement. For each case, I invite you to spot which issue is at stake.

For an overview of tools and methods, see Tim Sherratt's GLAM Workbench:

Sherratt, Tim. (2025). GLAM Workbench (version v2.0.0). Zenodo. https://doi.org/10.5281/zenodo.15597489 

https://glam-workbench.net/

===vvvvvv===

# Bibliothèques

===vvvvvv===

BAnQ numérique https://numerique.banq.qc.ca : la porte d'entrée du patrimoine documentaire québécois (2015)

Données ouvertes : jeux de données BAnQ sur le portail Données Québec

/** Notes **/

BAnQ numérique, created in 2015 as part of the Plan culturel numérique du Québec, is the online gateway to Quebec's documentary heritage. It gives free access to millions of documents: newspapers (from 1764 to today), magazines, maps and plans, civil registry records, notarial archives, images, scores, and audio and video recordings.

BAnQ also publishes its datasets on the government portal Données Québec.

Finally, under legal deposit, BAnQ collects the Quebec web. This is born-digital heritage, governed by the Loi sur la Bibliothèque et Archives nationales du Québec. Your own digital publications are already part of it.

===vvvvvv===

Gutenberg, Gallica : deux modèles d'accès massif, deux modèles de description.

/** Notes **/

Two digital libraries, two philosophies of description.

Project Gutenberg was born on July 4, 1971, when Michael Hart typed the United States Declaration of Independence into the mainframe he had access to at the University of Illinois. One format choice defines the project: texts in plain ASCII, readable by any machine. The work relies on volunteers and, since 2000, on Distributed Proofreaders, a proofreading effort spread across many volunteers, which is one of the first examples of crowdsourcing. Text is privileged, at the expense of layout, notes and critical apparatus, which do not lend themselves well to plain text.

Gallica, the BnF's digital library, opened to the public at the end of 1997, with a few thousand texts viewable only in image mode. A new version in 2000 added text mode. The shift to optical character recognition then accompanied mass digitization, from the mid-2000s. Gallica therefore starts from the document as it presents itself, with its layout and its medium, and progressively enriches access to the text.

One privileges the readability and reuse of the text, the other fidelity to the document. These are two choices of description, hence two ways of configuring what can be done with the sources. They recall issue 4: the format is already a decision.

===vvvvvv===

## Newspaper Navigator (Library of Congress)

![alt text](../img/newspapernavigator.png)

Benjamin Charles Germain Lee, Innovator in Residence 2020, LC Labs

/** Notes **/

[TO DO: provide the image ../img/newspapernavigator.png.]

Newspaper Navigator is a project led in 2020 by Benjamin Charles Germain Lee, then "Innovator in Residence" at LC Labs, the Library of Congress's experimentation lab.

- Material: about 16.3 million pages of historical newspapers from Chronicling America, a digitization program run by the Library of Congress and the National Endowment for the Humanities (NEH). These pages are digitized with text recognition (OCR), but the images are not identified in them.
- Method: a machine learning model, trained on annotations by volunteers of the Beyond Words project (2017), extracts photographs, illustrations, maps, comics, cartoons, headlines and advertisements.
- Result: a dataset published in May 2020 and a search interface based on visual similarity. One can search for "photos that look like this one", and not only by keywords. The images are in the public domain.

It is a fine example of crowdsourcing serving machine learning: the volunteers' work becomes the model's training set, and the result is unprecedented access to the visual culture of the American press.

The critical point: Lee himself publishes a "data archaeology" (*Compounded Mediation*, DHQ) that shows how the printed page is transformed, decontextualized and biased at each step of the chain: digitization, cropping, recognition, classification. The researcher who designs the tool documents its limits with lucidity, which corresponds exactly to the stance evoked in issue 6.

**Question**: when an AI model describes a collection, who is responsible for the errors and biases of the metadata produced?

===vvvvvv===

## data.bnf.fr (Bibliothèque nationale de France)

![alt text](../img/databnf.png)

En ligne depuis 2011

/** Notes **/

[TO DO: provide the image ../img/databnf.png.]

- Principle: gather data from several systems (the general catalogue in MARC, archives and manuscripts in EAD, Gallica) and turn it into pages and structured data linked together.
- Identifiers and authority files are the basis of the system.
- The data is distributed in RDF under an open licence (Licence ouverte), with APIs and a SPARQL endpoint. The BnF organizes an annual hackathon.

Link with the first part: this is a concrete example of modelling and interoperability (issue 5).

**Question**: what do we gain and what do we lose when we move from the "record" to the "data"?

===vvvvvv===

### Archives

===vvvvvv===

#### Venice Time Machine

![alt text](../img/venicetm.png)

EPFL, Université Ca' Foscari, Archivio di Stato di Venezia (depuis 2013)
https://edu.ge.ch/site/ressources-enseignement-histoire/non-classe/venice-time-machine/

/** Notes **/

- Objective: to turn about 80 km of archival documents, covering a thousand years of Venetian history, into an open information system.
- Set-up: a digitization chain installed in the Archives, a method of digitization, metadata and annotation defined with the archivists, and handwriting recognition tools.
- Principle: images distributed under an open licence; digitized documents returned to the Archives for their preservation.
- First results announced in 2017: access to hundreds of thousands of digitized documents.

Critical point: in September 2019, the collaboration between EPFL and the Venice Archives was temporarily suspended (statement by the Time Machine organization). A large-scale project depends as much on institutional relations as on technologies.

===vvvvvv===

#### PENSE : sources enrichies

![Une image contenant texte, capture d'écran, Police, conception Description générée automatiquement](../img/image66.png) PENSE Plateforme d'édition numérique de sources enrichies https://pense.inha.fr

/** Notes **/

PENSE is a platform for publishing sources in art history with their annotations. The contrast with Venice is instructive: here, the scale is modest, the edition is scholarly and the description is fine-grained. This project illustrates the enriched sources model mentioned with Van Gogh, The Letters.

===vvvvvv===

#### Autres exemples

- **Census of Antique Works of Art and Architecture Known to the Renaissance** : des fiches cartonnées à la base de données (années 1980)
- **Mapping Art Markets in Europe 1500-1800** : cartographier des données de vente
- **Van Gogh, The Letters** et **Blake Archive** : éditions numériques de sources
- **ResearchSpace** (Late Hokusai) : plateforme de recherche en données liées

/** Notes **/

We already came across the Census in the introduction: index cards at the outset, a database from the 1980s, online today. It is one of the oldest scholarly art history databases still alive, which shows that longevity is possible when a community carries the project.

Mapping Art Markets in Europe 1500-1800 belongs to quantitative art history: mapping sales and circulation data to understand the early modern art market. The digital serves there as an instrument of economic and spatial analysis.

Van Gogh, The Letters and the Blake Archive are the two classic references for digital editions of sources, one for letters, the other for Blake's illustrated manuscripts.

ResearchSpace, with the Late Hokusai project, is a research platform based on linked data. It puts into practice the CIDOC CRM we talked about, to link Hokusai's works, archives and places of production.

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

- **1992**: in France, the Joconde database on Minitel (3614 Joconde) holds more than 120,000 descriptions of paintings, drawings and prints from more than 60 museums.
- **End of 1994**: about twenty museums have a website; more than 70 in February 1995, more than 130 in May, more than 200 in early 1996. The year 1996 is a tipping point: all Canadian national museums and most provincial museums are online.
- **1994**: the Musée des Arts et Métiers moves onto the web, and the exhibition *Le Siècle des Lumières dans les musées de France* (Ministry of Culture, INRIA) offers an educational dimension and the idea of a virtual museum.
- **2004-2008**: emergence of the social web.

These beginnings often happen without qualified staff, with frequent recourse to service providers and free software to ensure continuity. Institutional support comes from the Direction des musées de France, the RMN and the government plan of 1998 for the information society.

Note the interface choice that researchers call the *generous interface*: an interface that immediately exposes the richness of the collection and shows objects and their relations from the home page, instead of an empty search box. It does not ask users what they are looking for, it shows them what exists.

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

The Louvre case lets us follow thirty years of evolution: from showcase to service (ticketing, shop), then to the exhaustive catalogue.

Three moments deserve emphasis. In 1994, it is an independent site, Web-Louvre, that pushes the museum to occupy the web: the initiative comes from outside. In 2000, online visits equal physical visits, which changes the status of the site, no longer an accessory. Finally, in 2021, collections.louvre.fr opens more than 480,000 records, reserves included, making visible what had never been.

The closure of the "communauté Louvre" in 2011 is a reminder that participatory platforms are also subject to the issue of longevity.

The redesign project, called Cim@ise, is documented by Myriam Prot (Louvre internet department) in a paper at ICHIM 2003. It was born from the growth crisis of 2000: a partner, Andersen Consulting (later Accenture), offered skills-based sponsorship and carried out a feasibility study between September 2000 and May 2001. Funding was concluded in 2002 through a three-way sponsorship: 4 million euros in cash from Crédit Lyonnais over five years, consulting support from Accenture and the software platform of Blue Martini, with its maintenance. The site, announced for the end of 2004, was launched in June 2005.

Note the institutional choice: the museum entrusts the technical realization to service providers, but keeps the design of services and the writing of content, across all its professions. According to the same source, the domain name louvre.fr was recovered in 1995 from an engineering school student who had taken it for a personal site, which led the museum to create its own site.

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

This is the first website of the National Gallery of Canada, as the Wayback Machine preserved it in December 1996. This year is, as we saw, a tipping point in Canada: all national museums and most provincial museums are then online. The capture shows what an online museum showcase was at the time, which can be compared with the Louvre example.

It also reminds us that we know these sites only because an actor outside the museums, the Internet Archive, preserved them. Born-digital heritage often depends on infrastructures that do not belong to the institutions concerned, which refers back to issue 1.

===vvvvvv===

## Digital Benin

![Digital Benin](../img/image38.png) ![Digital Benin](../img/image39.png)

Digital Benin, Reconnecting Royal Art Treasures, 2022 https://digitalbenin.org

/** Notes **/

Digital Benin (2022) takes place in a specific historical context. In 1897, a British punitive expedition looted the Kingdom of Benin, located today in Nigeria, and dispersed the royal bronzes among museums in Europe and North America. It is one of the emblematic cases of current restitution claims.

The platform brings together online the objects scattered across more than 130 institutions worldwide, even though none of these objects has been restituted. Unable to gather the objects, a documentary meeting place is built. Each object is documented from the descriptions of all the institutions that hold it, and from the knowledge of Beninese specialists and the royal court. The catalogue integrates names, inscriptions and narratives in the Edo language.

This case extends what we saw with the RRN in issue 3: a documented object is not a restituted object, but the description can be shared differently.

===vvvvvv===

#### Agent conversationnel du MNBAQ

![4e232d6b2eb78f8eeee5f739c2b2b2b2?v=5](../img/image16.jpeg)
Agent conversationnel du MNBAQ

/** Notes **/

The Musée national des beaux-arts du Québec deployed a conversational agent designed by the French start-up Ask Mona, as part of its Incubateur d'innovations muséales. After a pilot phase in summer 2023 on about ten works, the system now covers nearly fifty, with a voice option. Visitors can question the agent about a work or confide their emotions to it.

The announced principle is that the answers rely on content produced by the museum, and not on the open web. The advantages put forward are inclusion (asking questions at one's own pace, without embarrassment), personalization (content that is easy to read or adapted for children) and availability without staff presence.

The provider claims that the time spent in front of a work would go from a few seconds to several minutes. This is a commercial claim, to be read with caution in the absence of independent evaluation.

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

The Cleveland Museum of Art illustrates a shift from the platform to the galleries, then to data. Gallery One is an interactive space opened to members in December 2012 and to the public on January 21, 2013, with the Collection Wall, a touch wall about twelve metres long displaying thousands of works from the collection, and the ArtLens application. The Open Access program was launched on January 23, 2019: about 30,000 images of public domain works were released under CC0, with an API, and metadata was published for more than 61,000 works. The museum thus moves from interpretation in the galleries to the publication of its data.

For the date of Gallery One, remember 2012-2013: 2012 for the opening to members, 2013 for the opening to the public.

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

Gallery One is a digital mediation space installed near the museum's main entrance, designed with the agency Local Projects. It brings together several devices: the Collection Wall, a touch wall that displays several thousand works from the collection; Studio Play, a space for children; a series of touch screens (the "lenses"); and ArtLens, the application that connects the gallery to the museum's rooms. One of the devices, "Make a Face", uses facial recognition to match the visitor's expression with one of 189 works in the collection.

The project is led by Jane Alexander, the museum's chief information officer, with Caroline Goeser for education and interpretation. It aims to make art more accessible to visitors who do not feel comfortable in a traditional gallery. The museum also presented it as a testbed for its digital strategy.

On the slide, I would replace "augmented reality" with a more accurate description: touch screens, collection wall, facial recognition and mobile application. I have not verified the claim about increased attendance. It should be sourced or removed.

To go further: the article "Transforming the Art Museum Experience: Gallery One" (Museums and the Web 2013), cited below, and the video.

[https://youtu.be/wwVj0beF0g4](https://youtu.be/wwVj0beF0g4)

Transforming the Art Museum Experience: Gallery One, [http://mw2013.museumsandtheweb.com/paper/transforming-the-art-museum-experience-gallery-one-2/](http://mw2013.museumsandtheweb.com/paper/transforming-the-art-museum-experience-gallery-one-2/)

===vvvvvv===

![img](../img/image22.png)

/** Notes **/

Series of images of Gallery One and ArtLens: I let them scroll by while briefly commenting on the Collection Wall, Studio Play, the touch screens and the application. [To adjust according to what the images show.]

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

![img](../img/image27.png) Application Programming Interface (API) Cooper Hewitt, Smithsonian Design Museum Projet dirigé par Sebastian Chan

/** Notes **/

[See the note on the "Cooper Hewitt" slide below. image27 appears twice: these slides should be merged or reordered.]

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

## Cooper Hewitt 

![img](../img/image27.png) Application Programming Interface (API) Cooper Hewitt, Smithsonian Design Museum Projet dirigé par Sebastian Chan

/** Notes **/

The Cooper Hewitt, Smithsonian Design Museum offers an example of a museum that treats its collection as infrastructure. Sebastian Chan leads digital and emerging media there, and the Cooper Hewitt Labs team, created in 2012, documents its work publicly. As early as 2012, the museum opened an alpha version of an API to its collections. The metadata is now published under CC0, with a code repository on GitHub. Others can thus build uses that the institution had not foreseen.

The museum reopened in December 2014 after its renovation, with a connected stylus that allows visitors to collect works during the visit. The API also feeds devices in the galleries, such as the Immersion Room, which projects archival wallpapers onto the walls. In 2016, the museum announced it had digitized its entire collection in eighteen months.

To be set against Cleveland: here, data openness is conceived as a service for developers, and not only for the public.



===vvvvvv===

## Harvard Art Museums

![4e232d6b2eb78f8eeee5f739c2b2b2b2?v=5](../img/harvard.jpeg)
https://ai.harvardartmuseums.org/about

/** Notes **/

The Harvard Art Museums offer two examples of the relationship between museum and machine learning.

First, the automatic tagging of images, led by Jeff Steward, director of digital infrastructure and emerging technologies. For more than ten years, according to the museum, images have been submitted to several commercial computer vision services (Microsoft, Google Vision, Clarifai, Imagga, then others, including language models). The annotations produced are published in the API and on a dedicated site, the AI Explorer, alongside the descriptions written by art historians. According to the abstract of a paper by Steward at MCN 2026, more than 500,000 images have been processed and more than 120 million annotations produced. The announced principle is to let the machine look at the collection as if it were entering a museum for the first time, without training in art history, which makes it more accessible to non-specialists. The services, moreover, diverge strongly from one another, and the museum makes these divergences an object of study.

The machine's annotations do not replace human descriptions; they are published alongside them, with their origin. The question remains: who validates, and according to what vocabulary?

Second, Curatorial A(i)gents, an exhibition by metaLAB (Harvard) presented in the museum's Lightbox Gallery from March 1 to May 15, 2022. It brings together about ten experiments by artists, designers and researchers, who use the museum's data, accessible through an open API, to explore machine learning in ways that are by turns playful, analytical and critical. The presentation text recalls that the museum is a machine that makes objects interoperable, but also an engine of bias, power and invisibility.

Reference: Schnapp, Steward and metaLAB, "Computer Vision and Cultural Heritage: A Case Study", *Information Design Journal*, December 2022.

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

Display is the ontology we developed at the Ouvroir to describe exhibition hangings (*accrochages*).

===vvvvvv===

#### Distant Viewing Lab

![alt text](../img/imageDistant.png)


/** Notes **/

===vvvvvv===

#### Notre-Dame

![Une image contenant texte, capture d'écran, graphisme, Graphique Description générée automatiquement](../img/image56.png)


/** Notes **/

The Notre-Dame de Paris worksite, after the 2019 fire, is a particularly instructive case. What interests us here is not the spectacular digitization of the cathedral, but a less visible aspect: a complete documentary infrastructure, designed from the outset for the reuse of scientific and restoration data.

The n-dame digital ecosystem was built by the Digital Data working group of the Chantier scientifique Notre-Dame de Paris, bringing together the CNRS and the Ministry of Culture. Coordinated by Livio De Luca at the MAP laboratory (Modèles et simulations pour l'Architecture et le Patrimoine), it brings together 12 research units, relies on 2 consortia of the TGIR Huma-Num and cooperates with 2 international laboratories.

Its ambition sums up several points of the session: to progressively integrate data, information and knowledge from scientific research actors (historians, archaeologists, architects, engineers, physicists, chemists) and restoration actors (project owners, project managers, conservators, restorers). The aim is to make epistemic communities that had never worked together at this scale talk to one another.

The technical chain illustrates our six issues:

- Deposit is done through Esmeralda, a web interface that makes it possible to deposit data on the Huma-Num Box server and to structure metadata according to their nature: documents, photos, 3D models. We find issue 4 here: the metadata structure is a modelling choice, here adapted to each type of production.
- The database is ArcheoGRID, a collaborative tool developed by Archeovision to share, expose and enrich data according to the FAIR principles (Findable, Accessible, Interoperable, Reusable). The interoperability of issue 5 is an explicit requirement there.
- Indexing goes through Opentheso, developed at the Maison de l'Orient et de la Méditerranée. The data is indexed with terms from thesauri defined by the working groups, that is, by the disciplines themselves rather than by a schema imposed from above. Each concept receives a persistent identifier, indispensable for linking the components of the ecosystem.
- For 3D, three tools: an application for manipulating voussoirs (*claveaux*) developed by the Visual Computing Lab (ISTI-CNR) with 3DHOP, for visualization, measurement and collaborative annotation; the Aïoli platform, from the MAP laboratory, which makes it possible to draw areas of interest on 2D images reprojected onto the 3D representation, with free descriptors or descriptors drawn from Opentheso's controlled vocabularies; and the nd-Viewer 3D, which centralizes and spatializes, in a common reference frame, the data on the cathedral produced before and after the fire. Each element remains linked to its metadata, hence to the vocabulary terms that document it, which guarantees its exploitation and traceability.

The lesson to remember: restoration itself becomes a documented heritage event, with an unprecedented level of detail and traceability. The worksite is a production of knowledge, and the digital ecosystem constitutes its memory. The correlation of this data, according to the working group, will bring out new knowledge about the building. This is the thesis of the session: the digital does not copy Notre-Dame, it produces a new object of knowledge.

The case also raises a very concrete question: how can professions that do not use the same words be made to talk to one another? The stonecutter, the structural engineer and the building historian do not describe the same stone in the same way. The n-dame answer is as much institutional as technical: thesauri negotiated by disciplinary groups, shared persistent identifiers, a common spatial reference frame. This is issue 5 in real situations, under time constraints and with exceptional stakes of collective memory.

===vvvvvv===

### Community Digital Archives

https://guides.library.utoronto.ca/c.php?g=250519&p=5254961

Chugach Heritage Archives https://chugachmiutheritagearchive.org/

Genoa Indian School Digital Reconciliation Project https://genoaindianschool.org/home

Huna Heritage Digital Archives http://archives.hunaheritage.org/

![alt text](../img/palestine.png)

/** Notes **/

I end with community digital archives, which take up the question asked at the start of the session: who keeps control of the description? These projects do not all answer in the same way, and the difference is instructive.

The Chugachmiut (Alaska) run a library and archives that belong to the tribal communities of the region. The organization is a non-profit consortium, led by a board made up of one representative from each of the seven communities. Each record invites visitors to share complementary knowledge.

The Huna Heritage Foundation (Hoonah, Alaska) manages digital archives launched in January 2018 on Mukurtu, a free content management system designed for Indigenous communities, which integrates the Traditional Knowledge labels (TK Labels) seen earlier. In 2019, the archive received an award from the Association of Tribal Archives, Libraries, and Museums.

The Genoa Indian School Digital Reconciliation Project follows another model. It is led by the University of Nebraska-Lincoln, with an advisory board of Indigenous leaders and descendants. It digitizes federal records on an Indigenous boarding school (1884-1934) to make them accessible to the families and nations concerned. The initiative is academic, and the community advises.

Comparing these three cases lets us ask the question: community governance, collaboration, or institutional project with consultation? This echoes the discussion question in the section on Indigenous heritage.

The last slide presents Palestine Open Maps, launched in 2018 by the collective Visualizing Palestine. The platform makes searchable and downloadable, in Arabic and English, maps from the British Mandate period, georeferenced and openly accessible, with the Arabic names of villages and parcel boundaries. It is a case of counter-mapping: archives produced by a colonial power are reused, outside the institution, to document the state of the territory before 1948. One of the project's participants himself noted the irony of using the former colonizer's maps. The case lends itself to discussion on colonial archives and their reuse by communities.

[To confirm: that the capture "palestine.png" does correspond to Palestine Open Maps.]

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

To close the examples, I situate these projects within two international movements.

Open GLAM was born around 2010, when the Open Knowledge Foundation received funding from the European Commission as part of DM2E (Digitised Manuscripts to Europeana). Creative Commons and the Wikimedia Foundation took part in the discussion from the start. The initiative was relaunched in 2018 under the aegis of Creative Commons, around a declaration on open access to cultural heritage. Its principle is that public cultural data is a common good. The slide's timeline gives the milestones, from CC0 adopted by national libraries to the opening of Europeana and the Rijksmuseum. Several museums also publish their data on GitHub, like the Cooper Hewitt, which we saw.

AI4LAM (Artificial Intelligence for Libraries, Archives and Museums) is an international community born in 2018 from a collaboration between the National Library of Norway and the Stanford University libraries, on the model of the coordination that IIIF made possible. It organizes the Fantastic Futures conference each year, the first edition of which took place in Oslo in 2018, and became a formal organization in December 2025, in London. It advocates a responsible, transparent and user-centred development of AI in heritage institutions. It is the natural extension of issue 6.



===>>>>>>===

## projet Time Machine

![Une image contenant texte, capture d'écran, conception Description générée automatiquement](../img/image85.png) Time Machine Europe https://www.timemachine.eu/about-us/

/** Notes **/

Backup slide, to be used in discussion if the question of large information systems comes up.

The Time Machine project aims to build a collective digital information system that maps the economic, social, cultural and geographical evolution of Europe. Digitization is only the first step, followed by a chain of extraction and modelling.

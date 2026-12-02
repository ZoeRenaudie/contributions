# Documenting Exhibitions — Digital Visual Studies


Presentation 

Changer par prouver que c'est un reseau 
base de données relationnelles
mais surtout un meshwork
donc web sem. 
et finir par à quoi ressemble le rese

My research is part of the Partnership for New Uses of Collections in Art Museums — a collaborative initiative bringing together researchers and museum professionals. 

---

Within that framework, the lab called Ouvroir was created to develop four research projects; you can find their descriptions on our website. The Ouvroir is directed by Emmanuel Château-Dutier and Kristine Tanton, I coordinate the projects. We became a lab, holding events and having other research projects with the CRIHN or Forward Linking (Links).

In this context, I am doing my PhD at the Université de Montréal, in art history and museology under the supervision of emmanuel. I am in my third year of a four-year doctoral programme in Québec.

---

But before all of this, I was a art conservator.  

---

I spent ten years working in contemporary art centres and museums in France, including, for example, being responsible for complex artworks for the opening of Luma Arles, linked to the Luma Westbau in zurich, which some of you may know.

Today I will be presenting some parts of my research and some of the hypotheses I am currently working with. 

---

## Section 1 — The Problem

*3 minutes*

---

Exhibitions are the primary medium of contemporary art. They are how art circulates, how meaning is made, how institutions define themselves. And yet once dismantled, they almost entirely disappear. What survives is fragmentary: a press release, a few installation photographs, a catalogue if you're lucky. That information is sometimes on the institution's website, occasionally linked to collection records if your lucky. But it is scattered, heterogeneous, difficult to consult — every document serving as a silo in its own right.

---

Usually the documentation exists, but it is trapped. Museums hold rich relational databases internally and have excel and word document on servers as loan records, installation histories, conservation reports, technical riders. All of that information exists somewhere. But when an exhibition is presented to the public — on a website, in a catalogue, in an archive — it reappears as a flat list: a selection of works, some images, a wall text. The relational complexity of the institution's own knowledge is most of the time stripped away.

---

**Exhibition** **museum** **archives** **includes** **usually** **:**

- Inventory of exhibited works
- Spatial design & scenography
- Mediation texts
- Technical devices informations
- Loans, contracts, budgets

**The challenge of archives**

- Always dispersed across departments
- Archives are fragmented, sometimes contradictory, hard to gather & interpret

**The digital** **paradox**

- Most documents now born-digital which seems easier (everything recorded, stored, classified)
- But: Emails vanish, Software becomes obsolete, Files not migrated or readable...

---

Let me give you a concrete example. I worked on an exhibition called *Feux pâles* (1992). Already at that level, the documentation is unreliable: the layout we have is not the final installation, because curators almost always make last-minute changes during the hang. And the work list printed in the catalogue is not the correct one as catalogue are often printed before the opening of the show. 

---

Now add another layer of complexity. In 2014, a version of that exhibition was recreated — or interpreted, I should say, because the curator Paul Bernard does not like the word reconstitution, even though it was very close to the original. That version, titled *L'ombre du jaseur d'après Feux pâles*, was presented at the MAMCO in Geneve. Different moment, different space, different institutional context.

Paul had to know precisely which works were shown and how they were arranged. The team consulted the CAPC archives: floor plans, work lists, correspondence, installation photographs. And yet there is no single complete record. The sources contradict each other. You have to cross-reference them, interpret gaps, and make hypotheses. You also have to document your own research process — which sources you consulted, what reasoning you followed, what choices you made and why.

This is also why photographs alone are not sufficient. Displays change during an exhibition: what was photographed on opening day may not reflect what visitors saw a month later. And what matters is not only the final result — it is the curatorial process itself: the successive decisions, the adjustments, the works that were considered and refused. The MAMCO, for instance, included works that had not been loaned for the original 1992 show. That is not an error — it is a curatorial choice. But without a model that can express that distinction, it disappears into the record as if it were simply what happened.

---

So my research try to identify what would be exhibition as data in a conservation/documentation meaning. 

What gets lost is not just data. It is the web of relations that made the exhibition what it was: who negotiated what with whom, how the hang evolved from first proposal to opening night, what the artist refused, what the conservator flagged, whose voice shaped the interpretation, what happened. That web is what I want to recover — without accumulating vast new quantities of data.

------

## Section 2 — Why This Is a Conservation Problem

*2 minutes*

I come to this from conservation-restoration, not from digital humanities, curation or mediation.

Conservation asks: what is this thing, what is its identity, what threatens it, what is it composed of and how do we care for it over time? Applied to exhibitions — which are not only objects but events, networks, processes — those questions become very difficult. An exhibition has no single stable form. It exists across time in multiple versions, iterations, and memories. Its identity is distributed.

Conservation has developed sophisticated methods for paintings, sculptures, and photographs, and has done important work on installation art, performance, and time-based media. It has almost never addressed exhibitions systematically. My research is an attempt to do that — and the tools I need are not the ones conservation has traditionally used. I explore open GLAM+, open source, low tech digital tools but as a museum practice professional. 

------

## Section 3 — The Current State: Relational Databases, APIs, and Silos

*4 minutes*

Let me be concrete about what I learned this past years on the technological landscape in museums.

----

Most museums manage their collections and exhibitions through collection management systems — TMS, MuseumPlus, Adlib, Axiell, or open-source platforms like CollectiveAccess. These are relational databases. They are well-suited to structured records: an artwork has an ID, an artist, a medium, dimensions, a provenance and exhibition history. The relations between tables are defined and effictively queryable.

The problem is that relational databases are designed for stable, well-defined entities. An exhibition is neither. It is a temporary configuration of works, spaces, people, and ideas that changes constantly from conception to opening to touring to institutional memory. A relational schema can record that an exhibition happened, which works were shown, and when. It struggles to capture how the exhibition functioned as a system. 

And here comes what I learned being the silo problem. Information exists, but it is locked inside proprietary systems, in formats that cannot be linked, queried, or reused across institutions. 

You might say: many museums now have APIs. Isn't that the solution? The Rijksmuseum API, the Cooper Hewitt API, the Harvard Art Museums API — these are real, well-documented, and genuinely useful. But an API is not a semantic layer. It exposes the relational database in a queryable format, but the underlying data model remains the same. You get cleaner access to the same silos. The information is still structured around objects, not around the events — the exhibitions — that gave those objects meaning in context.

------

## Section 4 — What the Semantic Web Offers — and Where the Gaps Are

*5 minutes*

[Web semantics refers to the technologies and standards (like RDF, OWL, SKOS) that add machine-readable meaning to web data, enabling computers to understand, link, and reason about information—turning the web into a “web of data” rather than just a “web of documents.” For DH, this means richer data integration, interoperability, and the ability to ask complex questions across diverse cultural, historical, or textual datasets]

The semantic web proposes a genuinely different logic. Instead of storing information in tables and exposing it only through an API, you publish it as linked data — structured descriptions where every entity has a persistent identifier, every relation is named, and the whole forms a graph that can be connected across institutions and queried from outside.

This is not theoretical. Some institutions have already built a semantic layer on top of their relational databases. ResearchSpace at the British Museum is an ambitious example: a semantic layer built over the museum's collection data using CIDOC-CRM, exposing a SPARQL endpoint for research queries. 

Other museums (SFMOMA MOMA TATE) use Wikidata as the most accessible entry point, making cross-institutional queries possible: which exhibitions showed this artist between 1970 and 1990? Which curators worked together across venues?

[principles and technologies of the Semantic Web, such as **RDF (Resource Description Framework)**, **SPARQL (query language)**, and **linked data**, to enable data to be queried, linked, and reused across the web. This makes Wikidata not just a database, but a key component of the Semantic Web ecosystem, allowing for interoperability and integration with other datasets and ontologies]

---

But for my specific problem — documenting exhibitions as complex heritage objects — let me map the ontological landscape more carefully :

**CIDOC-CRM** is the backbone of almost everything serious in semantic heritage. It is a generic, event-oriented ontology designed to describe the life of cultural objects. It includes a class for exhibitions — E7 Activity — but it is very general. It can record that an exhibition happened, who participated, and when. It struggles with contingency, with nuanced participation roles, and with the unstable identity of an itinerant show. **Nicola Carboni's worked form CIDOC CRM on modelling exhibtions. He tested it against two major datasets (the Artl@s BasArt catalogue and the MoMA Exhibition Index) — is the most complete attempt so far to model exhibitions as events rather than containers for objects. It covers temporal duration, spatial extension, mereological structure, participation, contingency, and knowledge sources. But it is for diffusion it does not address the conservation/documentation perspective.

**AAAo** (Art and Architectural Argumentation Ontology) (Big up to SARI ext door) attempts to model what George Bruseker calls "hard historical data": contested, incomplete, multi-sourced information that cannot be reduced to clean triples without losing its meaning. This is crucial for exhibition documentation, where what matters is often precisely what is uncertain or disputed.

**Onto-Exhibit**, developed by Nuria Rodríguez-Ortega's team, addresses the discursive dimension of exhibitions — the curatorial arguments, the interpretive frameworks, the social and rhetorical layers that shape what an exhibition means. It is the closest existing model to what I need on the interpretive side.

The **Display ontology**, developed at the Ouvroir, fills a gap none of these models address: the spatial documentation of exhibition displays — where works were placed, in what configuration, in relation to which other works. I won't go into detail today, but I would be happy to present it separately if there is interest — or you can find more about it if you are coming to Humanistica or DH this year. We are also running an online user study workshop in May, and if any of you would like to take part or simply learn more, please do come and talk to me afterwards.



**EODEM** (Exhibition Object Data Exchange Model) **data exchange standard** developed by the CIDOC Documentation Standards Working Group. It solves a practical logistical problem: museum teams spend days manually copying object data between collection management systems when processing loans. EODEM, built as a LIDO profile, allows that data to be exported and imported automatically. It is genuinely useful — but it is logistical, not documentary. It moves data about objects between institutions; it says nothing about the exhibition as an event, a memory, or a heritage object in its own right. EODEM is precisely the difference between managing an exhibition and documenting one.

What no one has built yet is a model or the link to several different models to integrates all the dimension into a unified framework oriented toward conservation rather than analysis or diffusion alone. A model that asks not only what happened, but what we owe to it, and what we are allowed to let go.

---

I am not creating more data. The data already exists — locked inside museum databases, inaccessible, unconnected, unpublished. The semantic web is not a documentation tool in the accumulation sense. It seems to me more like a way to unlock and connect what institutions already hold, without knowing how to use it.

There is a second approach I have been exploring in practice: documentation built into the making of an exhibition, not applied retroactively to its remains. created on the way by the relational database  Instead of reconstructing after the fact — always partial, always too late. I know have to find who to make those Decisions, negotiations, and hanging choices get recorded as they happen, in a structured format that is already linked data from the start.

------

## Section 5 — Where I Am and What I Need

*4 minutes*

Of what I understand, digital humanities is not only about building tools — it is about critically analysing the tools you use and the choices they encode. That is the spirit in which I approach this research. Semantic web though is really hard to understand, I hope my research could give council to museums interested by the adventure. 

My approach is grounded in pragmatic modelling, as developed by Ciula, Eide, and Marras (2023): models are context-specific, iterative, and situated. They are adjusted through observation and experimentation rather than imposed from above. They preserve complexity instead of smoothing it away.

---

I am actively building my model now, working from the ontological landscape I have just described. What I do not yet have is confirmed case studies — and I will be honest about why: every institutional partnership I had lined up has fallen through. I did not anticipate how difficult it would be to convince museums to open their exhibition archives to this kind of research. I suspect part of the problem is the nature of what I am asking for. I am not interested in one exhibition in particular — I am interested in their practice, their documentation habits, their internal mess. That is a much harder ask than "can I study your Beuys show." It requires institutional trust, staff time, and a willingness to expose processes that were never meant to be visible. 

---

In Switzerland, one example that interests me enormously is the Kunsthalle Bern archive — a century of exhibition history, a carefully designed online interface that visualises exhibitions through document density but also linked and alimented by reserchers visiting, and they have a new Oral Histories project launching in 2026. It is a rare case of an institution that has thought seriously about what an archive is for, not just how to manage it. I am also in conversation with Kunstmuseum Basel and Museum Rietberg. 

I decided to do a little tour of europe, asking institutions to tell me what they are struggling with, where their documentation breaks down, what is working and what is not. 

The mess is the data.

---

Thank you for having me and I am looking forward to your questions. 

## Discussion



Kunstmuseum : as a sensory experience. 

tristan :

conservation between paradigms

data on the artwork

and novart

fetishitinzing

accumulation of data questionable. 
Hide to make interesting. 



Ana zepata. Ming exhibtion : digital provenance project. 
research on provenance lab. 
Ethno musueum : benin bronzes. 
Talk to Eva

Andrew Anderson : semantic web with Rijksmuseum. 
Iacopo Neri. in bruxelles

Mas moca ? in Darmith. 

























**Case studies:** I am looking for institutions or curatorial projects whose exhibition documentation is either exemplary or interestingly broken. I am particularly interested in practices that fall outside the Western European mainstream — feminist, queer, decolonial, indigenous, community-based curatorial work that has had to develop its own archival logics outside institutional channels — because those practices have often invented solutions that mainstream institutions have not needed to think about.

**Technological interlocutors:** I am looking for people who have built with CIDOC-CRM, Linked.art, Wikidata, or related tools in the Open GLAM space, and who can tell me where the models break down in practice. The gap between what an ontology promises and what it actually delivers at the level of implementation is something I can only learn by talking to people who have done it

> *"I know what I am trying to build. I am here partly to find out if it is possible."*

------

## Closing

*2 minutes*

Exhibition documentation is not simply an archiving problem. It is a knowledge system — one capable of making visible the invisible logics of display, the decision-making processes that shaped an exhibition, and the networks of relations that gave it meaning. The challenge is to find tools equal to that complexity.

In practice, museums are struggling to keep up. The tools exist — CIDOC-CRM, Linked.art, SPARQL endpoints, Wikidata pipelines. The standards are there. But most institutions remain unaware that they exist, and even those with institutional will face real obstacles: technical expertise that most museum teams do not have, time that understaffed documentation departments cannot spare, and internal data that is too inconsistent, too undocumented, too messy to be published without significant cleanup that no one has the resources to do.

A data model that ignores these constraints will reproduce the same silences the relational database already produces — just in a more sophisticated format. Whatever model I build has to be implementable by institutions with limited means, not only by those with dedicated digital humanities infrastructure.

The second question is one I want to put to you directly, because I do not yet have an answer. Every ontology encodes an epistemology. CIDOC-CRM encodes a particular — largely Western, institutional, object-oriented — understanding of what cultural heritage is. If I want my model to accommodate genuinely different conceptions of what an exhibition is — a decolonial practice that transmits through oral memory rather than documents, an indigenous approach to knowledge that does not separate object from land from community — forcing those conceptions into CIDOC-CRM risks flattening them.

So: instead of building one master ontology, what if we linked existing ontologies together through explicit mappings, allowing different conceptions to coexist and remain interoperable without being reduced to a common ground? A federated model rather than a unified one. I think this is technically possible — ontology alignment and matching are active research areas. But the hard problem may not be technical at all. It may be whether interoperability always requires enough shared ground to flatten the very differences you are trying to preserve.

That is the question I am bringing into my research. I would very much like to hear what you think.

> *"The question is not which ontology is right. It is whether interoperability requires everyone to agree."*

------



















## OLD 

---

## Section 1 — The problem (3 min)

Exhibitions are the primary medium of contemporary art. They are how art circulates, how meaning is made, how institutions define themselves. And yet once dismantled, they almost entirely disappear. What survives is fragmentary: a press release, some installation photographs, a catalogu if you're lucky. Some basic information are sometimes on the website and sometimes event linked to the artwork in the cms. Every service as documents. hard to consult. 

But there is a second problem, less visible than the first. Even when documentation exists, it is trapped. Museums hold rich relational databases internally to manage the works, if you are lucky it helps with loans, installation records, conservation reports, technical riders. All of that information exists somewhere. But when an exhibition is presented to the public — on a website, in a catalogue, in an archive — it reappears as a silo: a list of works, some images, a wall text. The relational complexity of the institution's own knowledge is stripped out.

What gets lost is not just data. It is the web of relations that made the exhibition what it was: who negotiated what with whom, how the hanging changed from the first proposal to the opening, what the artist refused, what the conservator flagged, whose voice shaped the interpretation, what event o ccured. That web is what I want to recover.

But how to do that without accumulating huge amount of data ?

**Key line:**
*"Museums know more about their exhibitions than they show. The question is whether that knowledge can be made available — to researchers, to the public, to future institutions."*

---

## Section 2 — Why this is a conservation problem (2 min)

**What you say:**
I come to this from conservation-restoration, not from digital humanities. That matters.

Conservation asks: what is this thing, what is its identity, what threatens it, and how do we care for it over time? Applied to exhibitions — which are not objects but events, networks, processes — those questions become very difficult. An exhibition has no single stable form. It exists across time in multiple versions, iterations, and memories. Its identity is distributed.

Conservation has historically answered these questions for paintings, sculptures, photographs. It did a important work on installation, performance and time based media artworks. It has almost never addressed exhibitions systematically. My research is an attempt to do that, and the tools I need are not the ones conservation has traditionally used. They come from the semantic web.

**Key line:**
*"Conservation asks what something is before asking how to keep it. For exhibitions, that first question is still open."*

---

## Section 3 — The current state: relational databases, APIs, and silos (4 min)

**What you say:** Let me be concrete about the technological landscape — and honest about where it already is.

Most museums manage their collections and exhibitions through collection management systems — TMS, MuseumPlus, Adlib, Axiell. Collective access the OpenSource...These are relational databases. They are very good at storing structured records: an artwork has an ID, an artist, a medium, dimensions, provenance, exhibition history. The relations between tables are defined and queryable.

The problem is that relational databases are designed for stable, well-defined entities. An exhibition is neither. It is a temporary configuration of works, spaces, people, and ideas that changes constantly — from conception to opening to touring to memory. A relational schema can record *that* an exhibition happened, *which* works were shown, and *when*. It struggles to record *how* the exhibition worked as a system — the tensions, the decisions, the contingencies that shaped it.

This is the silo problem. Information exists, but it is locked inside proprietary systems, in formats that cannot be linked, queried, or reused across institutions. 

You might say: but many museums now have APIs. Isn't that the solution? The Rijksmuseum API, the Cooper Hewitt API, the Harvard Art Museums API — these are real, well-documented, and genuinely useful. But an API is not a semantic layer. It exposes the relational database in a queryable format, but the data model underneath is still the same. You get cleaner access to the same silos. The information is still structured around objects, not around the events — the exhibitions — that gave those objects meaning in context.

What gets lost is not just data. It is the web of relations that made the exhibition what it was.

**Key line:** *"An API gives you better access to the same silence."* *"The data exists. It just can't talk to anyone."*

------

## Section 4 — What the semantic web actually offers — and where the gaps are (5 min)

**What you say:** The semantic web proposes a genuinely different logic. Instead of storing information in tables and exposing it through an API, you publish it as linked data — structured descriptions where every entity has a persistent identifier, every relation is named, and the whole thing forms a graph that can be connected across institutions and queried from the outside.

This is not theoretical. Some institutions have already built a semantic layer on top of their relational databases. **ResearchSpace** at the British Museum is the most ambitious example: a semantic layer built over the museum's collection data using CIDOC-CRM, exposing a SPARQL endpoint for research queries. The relational database stays in place for internal management; ResearchSpace maps it to RDF triples. **Wikidata** is the most accessible entry point — some museums have already published exhibition data there, making cross-institutional queries possible: which exhibitions showed this artist between 1970 and 1990? Which curators worked together across venues?

But for my specific problem — documenting exhibitions as complex heritage objects — I need to map the ontological landscape more carefully. And that landscape has real gaps.

**CIDOC-CRM** is the backbone of almost everything serious in semantic heritage. It is a generic, event-oriented ontology designed to describe the life of cultural objects. It has a class for exhibitions — `E7 Activity` — but it is very generic. It can record that an exhibition happened, who participated, and when. It struggles with contingency (what caused what), with nuanced participation roles, and with the unstable identity of an itinerant show.

More specific work has been done. **AAAo** — the Art and Architectural Argumentation Ontology — attempts to model what George Bruseker calls "hard historical data": contested, incomplete, multi-sourced information that cannot be reduced to clean triples without losing its meaning. This is crucial for exhibition documentation, where what matters is often precisely what is uncertain or disputed.

**Onto-Exhibit**, developed by Nuria Rodríguez-Ortega's team, addresses the discursive dimension of exhibitions — the curatorial arguments, the interpretive frameworks, the social and rhetorical layers that shape what an exhibition means. It is the closest existing model to what I need on the interpretive side.

**The Display ontology**, developed at the Ouvroir de littérature muséale at my own institution, fills a gap none of these address: the spatial documentation of exhibition hangs — where works were placed, in what configuration, in relation to what other works. Before Display, there was no formal model for this at all.

And most recently, **Nicola Carboni** —  wasbased in Geneva, working with Béatrice Joyeux-Prunel — has published an ontological model specifically for art exhibitions, built on CIDOC-CRM, tested against two major datasets: the Artl@s BasArt catalogue database and the MoMA Exhibition Index. His model covers temporal duration, spatial extension, mereological structure, participation, contingency, and knowledge sources. It is the most complete attempt so far to model exhibitions as events, not just as containers for objects. BUT ? 

There is also **EODEM** — the Exhibition Object Data Exchange Model, developed by a CIDOC working group — which solves a very practical problem: museum teams spend days manually copying object data from one collection management system to another when processing loans. EODEM, built as a LIDO profile, allows that data to be exported and imported automatically. It is a genuinely useful tool. But it is logistical, not documentary. It moves data about objects between institutions — it says nothing about the exhibition as an event, a memory, or a heritage object in its own right. EODEM is precisely the difference between *managing* an exhibition and *documenting* one.

So the landscape looks like this — and I want to be precise because this is where my research situates itself:

- **CIDOC-CRM** → generic event model, life of objects ✓ / exhibition production ✗
- **AAAo** → hard historical data, uncertainty ✓ / exhibition-specific ✗
- **Onto-Exhibit** → discursive dimension ✓ / spatial, temporal, production ✗
- **Display** → spatial hanging documentation ✓ / temporality, production ✗
- **Carboni** → exhibitions as events, participation, itinerancy ✓ / conservation perspective, ethics, production history, marginalised practices ✗
- **EODEM** → object data exchange for loans ✓ / exhibition as event, memory, heritage ✗

What nobody has built yet is a model that integrates these dimensions — spatial, discursive, temporal, relational — into a unified framework oriented toward *conservation*, not just analysis ou diffusion #TRAD. A model that asks not only what happened, but what we owe to it, and what we are allowed to let go.

Which brings me to something perhaps counterintuitive for a digital humanities audience: I am not trying to build a system that captures everything. More data is not the goal. Some exhibitions chose to disappear. Some practices resist the archive by design. I think a good documentary model needs to know what it is letting go — and why.

I am not creating more data. The data already exists — locked inside museum databases, inaccessible, unconnected, unpublished. The semantic web is not a documentation tool in the accumulation sense. It seems to me li a way to unlock and connect what institutions already hold without knowing how to use it.

But there is a second approach I have been testing in practice: documentation built into the making of an exhibition, not applied to its remains. Instead of reconstructing after the fact — always partial, always too late — you work with curatorial teams during production. The decisions, the negotiations, the hanging choices get recorded as they happen, in a structured format that is already linked data from the start.

*And for exhibitions that don't yet exist — I want to build documentation into the making, not onto the remains.*

**Key line:** *"Every ontology is a theory of what matters. Mine has to be honest about what it doesn't capture."*

---

## Section 5 — Where I am and what I need (4 min)

**What you say:** 

Dh is about doing reasearch analysing the tools you use. 

- Mapping the existing landscape: tools, ontologies, institutional projects
  Still learn about technology. ​
- No working model yet. No confirmed case studies yet.
- In Switzerland this week: Kunsthalle Bern (active archive, Oral Histories 2026), Kunstmuseum Basel, Museum Rietberg...
- Looking for: institutions that can tell me what they're struggling with : the mess is the data
- Looking for: people who have built with CIDOC-CRM, Linked.art, Wikidata, where do the models break in practice?
- SARI is an infrastructure I would very much like to be in conversation with
- 

I am in the phase of mapping the existing landscape — which tools exist, which ontologies cover which aspects of the problem, which institutional projects are moving in useful directions. I do not yet have a working model. I do not yet have confirmed case studies.

I am in Switzerland this week precisely for this reason. One example that interests me enormously is the Kunsthalle Bern archive — a century of exhibition history, a carefully designed online interface that visualises exhibitions through document density, and a new Oral Histories project launching this year. It is a rare case where an institution has thought seriously about what an archive is *for*, not just how to manage it.

Inspired by **pragmatic** **modelling** (Ciula, Eide & Marras, 2023):

- Models are **context-specific**, iterative, situated
- Adjusted through observation & experimentation
- Preserve complexity instead of oversimplifying

My approach is grounded in pragmatic inquiry and modelling — I start from concrete situations, from problems that institutions actually face, and build from there. Which means what I am looking for is not a finished exhibition to study from the outside. I am interested in practices and processes. I need institutions to tell me what they are struggling with, what is working, where their documentation breaks down. The mess is the data.

Concretely, I am looking for two things.

First, **case studies** — institutions or curatorial projects whose exhibition documentation is either exemplary or interestingly broken. I am particularly interested in practices that fall outside the Western European mainstream: feminist, queer, decolonial, indigenous, community-based curatorial work that has had to develop its own archival logics outside institutional channels — because those practices have often invented solutions that mainstream institutions haven't needed to think about.

Second, **technological interlocutors** — people who have built things with CIDOC-CRM, Linked.art, Wikidata, or related tools in the Open GLAM space, and who can tell me where the models break down in practice. The gap between what an ontology promises and what it actually delivers at the level of implementation is something I can only learn by talking to people who have done it. SARI ?

**Key line:** *"I know what I am trying to build. I am here partly to find out if it is possible."*

---

## Closing (2 min)

**What you say:** 

- Exhibition documentation = not just archives, but a knowledge system revealing:

Invisible logics of display

Decision-making processes

Networks of relations

- Challenges of documentation → digital tools offer partial solutions
- Alternative to fragile 3D reconstructions:

Rigorous yet flexible modelling

Based on explicit ontologies

Embracing uncertainty as part of historical knowledge

- Pragmatic, situated modelling → captures performativity, indeterminacy, and processual character of exhibitions
- Thank you for listening
- 

In practice, art museums are struggling to keep up. The tools exist — CIDOC-CRM, Linked.art, SPARQL endpoints, Wikidata pipelines. The standards are there but practician don't know they exist. Most museum still rely on excel and word as digital tool. Implementing them requires technical expertise that most museum teams don't have, time that understaffed documentation departments can't spare, and institutional priority that rarely reaches the archive. And even when the will is there, the internal data is often too messy, too inconsistent, too undocumented to be published without significant cleanup work that nobody has the resources to do. 

A data model that ignores this will reproduce the same silences the relational database already produces, just in a more sophisticated format.

So there is a real gap — not between what the semantic web promises and what it can theoretically deliver, but between what it can deliver and what museums can actually implement. The most sophisticated ontological model in the world is useless if the people who hold the data can't use it. That is a constraint my research has to take seriously — whatever model I build has to be implementable by institutions with limited means, not just by institutions with dedicated digital humanities teams.

The second question is the one I want to put to you directly, because I don't know the answer yet.

Every ontology encodes an epistemology. CIDOC-CRM encodes a particular — largely Western, institutional, object-oriented — understanding of what cultural heritage is. If I want my model to accommodate genuinely different conceptions of what an exhibition is — a decolonial practice that transmits through oral memory rather than documents, an indigenous approach to knowledge that doesn't separate object from land from community — forcing those conceptions into CIDOC-CRM will flatten them.

So: **instead of building one master ontology, what if we linked existing ontologies together through explicit mappings — allowing different conceptions to coexist and remain interoperable without being reduced to a common ground?** A federated model rather than a unified one.

I think this is technically possible. Ontology alignment and matching are active research areas. But I suspect the hard problem is not technical — it is whether interoperability always requires enough shared ground to flatten the very differences you are trying to preserve.

That is the question I am bringing into my research. I would love to hear what you think.

il faut que la bdd fonctionne bien ? Voir prpjet bern
interface importance

**Key line:** *"The question is not which ontology is right. It is whether interoperability requires everyone to agree."*

Key phrases

- *"Museums know more about their exhibitions than they show."*
- *"Conservation asks what something is before asking how to keep it."*
- *"The data exists. It just can't talk to anyone."*
- *"The semantic web doesn't just store information differently. It changes what questions you can ask."*
- *"I know what I am trying to build. I am here partly to find out if it is possible."*

## Likely questions — prepare for these

**"Why not just use Wikidata directly?"**
→ Wikidata is a great entry point but too generic for exhibition documentation. Its data model cannot express the production history of an exhibition, the contested identity of an itinerant show, or the difference between what was planned and what was installed. I need something more expressive — built on CRM, probably, with domain-specific extensions.

**"Have you looked at Linked.art?"**
→ Yes — it is the most practically oriented approach. Its constraint is deliberate interoperability, which means it sacrifices expressivity. I am trying to understand where that trade-off sits for my specific problem.

**"What about museums that are already publishing to Wikidata — like the Smithsonian or the Rijksmuseum?"**
→ These are exactly the cases I want to study. They tell us what happens when you actually try to publish exhibition data as linked data at institutional scale — what gets lost, what gets simplified, what the team decides is not worth the effort to model.

**"How do you handle the politics of who decides what gets documented?"**
→ That is the central ethical question of the project. My answer is that the model has to make its own choices visible — not just what it captures, but who decided to capture it, with what resources, from what institutional position. Documentation is never neutral, and a model that pretends otherwise is reproducing the problem it claims to solve.

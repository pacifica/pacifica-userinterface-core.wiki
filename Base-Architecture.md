Base Architecture is all the configuration and functionality that will be available but maybe not enabled from all potential UIs built from pacifica-userinterface-core.

## Core Modules

## Contributed Modules

### SEO

## Vocabularies
### Crossing ALL content
- [ ] **Category** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for ALL content.
- [ ] **Tags** - An uncontrolled multi-select flat vocabulary that allows a free tagging system for ALL content.
### Limited to specific content types
- [ ] **Dataset Type** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for Dataset content.
- [ ] **Project Type** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for Project content.
- [ ] **Person Type** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for Person content.
- [ ] **Person Expertise** - An uncontrolled multi-select flat vocabulary that allows a free tagging system for Person content.
- [ ] **Organization Type** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for Organization content.
- [ ] **Publication Type** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for Publication content.
- [ ] **Data Source Type** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for Data Source content.
- [ ] **Software Type** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for Software content.
- [ ] **Resource Type** - A controlled multi-select hierarchal vocabulary (ontology) that provides a framework for Resource content.

## Content Types - All fields are required unless marked as optional
- [ ] **Dataset** - Title, Summary, Image, DOI, Projects(entity ref), Persons(entity ref), Organizations(entity ref), Publications(entity ref), Data Source(entity ref), Software(entity ref), Resource(entity ref), Category(Voc), Tags(Voc), Files(refs to Pacifica files)
- [ ] **Project** - Title, Summary, Image, DOI, Datasets(entity ref), Persons(entity ref), Organizations(entity ref), Publications(entity ref), Data Source(entity ref), Software(entity ref), Resource(entity ref), Category(Voc), Tags(Voc)
- [ ] **Person** - Title, Summary, Image, OrcidID, Datasets(entity ref), Projects(entity ref), Organizations(entity ref), Publications(entity ref), Data Source(entity ref), Software(entity ref), Resource(entity ref), Category(Voc), Tags(Voc)
- [ ] **Organization** - Title, Summary, Image, Datasets(entity ref), Projects(entity ref), Persons(entity ref), Publications(entity ref), Data Source(entity ref), Software(entity ref), Resource(entity ref), Category(Voc), Tags(Voc)
- [ ] **Publication** - Title, Summary, Image, DOI, Datasets(entity ref), Projects(entity ref), Persons(entity ref), Organizations(entity ref), Data Source(entity ref), Software(entity ref), Resource(entity ref), Category(Voc), Tags(Voc)
- [ ] **Data Source** - Title, Summary, Image, DOI, Datasets(entity ref), Projects(entity ref), Persons(entity ref), Organizations(entity ref), Publications(entity ref), Software(entity ref), Resource(entity ref), Category(Voc), Tags(Voc)
- [ ] **Software** - Title, Summary, Image, DOI, Datasets(entity ref), Projects(entity ref), Persons(entity ref), Organizations(entity ref), Publications(entity ref), Data Source(entity ref), Resource(entity ref), Category(Voc), Tags(Voc)
- [ ] **Resource** - Title, Summary, Image, DOI, Datasets(entity ref), Projects(entity ref), Persons(entity ref), Organizations(entity ref), Publications(entity ref), Data Source(entity ref), Software(entity ref), Category(Voc), Tags(Voc)

## Relationships

## Solr
Base Architecture is all the configuration and functionality that will be available but maybe not enabled from all potential UIs built from pacifica-userinterface-core.

## Configuration
### Security

### Performance
- [ ] Caching
- [ ] Advanced CSS/JS aggregation - https://www.drupal.org/project/advagg
- [ ] Image styles

***

## Core Modules
- [ ] Actions
- [ ] Automated Cron
- [ ] BigPipe
- [ ] Block
- [ ] Breakpoint
- [ ] CKEditor
- [ ] Color
- [ ] Contact
- [ ] Content Moderation
- [ ] Contextual Links
- [ ] Custom Block
- [ ] Custom Menu Links
- [ ] Field
- [ ] Field UI
- [ ] Filter
- [ ] Inline Form Errors
- [ ] Internal Dynamic Page Cache
- [ ] Layout Builder
- [ ] Layout Discovery
- [ ] Media
- [ ] Menu UI
- [ ] Node
- [ ] Path
- [ ] Quick Edit
- [ ] RDF
- [ ] Responsive Image
- [ ] Search
- [ ] Syslog
- [ ] System
- [ ] Taxonomy
- [ ] Testing
- [ ] Text Editor
- [ ] Toolbar
- [ ] User
- [ ] Views
- [ ] Views UI
- [ ] Workflows

### CORE (EXPERIMENTAL)
- [ ] Workspaces

### FIELD TYPES
- [ ] Datetime
- [ ] Datetime Range
- [ ] File
- [ ] Image
- [ ] Link
- [ ] Options
- [ ] Telephone
- [ ] Text

### Services
- [ ] JSON:API
- [ ] RESTful Web Services

***

## Contributed Modules
### Utilities
- [ ] Token - https://www.drupal.org/project/token
- [ ] Ctools - https://www.drupal.org/project/ctools
- [ ] Entity Reference Revisions - https://www.drupal.org/project/entity_reference_revisions
- [ ] Paragraphs - https://www.drupal.org/project/paragraphs
- [ ] Field Groups - https://www.drupal.org/project/field_group
- [ ] Webform - https://www.drupal.org/project/webform
- [ ] Google Analytics - https://www.drupal.org/project/google_analytics
- [ ] Entity Browser - https://www.drupal.org/project/entity_browser
- [ ] Inline Entity Form - https://www.drupal.org/project/inline_entity_form

### Security
- [ ] CAPTCHA - https://www.drupal.org/project/captcha
- [ ] reCAPTCHA - http://drupal.org/project/recaptcha

### User Experience UX
- [ ] Better Exposed Filters - https://www.drupal.org/project/better_exposed_filters
- [ ] Views Infinite Scroll - https://www.drupal.org/project/views_infinite_scroll
- [ ] Display Suite - https://www.drupal.org/project/ds

### Administration UX & tools
- [ ] Diff - https://www.drupal.org/project/diff
- [ ] Scheduler - https://www.drupal.org/project/scheduler
- [ ] Views Bulk Operations - https://www.drupal.org/project/views_bulk_operations
- [ ] Admin Toolbar - https://www.drupal.org/project/admin_toolbar

### Fields
- [ ] Address - https://www.drupal.org/project/address

### Search
- [ ] Search API - https://www.drupal.org/project/search_api
- [ ] Search API Solr Search - https://www.drupal.org/project/search_api_solr
- [ ] Facets - https://www.drupal.org/project/facets

### SEO & Accessibility
- [ ] MetaTag - https://www.drupal.org/project/metatag
- [ ] XML Sitemap - https://www.drupal.org/project/xmlsitemap
- [ ] Sitemap - https://www.drupal.org/project/sitemap
- [ ] PathAuto - https://www.drupal.org/project/pathauto
- [ ] Redirect - https://www.drupal.org/project/redirect
- [ ] hRefLang - https://www.drupal.org/project/hreflang
- [ ] Easy Breadcrumbs - https://www.drupal.org/project/easy_breadcrumb
- [ ] linkit - https://www.drupal.org/project/linkit
- [ ] W3c Validator - https://www.drupal.org/project/w3c_validator
- [ ] Search 404 - https://www.drupal.org/project/search404
- [ ] Yoast - https://www.drupal.org/project/yoast_seo

***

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

***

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
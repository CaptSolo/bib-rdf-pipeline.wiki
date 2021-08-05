# bib-rdf-pipeline

This repository contains various scripts and configuration for converting MARC bibliographic records into RDF, for use at the National Library of Finland.

The main component is a conversion pipeline driven by a [Makefile](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/Makefile) that defines rules for realizing the conversion steps using command line tools.

The steps of the conversion are:

1. Start with a file of MARC records in Aleph sequential format
2. Split the file into smaller batches
3. Preprocess using unix tools such as grep and sed, to remove some local peculiarities
* `uniq $< | scripts/filter-duplicates.py | $(UCONV) -x Any-NFC -i | scripts/filter-fennica-repl.py >$@`
  * [scripts/filter-duplicates.py](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/filter-duplicates.py)
  * [scripts/filter-fennica-repl.py](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/filter-fennica-repl.py)
4. Convert to MARCXML and enrich the MARC records, using Catmandu
* `catmandu convert MARC --type ALEPHSEQ to MARC --type XML --fix scripts/filter-marc.fix --fix scripts/strip-personal-info.fix --fix scripts/preprocess-marc.fix --fix scripts/substitute-marc.fix`
  * [scripts/filter-marc.fix](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/filter-marc.fix)
  * [scripts/strip-personal-info.fix](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/strip-personal-info.fix)
  * [scripts/preprocess-marc.fix](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/preprocess-marc.fix)
  * [scripts/substitute-marc.fix](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/substitute-marc.fix)

5. Run the Library of Congress marc2bibframe2 XSLT conversion from MARC to BIBFRAME RDF
* `marc2bibframe2`

6. Convert the BIBFRAME RDF/XML data into N-Triples format and fix up some bad URIs
* `riot` (convert RDF/XML into N-Triples)
* [scripts/rewrite-uris.py](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/rewrite-uris.py)
* [scripts/filter-bad-ntriples.py](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/filter-bad-ntriples.py) (outputs errors to a log file)

7. Calculate work keys (e.g. author+title combination) used later for merging data about the same creative work
* [sparql/create-work-keys.rq](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/sparql/create-work-keys.rq)

8. Convert the BIBFRAME data into Schema.org RDF in N-Triples format
* [sparql/bf-to-schema.rq](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/sparql/bf-to-schema.rq)
* scripts/filter-bad-ntriples.py

9. Reconcile entities in the Schema.org data against external sources (e.g. YSA/YSO, Corporate names authority, RDA vocabularies)
* [sparql/reconcile.rq](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/sparql/reconcile.rq)
  * refdata/iso639-1-2-mapping.nt
  * refdata/RDACarrierType.nt
  * refdata/RDAContentType.nt
  * refdata/RDAMediaType.nt
  * refdata/cn-labels.nt

10. Merge the Schema.org data about the same works
* [scripts/create-merge-transformations.py](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/scripts/create-merge-transformations.py)
* [sparql/merge.rq](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/sparql/merge.rq)
  * refdata/*-work-transformations.nt
11. Calculate agent keys used for merging data about the same agent (person or organization)
* [sparql/create-agent-keys.rq](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/sparql/create-agent-keys.rq)

12. Merge the agents based on agent keys
* [sparql/merge.rq](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/sparql/merge.rq)
  * refdata/*-agent-transformations.nt

13. Convert the raw Schema.org data to HDT format so the full data set can be queried with SPARQL from the command line
* `rdf2hdt`

14. Consolidate the data by e.g. rewriting URIs and moving subjects into the original work
* [sparql/consolidate-works.rq](https://github.com/CaptSolo/bib-rdf-pipeline/blob/master/sparql/consolidate-works.rq)

15. Convert the consolidated data to HDT
16. ??? (TBD)
17. Profit!

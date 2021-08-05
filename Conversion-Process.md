# bib-rdf-pipeline

This repository contains various scripts and configuration for converting MARC bibliographic records into RDF, for use at the National Library of Finland.

The main component is a conversion pipeline driven by a Makefile that defines rules for realizing the conversion steps using command line tools.

The steps of the conversion are:

1. Start with a file of MARC records in Aleph sequential format
2. Split the file into smaller batches
3. Preprocess using unix tools such as grep and sed, to remove some local peculiarities
4. Convert to MARCXML and enrich the MARC records, using Catmandu
5. Run the Library of Congress marc2bibframe2 XSLT conversion from MARC to BIBFRAME RDF
6. Convert the BIBFRAME RDF/XML data into N-Triples format and fix up some bad URIs
7. Calculate work keys (e.g. author+title combination) used later for merging data about the same creative work
8. Convert the BIBFRAME data into Schema.org RDF in N-Triples format
9. Reconcile entities in the Schema.org data against external sources (e.g. YSA/YSO, Corporate names authority, RDA vocabularies)
10. Merge the Schema.org data about the same works
11. Calculate agent keys used for merging data about the same agent (person or organization)
12. Merge the agents based on agent keys
13. Convert the raw Schema.org data to HDT format so the full data set can be queried with SPARQL from the command line
14. Consolidate the data by e.g. rewriting URIs and moving subjects into the original work
15. Convert the consolidated data to HDT
16. ??? (TBD)
17. Profit!

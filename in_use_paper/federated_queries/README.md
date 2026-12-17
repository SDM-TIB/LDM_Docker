# SPARQL Queries used to answer RQ2

## Q1: What is the frequency of datasets per organization?
  ```sparql
  PREFIX dcat: <http://www.w3.org/ns/dcat#>
  PREFIX dcterms: <http://purl.org/dc/terms/>

  SELECT ?org (COUNT(?dataset) AS ?count)
  WHERE {
    ?dataset a dcat:Dataset .
    ?dataset dcterms:publisher ?org .
  }
  GROUP BY ?org
  ```

## Q2: Which datasets contain the keyword "regression" in the description of the dataset?
  ```sparql
  PREFIX dcat: <http://www.w3.org/ns/dcat#>
  PREFIX dcterms: <http://purl.org/dc/terms/>

  SELECT ?dataset
  WHERE {
    ?dataset a dcat:Dataset .
    ?dataset dcterms:description ?description .
    FILTER(CONTAINS(?description, "regression"))
  }
  ```

## Q3: Which datasets are used for the ML task "Computer Vision"?
  ```sparql
  PREFIX dcat: <http://www.w3.org/ns/dcat#>
  PREFIX dcterms: <http://purl.org/dc/terms/>
  PREFIX mls: <http://www.w3.org/ns/mls#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

  SELECT ?dataset_title
  WHERE {
    ?dataset a dcat:Dataset .
    ?dataset dcterms:title ?dataset_title .
    ?dataset mls:task <https://research.tib.eu/ldm/task/TT9> .
  }
  ```

## Q4: What are title, year, and research field label of the papers that describe a dataset?
  ```sparql
  PREFIX orkgc: <http://orkg.org/orkg/class/>
  PREFIX orkgp: <http://orkg.org/orkg/predicate/>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
  PREFIX datacite: <http://purl.org/spar/datacite/>
  PREFIX dcat: <http://www.w3.org/ns/dcat#>

  SELECT DISTINCT ?paper_title ?paper_year ?research_field_label
  WHERE {
    ?dataset a dcat:Dataset .
    ?dataset datacite:isDescribedBy ?paper .
    ?paper a orkgc:Paper .
    ?paper rdfs:label ?paper_title .
    ?paper orkgp:P29 ?paper_year .
    ?paper orkgp:P30 ?research_field .
    ?research_field rdfs:label ?research_field_label .
  }
  ```

## Q5: What is the title of the datasets that are described by papers, also provide title, year, and research field label of these papers?
  ```sparql
  PREFIX dcat: <http://www.w3.org/ns/dcat#>
  PREFIX datacite: <http://purl.org/spar/datacite/>
  PREFIX orkgc: <http://orkg.org/orkg/class/>
  PREFIX orkgp: <http://orkg.org/orkg/predicate/>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
  PREFIX dcterms: <http://purl.org/dc/terms/>

  SELECT DISTINCT ?dataset_title ?paper_title ?paper_year ?research_field_label
  WHERE {
    ?dataset a dcat:Dataset .
    ?dataset datacite:isDescribedBy ?paper .
    ?dataset dcterms:title ?dataset_title .
    ?paper a orkgc:Paper .
    ?paper rdfs:label ?paper_title .
    ?paper orkgp:P29 ?paper_year .
    ?paper orkgp:P30 ?research_field .
    ?research_field rdfs:label ?research_field_label .
  }
  ```

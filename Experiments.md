This is a list of experiments, brief descriptions, and their current best scores compared to manual annotations.

## Experiments

### [Baseline Using EML files](Baseline)

Basic linkipedia entity resolution using the metadata available in the EML files.


|       Date | Key Parameter Values | F-Measure | Precision | Recall |
|------------|----------------------| ----------|-----------|--------|
| 6/8/2016   | topHits: 100; fields: attributeName, attributeLabel, attributeDescription | 0.208     | 0.176     | 0.255  |
| 6/8/2016   | topHits: 100; fields: attributeName, attributeLabel, attributeDescription, unit | 0.208     | 0.176     | 0.255  |
| 6/8/2016   | topHits: 1; fields: attributeName, attributeLabel | 0.200     | 0.263     | 0.161  |
| 6/8/2016   | topHits: 1; fields: attributeName, attributeLabel, attributeDescription | 0.200     | 0.263     | 0.161  |
| 6/8/2016   | topHits: 1; fields: attributeName, attributeLabel, attributeDescription, unit | 0.200     | 0.263     | 0.161  |
| 6/8/2016   | topHits: 1; fields: attributeName, attributeLabel, attributeDescription, entityDescription, unit | 0.183     | 0.237     | 0.149  |
| 6/8/2016   | topHits: 1; fields: entityName, attributeName, attributeLabel, attributeDescription, unit | 0.173     | 0.248     | 0.133  |
| 6/8/2016   | topHits: 1; fields: attributeName, attributeLabel, unit; context: entityDescription, attributeDescription | 0.183     | 0.237     | 0.149  |
| 6/8/2016   | topHits: 1; fields: attributeName, attributeLabel, unit; context: attributeDescription | 0.199     | 0.261     | 0.160  |
| 6/20/2016   | topHits: 1; fields: attributeName, attributeLabel, attributeDefinition | 0.323     | 0.272    | 0.396  |
| 6/22/2016| https://github.com/tetherless-world/linkipedia/wiki/2016-6-26-First-test-after-adding-NER After adding NER|0.30   |0.3347  |0.2759  |


### [Python Ontology Matching](PythonOntologyMatching)

This uses `dataone_ontology_matching.py`, which currently does a cosine similarity between the labels of each source and target class.

|       Date | Key Parameter Values | F-Measure | Precision | Recall |
|------------|----------------------| ----------|-----------|--------|
| 7/20/2016  | maxDistance: 0.7 | 0.409     | 0.376     | 0.449  |
| 8/1/2016   | maxDistance: 1; allPredicates, label expansion | 0.416 | 0.361 | 0.492 |
| 8/1/2016   | maxDistance: 1; allPredicates | 0.415 | 0.360 | 0.490 |
| 8/1/2016   | maxDistance: 0.76; allPredicates, label expansion | 0.434 | 0.421 | 0.449  |
| 8/1/2016   | maxDistance: 0.76; allPredicates; topHits=1 |   0.434 | 0.420 | 0.449 |
| 8/3/2016   | maxDistance: 1; resources; contextSteps:0; allPredicates; topHits:2 |   0.363 | 0.260 | 0.601 |
| 8/3/2016   | maxDistance: 0.76; resources; contextSteps:0; allPredicates; topHits:1 |   0.434 | 0.419 | 0.449 |
| 8/4/2016   | maxDistance: 1; resources; contextSteps:2; allPredicates; topHits:1 | 0.427 | 0.416 | 0.439 |
| 8/4/2016   | maxDistance: 0.76; resources; contextSteps:2; allPredicates; topHits:1 | 0.429 | 0.428 | 0.430 |
| 8/4/2016   | maxDistance: 1; resources; contextSteps:0; allPredicates; topHits:1; lsa | 0.072 | 0.068 | 0.075 |

### [AML Ontology Matching](AML)

This uses AML to match the source and target ontologies.

|       Date |number of dataset | matchers used                          | F-Measure | Precision | Recall |
|------------|------------------|----------------------------------------| ----------|-----------|--------|
| 7/22/2016  | 184              | basic string, multiword, property, tf-idf |    0.07   | 0.06      | 0.09   |

```markdown
### {Name of Experiment}(link to writeup wiki page)

{3-4 sentences describing the approach and why it might be useful to try}

|       Date | Key Parameter Values | F-Measure | Precision | Recall |
|------------|----------------------| ----------|-----------|--------|
| 2016-05-26 | param: value; param: value | 0.5 | 0.25      | 0.75   |
```
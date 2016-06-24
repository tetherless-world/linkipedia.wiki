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
| 6/22/2016| topHits:1;Results for running 500 datasets after adding NER|0.30   |0.3347  |0.2759  |
```markdown
### {First test after NER}(link to writeup wiki page)

{3-4 sentences describing the approach and why it might be useful to try}

Use the following as a template:

```markdown
### {Name of Experiment}(link to writeup wiki page)

{3-4 sentences describing the approach and why it might be useful to try}

|       Date | Key Parameter Values | F-Measure | Precision | Recall |
|------------|----------------------| ----------|-----------|--------|
| 2016-05-26 | param: value; param: value | 0.5 | 0.25      | 0.75   |
```
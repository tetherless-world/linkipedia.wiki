

```turtle
@prefix dcterms: <http://purl.org/dc/terms/>.
@prefix dcat: <http://www.w3.org/ns/dcat#>.
@prefix oa: <http://www.w3.org/ns/oa#>.
@prefix dataset: <https://cn.dataone.org/cn/v2/object/>.
@prefix ecso: <http://purl.dataone.org/odo/ECSO_>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>.

dataset:judithk.1060.2 a dcat:Dataset;
    dcterms:hasPart dataset:judithk.1060.2/t_1_a_1.

<https://cn.dataone.org/cn/v2/object/judithk.1060.2#xpointer(/eml/dataset/dataTable[1]/attributeList/attribute[1])>
  a csvw:Column;
  oa:hasSelector [
    a oa:FragmentSelector;
    dcterms:conformsTo <http://tools.ietf.org/rfc/rfc3023>;
    rdf:value "xpointer(/eml/dataset/dataTable[1]/attributeList/attribute[1])"
  ];
  dcterms:subject ecso:00003412.
```
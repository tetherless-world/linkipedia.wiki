# Part I Q&A for Collective Analysis


1. What is inference analysis? 
Inference analysis takes other entity mentions to determine the semantic relationship at same semantic level for source texts.  

2. What is inputs for inference analysis?
The algorithm only takes entity mentions as input. The older version Linkipedia used comma to add these entities. Ex, George, USA, Revolutionary War. 

3. What is collective analysis? 
Collective analysis combines non-collective ranking results and the document graph to re-rank results. 

4. Why collective inference is important?
The entity mention is too vague to tell without any context. Ex.  George. But when we add George, USA as context restriction, Linkipedia can return the correct results when correct knowledge base and surface form dictionary are provided.

5. What is the relation between inference analysis and collective inference?

Inference analysis is an intermediate step to do collective inference. Collective inference will rerank the non-collective results list consider the semantic relationships at certain inference level.


6. What is the result returned when context is added in query?
The result returned is from collective analysis.

7. What is the better inference level to do collective analysis? 
Sentence level is better than paragraph level. There are many irrelative mentions in paragraph level.   And remember collective analysis will do the re-ranking. 

8. Is collective analysis necessary?
Not really. When the entity mention is clear and knowledge ontologies have enough information, we don’t need collective analysis. If we provide too many useless contexts, the precision will even be lower. 


#Part II Additional Information for Endpoint Service 

Search Service returns the results for only one entity mentions. If other entity mentions are provided. Linkipedia will use this context restriction to narrow down possible range.

Linking Service return the results for all entity mentions based on collective analysis. It will traverse each entity mentions and the results for each are all collective one.

 **Entity Linking Example**
* “Caldwell visits New York Jets after he was
released by the Patriots... The Jets have six
receivers on the roster: Catchery, Coles ...”
* Mentions: Caldwell, New York Jets, Patriots,
Catchery, Coles
– Caldwell → Reche Caldwell (Player at NEP)
– New York Jets → New York Jets (football team)
– Patriots → New England Patriots (football team)
– Catchery → Jerricho Catchery (Player at NYJ)


**Search and Linking Queries from older version**
- All concept mentions are separte by ",":
  * ex. Caldwell,Patriots,New York Jets,...  
 
- Search service only search first concept mention:  
 * Returns result for Caldwell only  
- Linking service will search all concept mentions  











#Part III The improvements can be made

Preprocess depends on data and purpose.	

The very general NER might divide the entity mentions into two parts. A filed specialized NER tool might be helpful.  

How to extract more precise entity mentions from same inference level. Provide too many unrelated mentions in query will compromise the results.



#Part V Methods Description

**Context Analysis:**

The purpose of context analysis is to capture and model the context or semantic of an entity mention.  Without these context, an entity mention will be too ambiguous for us to perform entity linking.  For example, simply given an entity mention "George" without any context, it will be impossible to determine which "George" it refers to.  However, if "George" is presented with context "U.S. president" and "American Revolutionary War", we will be able to disambiguate the "George".  

Optimally, we would like to capture and model the context, if "true relation" is presented in document, however, current state-of-the-art analysis such as semantic-role labeling and dependency parse are either unsuitable for the task, or has relatively unsatisfactory performance for our task.  Therefore, we adopt a "vague relation" approach, where we assume if two entity mention appears in same sentence or same paragraph, the two entities are related.  Using this approach, we can construct a document graph with relatively low cost.


**Collectively Inference:**

In previous non-collective analysis step, we obtain a list of candidate entities for each entity mention and computes salience score for them.  In this step, each entity is evaluated individually.  However, as we discussed in context analysis, to better leverage the context information, we would need to evaluate entity mentions collectively.  In the knowledge base or ontology base, each of these candidate entities is connected with other neighbor entities, these neighbor entities and their relation with the candidate entity represent the important context information of the candidate entity.  Given these context information of the candidate entity and the context information we modeled through our context analysis for the entity mention, we can evaluate these entity mentions simultaneously.  For example, given the sentence that contains the entity mentions "phosphorylating" and "IKK", the context analysis will construct a document graph that connects "phosphorylating" and "IKK".  In the knowledge base, such relation is also captured by our ontologies, therefore, we can analyze "phosphorylating" and "IKK" simultaneously.


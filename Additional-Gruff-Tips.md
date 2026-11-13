This page is for additional tips for using AllegroGraph's Gruff graphic browser. The user is assumed to have done the exercises for loading ontologies into AllegroGraph and running the Materializer reasoner. The current example shows how to link from nodes to URLs and how to order a graph by linking to a node some subset of the nodes have in common and doing a Tree Layout. 

# Define A Property to Link to
OWL instances often have properties with URLs that can be useful to visit when browsing a graph in Gruff. For example, in the People Ontology the `rdfs:isDefinedBy` property points to articles on Wikipedia about the instance. To see this, lost the people ontology into AllegroGraph, run the reeasoner, start Gruff on the people repository and do the following:

1. Choose Global Options → Node Label Predicates → Custom Predicates for Web Pages.
2. Paste this full IRI into the dialog, without quotes or angle brackets: `http://www.w3.org/2000/01/rdf-schema#isDefinedBy` Note, you can add more than one property. For the People Ontology you could also add the property: `https://michaeldebellis.com/people/wikidata`.
3. Accept the dialog. Then hold Ctrl and Shift while left-clicking a node. Gruff will open the URL supplied by that node’s `rdfs:isDefinedBy` property. Left clicking on a node is equivalent to the menu command: `View → Web Interaction → Invoke Web Browser on Node Value`. 

Despite being under “Global Options,” this configuration is remembered per repository. If a node has no matching property, Gruff tries opening the node’s own IRI instead.

To see an example, after doing the steps above go to the Query view in Gruff and paste the following query:
```
PREFIX owl:  <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX :  <https://michaeldebellis.com/people/>
SELECT DISTINCT * 
WHERE {?person :has_pet ?pet.}
```

If you run this query and then do **Create Visual Graph**, you should see a graph something like the following: 

<img width="1012" height="607" alt="image" src="https://github.com/user-attachments/assets/d48f4066-3e9d-43cd-9c15-e0cd8dd7c143" />


One way to brning some order here is to:
1. Select a `:Pet` node. 
2. Then **Right click** and select **Display Linked Node from Menu** followed by **As Subject** 
3. Select **Type** from the possible values. This should generate a graph from your `:Pet` to its `rdf:type`. 
4. Now **Right click** on **Pet** and select **Display Linked Node from Menu** followed by **As Object**. That should bring up a list of all the pets. At the top of the menu, there should be an option to **Select All**. Select that option. Now your pets should all have type links to the `:Pet` class. 
5. Finally, left click on the **Pet** node to select it. Then select **Layout>Do tree layout from selected node**. Your graph should look something like the following: 
<img width="899" height="396" alt="image" src="https://github.com/user-attachments/assets/b0842c9e-1ab6-482d-aeb1-a81283cf9c3c" />

Finally, to see that linking is working, do **Control-Shift-Left** on **Spiny Norman**. That should take you to a YouTube video from Monty Python that desribes the origin of Spiny Norman. 

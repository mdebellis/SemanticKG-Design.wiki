This page is for random tips for using AllegroGraph's Gruff graphic browser.  I just have one but have to start somewhere and this page is still being worked on.

# Define A Property to Link to
OWL instances often have properties with IRIs that can be useful to visit when browsing a graph in Gruff. For example, in the People Ontology the `rdfs:isDefinedBy` property points to articles on Wikipedia about the instance. To see this, lost the people ontology into AllegroGraph, run the reeasoner, start Gruff on the people repository and do the following:

1. Choose Global Options → Node Label Predicates → Custom Predicates for Web Pages.
2. Paste this full IRI into the dialog, without quotes or angle brackets: `http://www.w3.org/2000/01/rdf-schema#isDefinedBy` 
3. Accept the dialog. Then hold Ctrl and Shift while left-clicking a solution or bioregion node. Gruff will open the URL supplied by that node’s `rdfs:isDefinedBy` property. 

AllegroGraph 9.0.2 AllegroGraph 9.0.2
The equivalent menu command is View → Web Interaction → Invoke Web Browser on Node Value. AllegroGraph 9.0.1

Despite being under “Global Options,” this configuration is remembered per repository. If a node has no matching property, Gruff tries opening the node’s own IRI instead.
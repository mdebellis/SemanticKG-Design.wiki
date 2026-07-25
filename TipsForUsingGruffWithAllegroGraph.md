# 🧠 Some Tips for Using Gruff and SPARQL to Visualize Semantic Knowledge Graphs

Gruff is an incredibly powerful tool. I've been using it for years and I can still be surprised by some of the features that I wasn't aware of. The power can be somewhat intimidating. There are so many options it can be difficult to know where to start. This exercise will use the People Ontology to demonstrate some of the basic Gruff features that I use all the time. 

### ➤ Step 1: Start AllegroGraph, Load the People Ontology, and run the reasoner
For help on how to get access to the various free versions of AllegroGraph see:  
[Getting Access to the Community Version of AllegroGraph](https://github.com/mdebellis/SemanticKG-Design/wiki/Getting-Access-to-the-Community-Version-of-AllegroGraph)

For help loading the People Ontology into AllegroGraph see:  
[Loading the People Ontology into AllegroGraph](https://github.com/mdebellis/SemanticKG-Design/wiki/LoadingThePeopleOntologyIntoAllegroGraph)

Next, you want to run the reasoner. Surprisingly, you may not always want to run the reasoner before using Gruff. There can be certain use cases where it is easy to view certain paths without the additional triples created by the reasoner. But usually you do want to run it. 

- Make sure you are focused on the People Ontology. You should be since you just loaded it but to be sure `expand the Root folder at the top of the options on the left`. You should see 3 options when you do that: root, fedshard, and system. 
- `Click on root`. Note: this is the root in the Root folder, not the Root folder. You should see something similar to the figure below, a list of all your repositories. 
- `Click on the people repository to select it`


<img width="466" height="506" alt="image" src="https://github.com/user-attachments/assets/109bf2c1-295c-4829-a2f9-e0474ed81450" />
 

- Next `click on Repository control in the left control panel`
- Your user name will probably appear in the _Search_ field. `Remove that and type "Manage Rea"` you will see as you type that the possible menu options pop up and decrease with every letter you type. The only one visible after you type "Manage Rea" will be Manage Repository. Your UI should look similar to this: 

<img width="302" height="399" alt="image" src="https://github.com/user-attachments/assets/b179b924-ddd9-46f8-899d-d701ecf84bb8" />


- `Click on Manage Reasoning`
- That should take you to a page titled **Manage Reasoning**. 
- There should be two large buttons around the middle of the page. A blue button that says **Apply**and a red one to its right labelled **Delete**
- `Click the Apply button.`
- You should see a green box pop up that says something like: _Success Generated 3004 triples!_.
- Now you want to move to Gruff. Look at the options in the left control panel. Near the bottom there should be an option for Gruff and the Gruff icon. 
- `Click on the Gruff menu item`
---

### ➤ Step 2: Do a SPARQL Query and View the Results
That should take you to Gruff. There are several different Gruff views you can control from the View menu. If you click on the View menu, the options at the top are all the possible Views. The one with a check next to it is where you currently are. You should see something like this which shows you that you are currently in the Graph view. You want to be in the Query View. That's the View where you can execute a SPARQL query. 

- Use the View menu to change to the Query View.
- You should be in the Query View. The Query View concists of two main pains. The white area at the top that is where you edit or paste your query. The blue area below it is where any matching data is displayed. 
- Gruff starts with a very basic query that will display 100 random triples. Remove that 
- Copy the following prefixes and query into the pane that had the starting query. 

```
PREFIX owl:  <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX :     <https://michaeldebellis.com/people/>

SELECT DISTINCT *
WHERE {:Albert_Einstein :has_social_relationship ?o}
```

✅ Click **Run Query** (the large button above the query box).

📄 This lists all of **Einstein's** social relations and should look similar to this:

<img width="599" height="470" alt="Gruff2EinsteinSocial" src="https://github.com/user-attachments/assets/157d2e6d-de9f-4328-ab51-812b94f44764" />

- Since all the graphed triples point from Einstein we could make the graph a bit more structured by doing a Tree layout from Einstein.
- Left click on Einstein's node in the graph to select it.
- Select: Layout>Do tree layout from selected node
- Now the graph has Einstein at the top and all the properties pointing to his associates. Although he could also be to the left. It depends on the value of another variable. Here's what it looks like on my PC:


<img width="524" height="475" alt="Gruff3EinsteinTree" src="https://github.com/user-attachments/assets/3d80d1e7-e34c-484a-a519-e0116e7422c7" />

---

### ➤ Step 3: Use Different Gruff Options to Manipulate the Graph

- It's possible that your graph has Einstein at the top rather than at the left as mine does. It depends on the Orient tree layout setting of graph layout options. Mine is currently set to display trees horizontally, from left to right. 
- If I want to have it go the other way, I select: Visual Graph Options> Tree layout options> Orient tree layouts vertically



<img width="725" height="385" alt="Gruff5VerticalTree" src="https://github.com/user-attachments/assets/b3cb872e-6d35-44b1-b132-7a6b601d0faa" />


✅ Run the query again.

📈 This gives you every node connected to Einstein—much more interesting!

🖼️ To visualize it, click **Create Visual Graph** (first button above the query results).

💡 **Tip:** Many `anon` nodes are **Anonymous Classes** created by OWL axioms.

---

### ➤ Step 4: Filter Out `rdf:type` Relationships

To avoid clutter from subclass/type links and focus on other relationships, try this:

1. Return to the **Query View**  
   **`View > Query View`**

2. Replace the query with:

```
SELECT *
WHERE {:Albert_Einstein !rdf:type ?o}
```

(Again, leave the `PREFIX` statements as-is.)

📌 This will show all connections **except** `rdf:type`, giving a cleaner result for visualization.

---

🧩 **Why this matters:**  
Even in a small ontology like the People Ontology, the class hierarchy (e.g., `Person → Adult → Man` and `Mammal → Human → Employee`) generates many type relationships. Excluding these gives you a clearer view of meaningful links. However, because of the way path operators work, while you can see the results in the results window below the query, you don't have anything that Gruff can create a graph for. 

---
### ➤ Step 5: List all of Einstein's Social Relations

Now let's examine Einstein's social relations. Remember that :has_Social_Relationship is a super property so it is a great way to see all social relations such as spouse, friend, colleague, etc. 

1. Return to the **Query View**  
   **`View > Query View`**

2. Replace the query with:

```
SELECT *
WHERE {:Albert_Einstein :has_Social_Relationship ?person}
```
🖼️ Again, to visualize it, click **Create Visual Graph**

Still not a very interesting graph. Now let's get all of Einstein's social relations and all of their social relations:
1. Return to the **Query View**  
   **`View > Query View`**

2. Replace the query with:

```
SELECT *
WHERE {:Albert_Einstein :has_Social_Relationship ?person.
       ?person :has_Social_Relationship ?person1.}
```
🖼️ Click **Create Visual Graph**
That's a more interesting graph. You can also use Gruff in countless ways to expand this graph. Here is one way: 
1. Click right on Alan Turing. 
2. Select the first of the many pop-up menus: Display Linked Nodes from Menu
3. Select As Subject (we want to see more triples that have Turing as their subject)
5. Select **`has social relationship`**
6. Select All
That should add **Alonzo Church** and **Claude Shannon** to the graph.
--- 
### ➤ Step 6: Nodes Connected to Einstein's Social Relations
Now let's look at all the connections to all of Einstein's social relations:
1. Go back to:  
**`View > Query View`**
2. Replace the query with:

```
SELECT *
WHERE {:Albert_Einstein :has_Social_Relationship ?person.
       ?person :has_Social_Relationship ?person1;
                ?p ?o.}
```
✅ Run the query again.

🖼️ Click **Create Visual Graph**

What you get is probably a big mess because there are lots of blank (anon) nodes and also literals (simple data types like strings). To get a somewhat less messy (but still pretty busy) graph: 
3. Go back to:  
**`View > Query View`**
4. Replace the query with:
```
SELECT *
WHERE {:Albert_Einstein :has_Social_Relationship ?person.
       ?person :has_Social_Relationship ?person1;
                ?p ?o. 
       FILTER (isIRI(?o))}
```
✅ Run the query again.

🖼️ Click **Create Visual Graph**

That's still a mess but there is a lot less uninteresting info. The reason is that the `isIRI` Boolean will remove blanks nodes. Remember `FILTER `means that only nodes that satisfy the `FILTER `condition will be shown. Blank nodes are often created when you have axioms for a class and other nested RDF structures. Weeding them out gives a more readable view. SPARQL provides several built-in functions such as `isIRI`, `isLiteral`, and `isNumeric` to test what kind of datatype a SPARQL entity is. These built-in functions are abstract and can usually match many actual datatypes. E.g., `isNumeric` is true if the datatype is `xsd:decimal`, `xsd:integer`, and many others. If you want to test for a specific datatype such as `xsd:decimal` you use: `FILTER(DATATYPE(?value) = xsd:decimal)` Now that you are filtering out things that don't add meaning to the graph, select the following from the top level Gruff menu:
**`Display> Display a recently selected node`**
That should bring up a big menu with Einstein somewhere near the top. 

🖼️ Click on **Albert Einstein** from the menu. 

That makes Einstein the currently selected node, again from the top level menu do:
**`Layout> Do tree layout from selected node`**
You should now see a big (but shallow) tree showing all the connections from Einstein that looks something like: 

![EinsteinTreeGruff](https://github.com/user-attachments/assets/acb99a4a-7d92-43ad-9815-c3817ab539a5)
--- 
If you wish continue with more SPARQL queries: Exercise 4. [SPARQL Queries that Show Interesting Gruff Graphs](https://github.com/mdebellis/SemanticKG-Design/wiki/Some-More-Interesting-Gruff-SPARQL-Queries)

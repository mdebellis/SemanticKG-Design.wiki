# 🧠 SPARQL Queries that result in interesting Gruff graphs

The following queries are designed to give some interesting graphic visualizations. To start, load the People Ontology, run the materializer, and open Gruff. If you need a refresher on how to do that revisit: [Exercise 2](https://github.com/mdebellis/SemanticKG-Design/wiki/Loading-the-People-Ontology-in-AllegroGraph-(Traditional-Web-View)). All the SPARQL queries can be found in: [SPARQL Graph Queries](https://github.com/mdebellis/SemanticKG-Design/blob/main/Chapter_3/SPARQL_Graph_Queries.txt) Although, you should also be able to copy and paste the queries from this page. 

### ➤ Step 1: Open the Query View  
Go to:  
**`View > Query View`**

This opens the area where SPARQL queries can be written and executed.

---

### ➤ Step 2: Query displaying colleagues and their employers
Delete the default query shown and paste the following:

```
PREFIX owl:  <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX :  <http://michaeldebellis.com/people/>
SELECT  *
WHERE {?person1 :has_Colleague ?person2.
OPTIONAL {?person1 :has_Employer ?employer1}
OPTIONAL {?person2 :has_Employer ?employer2}}
```
✅ Click **Run Query** (the large button above the query box).

📉 This query will find all the people who are colleagues and the organizations that they work at (when known). 

🖼️ To visualize it, click **Create Visual Graph** (first button above the query results). If you move some nodes around to bring them closer together your graph should look like:
![ColleaguesAndEmployers](https://github.com/user-attachments/assets/a61b8e62-723f-4ab4-9055-8ae54d908ed5)

---

### ➤ Step 3: View All Social Relations

Replace the previous `SELECT` query (as always, be sure to keep the PREFIX statements) with:

```
SELECT *
WHERE {?place1 :contains_transitive ?place2.}
```

✅ Run the query again.

📈 This gives you what in math is called the "transitive closure" of the contains relation. E.g., the United Kingdom contains London, and Europe (the continent) contains England so Europe contains London.

🖼️ To visualize it, click **Create Visual Graph** (first button above the query results).

💡 **Tip:** Don't try to make this graph look pretty. Just note that the reasoner has inferred all the containment relations, because containment can be a transitive relation. However, it makes for a messy graph and sometimes we don't want to see all the transitive inferences. Hence, a common ontology pattern is to have a non-transitive relation (in this case called contains) for the direct relations, and a transitive super property (in this case called contains_transitive) to get the transitive inferences. 

---

### ➤ Step 4: Let's use the non-transitive contains relation to get a more useful graph

1. Return to the **Query View**  
   **`View > Query View`**

2. Replace the query with:

```
SELECT *
WHERE {?place1 :contains ?place2.}
```

✅ Run the query again.

📌 Now instead of all the inferred relations, you just see the direct containment relations.

✅ Left click on the node for Earth to select it. 

📈 With the Earth node selected, do: **`Layout>Do Tree Layout from Selected Graph`**

📈 Your graph should look like:

![ContainsTreeLayout](https://github.com/user-attachments/assets/ad9c0897-f3ee-4ff2-8fa6-82430d0dffa4)

---
There are a couple more queries in that file that are left for the reader. They illustrate how ontology definitions (in this case properties and their domains) are also part of the graph. 


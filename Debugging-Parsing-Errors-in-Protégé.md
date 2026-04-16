# 🧠 Debugging Protégé Parsing Errors

Eventually you will get an error due to a malformed file that Protégé can’t parse. If you use a streaming format other than RDF/XML, knowing where to find the information you need can save you a lot of time. 

### ➤ The People Ontology with a Syntax Error 
Unlike many other tools, Protégé doesn’t ask you what format to use when it opens an ontology file and doesn’t only use the format consistent with the file extension. So even though your file ends with `.ttl` Protégé will try RDF/XML and other streaming formats as well as Turtle. That’s fine -- except that, when it can’t parse a file, it throws up a window with 17 different tabs (there are lots of possible streaming formats) and it **_always _** defaults to RDF/XML. Even when the file ends in `.ttl`. To illustrate the issue, I took the people ontology and edited it in Notepad++ and removed the period after the definition for Kurt Gödel. When I try to load this file into Protégé there is a syntax error due to the missing period and I get the following error message:

<img width="775" height="250" alt="image" src="https://github.com/user-attachments/assets/5d505ce8-3fd3-4821-83f3-d0bc82f6b084" />


---

### ➤ Protégé Always Defaults to RDF/XML When it Can't Parse a File 

This error message tells you nothing because right from the beginning Protégé can tell this is not a valid RDF/XML file so you get that error message about the prolog. It’s complaining that the beginning of the ontology file isn’t valid RDF/XML which of course it isn’t, since it's Turtle. The fix is simple. Click on the tab that corresponds to the actual format you are using. In this case, click on (14) Turtle Syntax.




✅ Left click on the node for Earth to select it. 

📈 With the Earth node selected, do: **`Layout>Do Tree Layout from Selected Graph`**

📈 Your graph should look like:

![ContainsTreeLayout](https://github.com/user-attachments/assets/ad9c0897-f3ee-4ff2-8fa6-82430d0dffa4)

---
There are a couple more queries in that file that are left for the reader. They illustrate how ontology definitions (in this case properties and their domains) are also part of the graph. 

[Exercise 2](https://github.com/mdebellis/SemanticKG-Design/wiki/Loading-the-People-Ontology-in-AllegroGraph-(Traditional-Web-View)). All the SPARQL queries can be found in: [SPARQL Graph Queries](https://github.com/mdebellis/SemanticKG-Design/blob/main/Chapter_3/SPARQL_Graph_Queries.txt) Although, you should also be able to copy and paste the queries from this page. 
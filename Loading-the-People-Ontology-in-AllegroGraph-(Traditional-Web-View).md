# 🧠 Loading the People Ontology in AllegroGraph (Traditional Web View)

This page walks you through how to:

1. Create a repository in AllegroGraph
2. Load the [People Ontology](https://github.com/mdebellis/SemanticKG-Design/blob/main/ontologies/people_ontology.ttl)
3. Run the Materializer reasoner
4. Launch Gruff for advanced SPARQL exploration

---

## 📁 Step 1: Create a New Repository

If you are using the **AllegroGraph Cloud**, go to:  
https://allegrograph.cloud/signin

If you are using **Docker**, make sure your container is running.  
If you followed the earlier instructions, start it with:

docker start agraph

Then open AllegroGraph in your browser at:  
http://localhost:10035/


2. Log in (use credentials you defined for your account, the defaults are):
- **Username**: `test`
- **Password**: `xyzzy`
## 🔄 Step 2: Load the People Ontology

> 📌 **Important**: Due to how GitHub serves URLs, it’s best to download the ontology file to your computer first.

### Option A: Download the File
1. Go to the ontology on GitHub:  
[People Ontology](https://github.com/mdebellis/SemanticKG-Design/blob/main/ontologies/People_Ontology.ttl)

2. Click **Raw**, then right-click and choose **Save As…**

3. Save the file to your desktop or another easy-to-find folder.

### Option B: Clone the Repo (Optional)
Alternatively, you can clone the full GitHub repo using Git if you're comfortable with that.
### Upload to AllegroGraph

4. There are a list of menu options on the left side of the screen, click **`Traditional Web View`** This should be the last option on the bottom.

5. In the form that appears fill in the following field:
- **Create New Repository**: `People`
- Then click on the grey **Create** button.

6. That should take you to a screen with the heading **Repository People — 0 statements**

- Under that heading there should be a sub-heading: **Load and Delete Data**
- Under that there is another sub-heading: **Import RDF**
- There are three links under that. Choose the first one: **From an uploaded file**
- That should take you to a new page for loading files. Click on the grey box that says **Choose Files**
- Navigate to where you saved the People Ontology file and select it. Use the pulldown menu to change "AutoSelect" to "Turtle" Your screen should look like:

![LoadPeople](https://github.com/user-attachments/assets/3e8cc63e-a622-460a-8fa1-3e49c54e6acb)


- Click on the grey **OK** button in the lower right corner.
- You should go back to the Web View, only now it should say **Repository People — 1,246 statements** at the top.

---
## 🧠 Step 3: Run the Materializer (Enable Reasoning)

7. Scroll down to the last group of menu options on the left under **Repository Control**
- There is a long list of links under that. Toward the bottom click on the link that says  Materialize Entailed Triples
- Select that link. Use **shift-Left Click** to select every option. Click on the little checkbox as well. 
. Your screen should look like:
![RunMaterializer](https://github.com/user-attachments/assets/4fa15e26-4654-4a32-8c57-261edfdfae05)

- Then click **OK**
- You should see a message like: "2392 materialized triples added". 

## 🧠 Step 4: Launch Gruff (Run and Visualize SPARQL Queries)
- To the right on the top of the page you should see a heading: **Tools** Under that it should say: "Explore People using Gruff"
- Click on the AllegroGraph icon below Tools. That should take you into Gruff.

8. In Gruff, you can:
- Explore classes and individuals visually
- Write and run **advanced SPARQL queries** (e.g., `CONSTRUCT`, `INSERT`, transitive paths)
- Query both explicit and inferred triples

> 🛠️ *Tip*: Gruff is ideal for queries that go beyond what Snap SPARQL or Protege support.

---

That’s it! You’ve loaded the ontology, materialized inferred data, and opened up the full power of SPARQL through Gruff. To do that, go to the next exercise:
[Executing and Visualizing Queries in Gruff](https://github.com/mdebellis/SemanticKG-Design/wiki/Exploring-SPARQL-Queries-in-Gruff)
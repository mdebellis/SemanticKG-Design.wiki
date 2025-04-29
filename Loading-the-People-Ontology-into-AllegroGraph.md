# 🧠 Loading the People Ontology in AllegroGraph (New Web View)

This page walks you through how to:

1. Create a repository in AllegroGraph
2. Load the [People Ontology](https://github.com/mdebellis/SemanticKG-Design/blob/main/ontologies/People_Ontology.ttl)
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
http://localhost:10035


2. Log in (default credentials):
- **Username**: `test`
- **Password**: `xyzzy`

3. In the upper-right corner of the **New Web View**, click **`+ Create Repository`**

4. In the form that appears:
- **Repository Name**: `People`
- ⚠️ **Do NOT check** the box for “RDF* Semantics”
- Click **`Create and Open`**

5. The left-hand **Repository** menu should now be enabled.

---

## 🔄 Step 2: Load the People Ontology

> 📌 **Important**: Due to how GitHub serves URLs, it’s best to download the ontology file to your computer first.

### Option A: Download the File
1. Go to the ontology on GitHub:  
[People_Ontology.ttl](https://github.com/mdebellis/SemanticKG-Design/blob/main/ontologies/People_Ontology.ttl)

2. Click **Raw**, then right-click and choose **Save As…**

3. Save the file to your desktop or another easy-to-find folder.

### Option B: Clone the Repo (Optional)
Alternatively, you can clone the full GitHub repo using Git if you're comfortable with that.

---

### Upload to AllegroGraph

1. In the left-hand menu, click:
**Repository → Add, delete, and import data**

2. In the main panel under **Choose Action**, select:
**“Import RDF from Uploaded File”**

3. Click in the large dashed box that says: "Drag-N-Drop an RDF file or click here to select files." That will take you to the file finder for your OS. Navigate to the `People_Ontology.ttl` file you downloaded.

4. Click **Upload**

You should see a confirmation once the ontology has been imported successfully.

---

## 🧠 Step 3: Run the Materializer (Enable Reasoning)

1. From the left menu, go to **Reasoning → Materializer**

2. In the Materializer screen:
- Select **all available reasoning options** (OWL, RDFS++, etc.)
- Enable **“Full inference”** (not just delta)
- Check **inverse properties** and **transitive closure** for richer reasoning

3. Click **Run Materializer**

This computes inferred triples and stores them in the repository.

---

## 🧪 Step 4: Launch Gruff for Advanced SPARQL

1. In the left-hand menu, go to **Tools → Gruff**

2. When Gruff opens:
- Click **Connect to Repository**
- Select the `People` repository if it isn’t already selected

3. In Gruff, you can:
- Explore classes and individuals visually
- Write and run **advanced SPARQL queries** (e.g., `CONSTRUCT`, `INSERT`, transitive paths)
- Query both explicit and inferred triples

> 🛠️ *Tip*: Gruff is ideal for queries that go beyond what Snap SPARQL or Protege support.

---

That’s it! You’ve loaded the ontology, materialized inferred data, and opened up the full power of SPARQL through Gruff.

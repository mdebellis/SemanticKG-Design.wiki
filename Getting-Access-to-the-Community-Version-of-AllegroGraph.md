In order to have a full implementation of SPARQL and SHACL, you need another tool besides Protégé. Protégé is a tool to design OWL ontologies. The SPARQL and SHACL plugins are only provided for learning the concepts, not for serious work. Of the various tools, I've found AllegroGraph takes the least amount of time to get up to speed on. It doesn't have the flashiest user interface and it doesn't have things like an IDE for writing SPARQL. The Stardog and Graph DB user interfaces are aesthetically much nicer than the AllegroGraph Gruff SPARQL visualization tool. However, both those tools require some additional effort to configure the reasoner and get the full benefit of their environments. AllegroGraph is the only tool of the three where all you have to do is load your OWL file, run the reasoner, and start writing SPARQL queries. This is not an endorsement of AllegroGraph as the best of the Semantic Knowledge Graph triplestores. Selecting the best tool depends on your requirements. It is just that to run interesting SPARQL queries and visualize the results, AllegroGraph requires a bit less effort. It has a community version that is free and quite powerful. Stardog and OntoText (GraphDB) do as well. There are four ways to get the AllegroGraph community version:
1. Create an account in the AllegroGraph cloud
2. Download the Docker container with the latest community version of AllegroGraph
3. Download a tar file and build AllegroGraph on a Linux machine -- or a Windows machine running Linux using Windows Subsystem for Linux (WSL). 
4. Log into Amazon Web Services or Microsoft Azure and connect to the AllegroGraph community version on these systems. 

The first option is the easiest. You can be up and running in a couple of minutes. The only drawback is if you don't login to your community cloud account in approximately 24 hours you will start to get emails saying your cloud account is inactive and will be deleted after a few days if you don't login. Using the Docker container option is a nice compromise. No annoying emails and almost as easy to use as the AllegroGraph cloud. The other two options require a bit more work so I won't discuss them. If you are technical enough to use one of those options then you don't need help in finding and using them anyway. 

To log into the AllegroGraph cloud do the following: 
> **Go to this link: [AllegroGraph Downloads](https://allegrograph.com/downloads/).**
>
> **Select the second option: AllegroGraph Cloud Login**

That will take you to the login page for the AllegroGraph Cloud. Since you don't have an account select the `Don't have an account? Sign up.` option. Then create an account, login, and you are all set. 
 
If you want to use the Docker version instead, it takes a bit more effort. For most of you techies it will be a piece of cake. Just go to the following link and follow the directions: [AllegroGraph for Docker](https://franz.com/agraph/support/documentation/docker.html) 

Then, go to exercise 3: 
[Exercise 3: Loading the People Ontology](https://github.com/mdebellis/SemanticKG-Design/wiki/Loading-the-People-Ontology-in-AllegroGraph-(Traditional-Web-View))

However, for those who haven't had the dubious pleasure of working at a shell here are some instructions that give a bit more detail than the AllegroGraph instructions. If you are using Windows see: 
[AllegroGraph on Docker (Windows)](https://github.com/mdebellis/SemanticKG-Design/wiki/AllegroGraph-with-Docker-(on-Windows)). 

If you are running on a Mac and need some extra help go here: [AllegroGraph on Docker (Mac OS)](https://github.com/mdebellis/SemanticKG-Design/wiki/AllegroGraph-with-Docker-(on-macOS)) 
# 🐳 Running AllegroGraph with Docker (on macOS)

> If you're new to command-line tools or Docker, don’t worry — these instructions walk you through every step with no prior experience needed.

## Step 1: Install Docker Desktop for Mac

- Go to [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
- Click **Download for Mac**
- Once downloaded, open the `.dmg` file and follow the installation instructions
- After installation, open **Docker Desktop** (you’ll find it in Launchpad or Applications)
- You should see a little **whale icon** in the top menu bar — that means Docker is running

## Step 2: Open the Terminal (Mac’s version of a shell)

- Open **Launchpad** (click the rocket icon in your dock)
- Type `Terminal` and press Enter
- A window will open with a prompt like:
yourname@MacBook ~ %

This is where you'll type Docker commands. Don't worry if it looks intimidating — you’ll just be copying and pasting a few lines.

## Step 3: Pull the AllegroGraph Docker Image

In the Terminal, paste this line and press Enter:

docker pull franzinc/agraph

This downloads the AllegroGraph software into your system (via Docker).

## Step 4: Start the AllegroGraph Container

Still in the Terminal, run this command:

docker run -d -p 10035:10035 --name agraph franzinc/agraph

Here’s what this does:
- `-d`: runs it in the background
- `-p 10035:10035`: connects AllegroGraph's internal port to your Mac
- `--name agraph`: gives the container a name
- `franzinc/agraph`: tells Docker which image to run

## Step 5: Open AllegroGraph in Your Browser

Now open your browser (Safari, Chrome, etc.) and go to:

http://localhost:10035

Log in using:
- **Username**: `test`
- **Password**: `xyzzy`

You’ll see the AllegroGraph interface — you're in!

## Step 6: Stop or Restart AllegroGraph

To stop the container:

docker stop agraph

To start it again later:

docker start agraph

---

That’s it! 🎉 You now have AllegroGraph running locally on your Mac using Docker.

Next, go to exercise 4: 
[Exercise 4: Loading the People Ontology](https://github.com/mdebellis/SemanticKG-Design/wiki/Loading-the-People-Ontology-in-AllegroGraph-(Traditional-Web-View))



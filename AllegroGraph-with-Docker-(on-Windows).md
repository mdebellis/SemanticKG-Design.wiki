# 🐳 Running AllegroGraph with Docker (on Windows)

> If you’ve never used a command-line interface before, don’t worry — these instructions are beginner-friendly. Just copy and paste each line, and you'll be up and running.

## Step 1: Install Docker Desktop

If you don’t already have Docker installed:

- Go to [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
- Download and install **Docker Desktop for Windows**
- During installation, it may ask you to enable **WSL 2** or **Hyper-V** — say yes.
- Once installed, open Docker Desktop to make sure it’s running (you should see a little whale icon in your system tray).

## Step 2: Open PowerShell

- Press `Windows + S` to open the search bar
- Type `PowerShell` and click **Windows PowerShell**
- You’ll see a terminal window with a blinking cursor — this is where we’ll run Docker commands

## Step 3: Pull the AllegroGraph Docker Image

In the PowerShell window, run the following:

docker pull franzinc/agraph

This downloads the AllegroGraph image from Docker Hub.

## Step 4: Start the AllegroGraph Container

In the same PowerShell window, run:

docker run -d -p 10035:10035 --name agraph franzinc/agraph

What this does:

- `-d`: runs the container in the background
- `-p 10035:10035`: maps AllegroGraph’s port to your machine
- `--name agraph`: names the container
- `franzinc/agraph`: specifies which image to run

## Step 5: Open AllegroGraph in Your Browser

Open your browser and go to:

http://localhost:10035

Log in with:

- **Username**: `test`
- **Password**: `xyzzy`

You should now see the AllegroGraph WebView interface!

## Step 6: Stopping and Restarting the Container

To stop AllegroGraph:

docker stop agraph

To restart it later:

docker start agraph

That’s it! 🎉

Next, go to exercise 4: 
[Loading the People Ontology](https://github.com/mdebellis/SemanticKG-Design/wiki/Loading-the-People-Ontology-in-AllegroGraph-(Traditional-Web-View))

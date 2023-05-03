## Setting up your Environment

This project uses python3.10.9 and Docker, which you can install at these links: [Python](https://www.python.org/downloads/release/python-3109/), [Docker](https://docs.docker.com/get-docker/)

Once both are installed, you will need to [fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) this repository and then [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the fork of this repository.

## Developing

Once you have all of the above steps complete, you will need to [create a feature branch](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) and then create your virtual environment.

### Creating a Virtual Environment

A virtual environment is a way of ensuring that your packages for different projects don't interfere with each other. We get started by running the command to create a virtual environment in the repository directory.

```bash
python3.10 -m venv .venv
```
We then activate our virtual environment using the command in the below table based on the terminal you are using, replacing `<venv>` with `.venv`. You will need to do this each time you start developing.

![Screenshot from 2023-02-15 17-04-44](https://user-images.githubusercontent.com/25091211/219231653-f6feeb52-1d89-4123-acad-f7f0877038a4.png)

After you've activated the virtual environmnent, you'll need to install the packages, with the following command:

```
pip install -r requirements.txt
```

### Running a Docker Container

All you'll need to do is run the following command to start the container.

```
docker compose up
```

And the next command whenever you need to take down your container.

```
docker compose down
```

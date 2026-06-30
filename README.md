# RAG for ODFW Regulations Q&A

This project provides a Jupyter Notebook that downloads the Oregon Department of Fish and Wildlife
2026 fishing regulations and creates a simple RAG chain to allow asking questions about the 
regulations.

This is for educational purposes only - consult the actual regulations and the in-season regulation
updates each time before you go fishing.

I use uv to manage my python virtual environments, libraries and packages, and running jupyter
notebook in a clean environment.

1. Create the virtual environment like this: `uv venv --python 3.12`
2. Activate the virtual environment: `source .venv/bin/activate`
3. Run jupyter in a self contained environment via `uv run --with jupyter jupyter notebook`

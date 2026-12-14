uv sync
uv add jupyter ipykernel
uv run python -m ipykernel install --user --name=ai-engr-course --display-name="Python (ai_engr_course)"
uv run jupyter lab

#python installation
uv python install 3.11
uv python pin 3.11
uv sync

#filter only installed python
uv python list --only-installed

#project initialisation usin uv.
uv init my_new_project
cd my_new_project
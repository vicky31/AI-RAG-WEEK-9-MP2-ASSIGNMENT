cd learner/
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python mp2_rag.py ingest
python mp2_rag.py validate

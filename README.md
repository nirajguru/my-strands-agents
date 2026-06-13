# aws-strands-v1

A small Python project containing simple agent scripts and a runner. Intended as a lightweight starting point for experimenting with agent patterns, orchestration, and local development.

**Features**
- **Overview:** Two agent examples (`agent.py`, `agent2.py`) and a runner (`main.py`).
- **Minimal deps:** Installable from `requirements.txt` or `pyproject.toml`.

**Getting Started**

- **Python version:** 3.9+ recommended.
- **Install dependencies:**

```powershell
python -m pip install -r requirements.txt
```

- **Run the project:**

```powershell
python main.py
```

**Project Structure**

- `agent.py`: Primary agent implementation (example logic).
- `agent2.py`: Alternative/experimental agent implementation.
- `main.py`: Entrypoint / runner that exercises the agents.
- `pyproject.toml` / `requirements.txt`: Dependency metadata.

**Development Notes**

- Edit or extend `agent.py` and `agent2.py` to add behaviors.
- Use `main.py` as a lightweight integration harness for manual testing.

**Contributing**

Contributions are welcome. Open an issue or submit a pull request with changes and a short description of the intent.

**License**

This project has no license declared. Add a `LICENSE` file if you wish to set one.


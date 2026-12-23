# Contributing to QueryPilot

Create a focused branch from main. Use a clean Python environment and synthetic fixtures. Avoid committing local environments, API keys, private datasets or generated databases.

## Checks

Install requirements.txt in an isolated environment. Run python -m compileall agent.py main.py tools and start python -m uvicorn main:app on loopback. Test an aggregate against a known SQL result and verify that writes are refused on a disposable database. Document any failures.

## Pull request

Explain the user-visible change, reproduction steps and test results. Flag changes to data handling and external services. Identify the source and license of any reused code and preserve required notices. See [security reporting](SECURITY.md) for sensitive issues.

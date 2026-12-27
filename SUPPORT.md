# Support

Thanks for using askback. This page explains where to get help and what to include so a problem can be reproduced.

## Before you ask

- Read `README.md` and `GETTING_STARTED.md` for setup and first run steps.
- Run the verify script for your platform, `verify.sh` on macOS or Linux and `verify.bat` on Windows, and note any check that fails.
- Check `.env.example` and your local environment file for missing or mistyped settings. Never share real keys or tokens.
- Search existing issues to see whether the same problem has already been reported.

## Asking a question

Open an issue for setup questions, unclear documentation, or behaviour you did not expect. Include:

- your operating system and Python version;
- how you installed askback and the version or commit;
- the command you ran;
- what you expected and what happened instead;
- error text or logs with secrets and private data removed.

## Reporting a bug

Use the issue templates if they are offered. A small reproduction is the fastest route to a fix: reduce the input or configuration to the smallest case that still fails, and say whether it fails every time or only sometimes.

## Security problems

Do not report security vulnerabilities in a public issue. Follow `SECURITY.md` for the private reporting route.

## Contributing

If you want to fix a problem yourself, read `CONTRIBUTING.md` first and link your pull request to the issue it addresses.

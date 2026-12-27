# Support

Thanks for using askback, which tests deployed conversational agents over the wire: multi-turn, cross-user, with a CI exit code.

## Before you ask for help

1. Read the [README](README.md) and the [quickstart](docs/quickstart.md).
2. Check the existing issues to see whether your problem has already been reported.
3. Update to the latest release and try again, so you are not reporting a problem that has already been fixed. The [CHANGELOG](CHANGELOG.md) lists what changed.

## Troubleshooting

### Many checks are unmeasured

Unmeasured means a check could not reach a verdict, and it never counts as passed. Many checks need more than the reply text, such as a status, the retrieved passages or the tool calls. Read the unmeasured list in the report, then check [docs/evaluators.md](docs/evaluators.md) for what each check needs and declare the missing fields in `response_mapping`.

### The run exits with code 3

Exit code 3 means the run could not be judged: a command-line usage error, a config error, a missing file, or a YAML or JSON error. Read the first error message, check the paths in your config, and confirm that you named the config with `--config`, since plain `askback eval` does not load `askback.yaml`.

### A run cannot exit 0 while guesses are unconfirmed

`init` marks every guess in `agent.unconfirmed`. Check each guess against a message you send your agent yourself, then delete its name from the list. An empty list, `unconfirmed: []`, says a person checked every guess.

### A scan passed, so is my agent ready?

No. A scan finds smoke, not truth. It rests on guesses nobody has checked and finds only what its own questions reach. Write your own cases, as described in [docs/first-suite.md](docs/first-suite.md), before treating a result as a gate.

### Where do secrets go?

Give secrets as `${VAR}` references to the environment, not as values in the config file. Reports are redacted before they are written, but you should still remove tokens, personal data and private hostnames before posting a report in an issue.

## Reporting a problem

Open an issue and include:

- The askback version and Python version.
- The command you ran, with secrets removed.
- A minimal config and suite that reproduce the problem.
- What you expected, what happened, the exit code, and the relevant part of the report.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute, and [SECURITY.md](SECURITY.md) for reporting a security issue.

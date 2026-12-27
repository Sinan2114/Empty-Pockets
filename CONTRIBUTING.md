# Contributing to Empty Pockets

Thank you for your interest. This file tells you how to claim work, report problems and send changes.

## Before you start

- Find an issue. Join the [PulseEngine Discord](https://discord.gg/VU8RUByEeG). Its commission board lists the open issues, and you can ask questions there.
- Claim an issue. Comment on it on GitHub, so that two people do not work on the same thing. Wait until a maintainer assigns it to you before you open a pull request. You can hold at most two issues at a time. When a pull request for one of them is merged, you can claim another.
- Use one GitHub account. Claims from a second account of the same person count toward the same limit of two.
- Read [`docs/project-plan.md`](docs/project-plan.md). It defines the scope. Ideas that are out of scope go in an issue first. Do not send a pull request for them.
- For security problems, do not open a public issue. Read [`SECURITY.md`](SECURITY.md).

## Report a bug

Open an issue and include:

1. Your OS and version.
2. The version of Empty Pockets.
3. The steps to reproduce the problem.
4. What you expected and what happened.

Do not attach a private photo or document. Describe the file, or make a small one with invented data that shows the problem.

## Set up the project

You need Git and [Go](https://go.dev/dl/) 1.27 or later. There are no other dependencies. Windows, Linux and macOS work.

```sh
git clone https://github.com/<your-name>/Empty-Pockets.git
cd Empty-Pockets
go build ./...
go test ./...
```

Make test files and try the tool on them:

```sh
go run ./testdata/gen/write samples
go run ./cmd/pockets show samples/photo.jpg
```

## Find your way

| You want to | Look here |
| --- | --- |
| Add a file format | [`docs/add-a-format.md`](docs/add-a-format.md), a full example that you can copy |
| Understand the code | [`docs/how-it-works.md`](docs/how-it-works.md) |
| Change or translate the texts | `internal/messages/en.json` |
| Change a command | `cmd/pockets/` |
| Change the folder mode, the verify step or file writes | `internal/engine/` |
| Change the web page | `web/` and `internal/ui/` |
| Make a test file | `testdata/gen/` |
| Know what the tool promises | [`docs/threat-model.md`](docs/threat-model.md) |

You are new to Go or to open source? Take an issue with the label `good first issue`. Each issue has a list of what must work and says where to start. If something is not clear, ask on the issue.

## Send a change

1. Fork the repository and create a branch from `main`.
2. Keep each pull request to one change, and write `Closes #<number>` in its description.
3. Run these commands before you push. CI runs the same checks on Windows and Linux.

   ```sh
   gofmt -l .
   go vet ./... ./testdata/gen/...
   go test ./...
   ```

   `gofmt -l .` must print nothing. Go skips the folder `testdata` in `./...`, so the second command names it.

4. Add tests for new behavior.
5. Write a clear pull request title and describe what changed and why.

For a speed change, also run the benchmarks before and after:

```sh
go test -run "^$" -bench . -benchmem -count 10 ./internal/engine
```

Compare the two results with [`benchstat`](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) and put both numbers in the pull request. CI also compares your pull request with `main`. A result that shows no gain is useful too.

## Code rules

- Use the Go standard library first. Add a dependency only if there is a strong reason, and explain it in the pull request.
- Keep functions small and names clear. Keep comments short.
- Do not copy code from Timelinize or mat2. Their licences do not fit an MIT project.
- Commit no real photos, documents, songs or chats. Code in `testdata/gen` makes every test file, with invented names.

## Review rules

A maintainer reviews every pull request. The review checks these points:

- The change does what the issue asks, and nothing outside it.
- New behavior has tests, and the tests fail without the change.
- The docs that describe the changed behavior are updated in the same pull request.
- A handler keeps a list of safe parts. It drops unknown parts and reports them.
- A test searches the clean copy for the word `CANARY`, which every secret in a test file contains.
- Pictures, sound and video stay byte for byte the same.
- An error or a log shows the finding ID and the offset, and never the value.
- No check becomes weaker to make a test pass.

### Changes that always wait for a maintainer

A pull request waits for a maintainer's own review, however small it is, when it does one of these things:

- It changes `.github/`, dependency files, shell scripts, a Makefile, test setup such as `conftest.py`, `LICENSE`, `SECURITY.md`, this file or `docs/project-plan.md`.
- It changes crypto, authentication or key handling. Here, that is the security checks in `internal/ui`.
- It changes more than 600 lines.
- It contains text that a person cannot see on GitHub, such as zero-width or direction-override characters. The `Hidden text` check fails such a pull request.
- Its description, comments, commit messages or code address an AI tool or try to give instructions to a reviewer.

Write your pull request for the people who read it. Text that tries to steer a review counts against the pull request.

## Commit messages

Use a short summary line in the imperative mood, starting with the area you changed, for example:

```text
jpeg: keep the colour profile
```

## License

When you contribute, you agree that your contribution is licensed under the [MIT License](LICENSE).

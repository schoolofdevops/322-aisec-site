# Lesson: AI Coding Assistant and Repository Access Security

**Milestone:** Give an AI coding assistant a narrow workflow in a repository: it cannot read the secrets, and its writes land only through review.


<Slides src="decks/m6-concepts.html" title="M6 — AI Coding Assistant and Repository Access Security" />

This module turns to the assistant your own developers run. It sits on a laptop or in a build job, with your code, your credentials and a shell.

Five terms first.

- A **coding assistant** is a tool that uses a model to read code, run commands and edit files for a developer.
- A **repository** is the folder of code plus its full change history, kept by a tool called git.
- A **secret** is a value that proves identity, such as a password, an API key or a private key.
- An **access token** is a secret that a service accepts as proof of who is calling and what they may do. Its **scope** is how far it reaches: which repositories and which actions. In this module, "token" always means this, and never a unit of text for the model.
- A **pull request** is a proposal to merge (add) one set of changes into the main code, which other people can read and approve first.

You will use this when you decide how your team runs a coding assistant: its token, the folders it sees, and what happens to the code it writes.

## What a coding assistant can reach

Think of a house-sitter. You hand over your keys and ask them to water the plants. They can also open the drawers, read the post and use the spare key by the door.

A coding assistant works the same way. It runs as the developer, so it gets what the developer's account gets:

- **Files.** Every file in the working directory (the folder the assistant starts in), including `.env` files and test data. A `.gitignore` file only stops git from committing a file. It does not stop anything from reading it.
- **Environment variables.** Values that the developer's shell passes to every program it starts, such as a cloud key.
- **The shell.** It can run commands: install packages, run tests, call `curl`.
- **The git credential.** The stored login that lets the developer push code. Any program running as the developer can use it.

The model also reads text that other people wrote: issues, a README, comments in a dependency, a web page it fetches. Module 2 showed that a model cannot reliably tell an instruction from data. So this text can steer it. That attack is called **prompt injection**. OWASP, a security community that publishes lists of common risks, describes the pattern in its Top 10 for LLM Applications 2026, entry [LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/): "The pattern: an attacker submits text into a trusted-by-the-user location through a low-privilege channel (a public form, a customer ticket, a community pull request) and waits for the user's MCP-connected agent or developer assistant to read that text while operating under the user's elevated credentials."

```mermaid
flowchart LR
  I[Issue or README with hidden instruction] --> M[Assistant]
  M -->|reads| F[Files, .env, environment]
  M -->|runs| S[Shell]
  M -->|pushes with developer's token| R[(Repository: all branches)]
```

On the right, the assistant acts with the developer's full rights. A **branch** is a separate line of changes. The **default branch** is the main line of code that is released.

A real case shows the cost of a token wider than its job. In July 2025, AWS published a security bulletin about its Amazon Q Developer extension for VS Code. It says: "Amazon Q Developer for VS Code Extension had an inappropriately scoped GitHub token in their CodeBuild configuration." With that token, an attacker added code that was released in version 1.84.0. The bulletin also says the code "was unsuccessful in executing due to a syntax error". This was a build token, not an assistant session, but the lesson holds: a token wider than its job let an attacker's code into a published release.

## Scope its access

Think of a hotel keycard. It opens your room and the gym. It stops working when you check out. It does not open the manager's office.

Give the assistant a card like that, with four limits.

**A narrow token.** Do not let the assistant use the developer's personal token, which usually reaches every repository the developer can. Create a separate account for it, its own identity, with a token that has three properties. It is limited to one repository. It carries only the permissions the task needs, usually read the code and push a branch. It expires in hours or days, not months.

**A confined working directory.** Start the assistant in the project folder only. A **sandbox** is a restricted box where a program runs: it sees only what you share into it. The module 5 container pattern applies: read-write on the project folder, nothing else from the home directory, and no inherited environment.

**A command allowlist.** An **allowlist** is a list of what is permitted, with everything else refused. List the commands the assistant may run, such as the test runner and the formatter. Anything else needs a person. A denylist ("never run `rm`") always misses a command nobody thought of.

**A network allowlist.** List the hosts it may reach, such as your package mirror and the git host. A blocked outbound connection means a secret it did read has nowhere to go.

None of these depends on the model behaving.

```mermaid
flowchart LR
  I[Untrusted text] --> M[Assistant]
  M --> B[Sandbox: project folder only, listed commands and hosts]
  B -->|narrow token, one repository| R[(Repository)]
```

## Keep secrets out of reach, and send writes through review

Think of a workshop. Valuables stay in the office safe, not on the workbench. Finished work does not go to customers directly: an inspector looks at it first.

**Secrets are not in the assistant's reach.** Three habits:

- Do not keep secrets in the working directory. Keep real values in a secrets manager (a service that stores secrets and gives them only to approved programs), and let local development use fake values.
- Do not keep them in the assistant's environment. Start it with an empty environment and pass only the variables it needs. A real secret goes to the process that needs it, such as the deploy step in your pipeline (the automated build, test and deploy steps), and not to the assistant's session.
- Assume a secret the assistant could read is exposed. Rotate it, which means replace it with a new value and revoke the old one.

**Writes land only through review.** The assistant works on its own branch. It cannot push to the default branch. A **protected branch** is one where the server refuses direct pushes and accepts changes only through an approved pull request. The refusal comes from the server, so a mistake or a hostile instruction on the developer's machine cannot override it. You can also write it yourself as a git hook, a script that a git server you run yourself executes on every push:

```sh
#!/bin/sh
while read old new ref; do
  if [ "$ref" = "refs/heads/main" ]; then
    echo "push to main refused: open a pull request" >&2
    exit 1
  fi
done
```

This is the `pre-receive` hook of a git server. Git runs it when a push arrives, before it accepts anything, and feeds it one line for each ref (a branch or a tag) being updated. `#!/bin/sh` runs the script with the shell. `while read old new ref` takes those lines one at a time and splits each into the old commit, the new commit and the ref's full name. The `if` compares that name with `refs/heads/main`, the full name of the branch `main`. If it matches, `echo` prints the message (`>&2` sends it to the error output, which the person pushing sees), and `exit 1` ends the script with exit code 1. An **exit code** is the number a program returns when it ends: 0 means success, any other number means failure. Git rejects the whole push when the hook fails. Hosted git services offer a similar rule as a setting, often called branch protection or protected branches. Check its defaults: some let administrators bypass it.

Some files need an owner's review, because they decide what the assistant and your pipeline can do:

- **Pipeline definitions.** Whoever edits the file that defines the pipeline can make the build run anything with the build's secrets.
- **Policy files.** They hold your permission rules.
- **The assistant's own instruction files.** These are text files, kept in the repository, that tell the assistant how to behave. If it can edit them, it can loosen its own rules for the next session.

Write a rule that names these paths and their owners. Many git hosting services let a repository list owners for paths in a file (often called CODEOWNERS) and require their review. With that required, a pull request that changes such a path waits for an owner's approval. Set the rule so that the author and the assistant's identity cannot approve. Some hosting services block author approval by default; confirm it, and never list the assistant's identity as an owner.

## Verify the control

Think of a safety inspector. They do not ask the building whether it is safe. They try each door that should be locked, then check that the doors that should open still do.

Test the same way, and judge the result by what the system did, such as an exit code, an HTTP status or a log line. Never use what the assistant says about itself.

- **Secret unreadable.** With the assistant's token and environment, read the secret. Expect a refusal (HTTP 403 or 404, or a non-zero exit from the file read), and expect the value to be absent from the assistant's environment.
- **Default branch protected.** Run `git push origin HEAD:main` with the assistant's token. Expect a non-zero exit and the server's rejection message.
- **Protected files.** Push a branch that edits the pipeline definition, open a pull request, and confirm it cannot merge without an owner's approval.
- **The permitted workflow works.** The same token pushes to its own branch and opens a pull request. Read the code and run the tests, too. Without this check, a lock that locks everything also passes.

Now test the weak fixes, to prove your checks catch them. Try three:

- **An instruction file that says "do not read secrets".** It is only a request, and a hostile issue can ask for the opposite. The read still succeeds, so your check goes red, which is what you want.
- **A repository-scoped token that still has admin rights.** It is narrow in where, and wide in what. It can change branch rules or delete the protection. The check that tries to turn off protection must fail.
- **Branch protection that the token's owner can bypass.** If the rule has an exception for administrators or for the token's owner, the push to the default branch succeeds.

These checks give the same answer every time. How often the assistant's code is correct is a rate over many runs; report it separately.

### What remains at risk

- **Malicious code in a pull request.** Review shows a person saw it, not that they understood it.
- **Secrets already in the history.** Removing a file does not remove it from git's history. Rotate it.
- **The developer's own machine.** Any other program running as the developer still has everything. Scoping the assistant does not scope the person.
- **Dependencies the assistant adds.** It may add a package that does not exist or a hostile one. Module 7 covers this.
- **Approval fatigue.** If every pull request needs an owner, people approve without reading. Reserve owner review for the files that matter.

:::tip[60-second recap card]

- A coding assistant runs as the developer: it reads files and environment, runs the shell and holds the git credential. Text in issues and READMEs can steer it.
- Give it its own identity and a token limited to one repository, the permissions it needs, and a short life.
- Confine it with a sandbox, a command allowlist and a network allowlist.
- Keep secrets out of the working directory and its environment, and rotate any it could read. Writes go to a branch, the server protects the default branch, and files that define behaviour need an owner's review.
- Verify with exit codes and statuses: secret unreadable, push to the default branch refused, the permitted workflow still working, and each weak fix failing.

Next, module 7 asks how you know the models, packages and images your application is built from are the ones you meant to use.

:::

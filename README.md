# AI Hygiene

AI Hygiene gives Codex a consistent way to investigate bugs, make changes, and review code across your projects. The working agreements set your standards. The [Engineer skill](.agents/skills/engineer/SKILL.md) picks the steps for each request. You can read and edit the whole workflow in Markdown.

## Try Engineer in this repository

Open this folder in Codex and start a new chat. Type `@engineer` in the desktop app and select the skill. In the CLI, use `$engineer`. The skill lives in the repository, so you can try it without installing a plugin or changing your personal settings.

> @engineer Review the setup commands in README.md. I already have a personal AGENTS.md and semantics.md. What would happen to each file?

Expect a read-only review that points to the checks that preserve your files. In a project with code, you can ask for a fix instead.

> @engineer Fix the checkout total. A spending cap of zero must waive the charge. Omitting the cap should still charge the full amount.

For that request, Engineer should reproduce the charge, demonstrate a failing regression test, fix the cause, and verify both cases. A request to fix the code leaves publication and merging up to you.

## Customize a workflow

Edit the [skill instructions](.agents/skills/engineer/SKILL.md) to change how Engineer picks a workflow. Each workflow has its own file. After an edit, try the [sample tasks](tests/engineer.md) to check how the skill handles a bug fix, a security review, and a merge decision.

| Workflow | What it does |
| --- | --- |
| [Investigate](.agents/skills/engineer/references/investigate.md) | Trace a failure to the first decision that explains it. |
| [Design](.agents/skills/engineer/references/architect.md) | Compare options against the same constraints and pick a reversible first step. |
| [Implement](.agents/skills/engineer/references/implement.md) | Choose the starting test for a fix, feature, refactor, or performance change. |
| [Review](.agents/skills/engineer/references/review.md) | Check suspected regressions against callers and tests before reporting them. |
| [Security](.agents/skills/engineer/references/security.md) | Check who can access a resource and what happens when access is denied. |
| [Verify](.agents/skills/engineer/references/verify.md) | Match the evidence to the files, staged change, PR head, or merge candidate under consideration. |

The skill guides Codex. Git hooks, CI, and branch protection enforce the checks you configure in each project.

## How the guides fit together

- The [working agreements](AGENTS.md) cover security, implementation, verification, and communication. Engineer follows the active project's instructions and uses these agreements to fill gaps.
- The engineering reference groups 70 principles from *The Pragmatic Programmer* by the decision at hand, such as choosing a module boundary or figuring out why a test failed. [pragmatic-principles.md](pragmatic-principles.md)
- The voice template asks for three short samples in your own words. Codex uses your personal copy when explaining a decision or drafting a message on your behalf. [semantics.example.md](semantics.example.md)

## Use the guides across projects

With Codex installed, open a shell at the root of this repository. These commands copy missing guides into the default Codex directory.

```sh
guide_dir=~/.codex
mkdir -p "$guide_dir"
for file in AGENTS.md pragmatic-principles.md semantics.example.md; do
  [ -e "$guide_dir/$file" ] || cp -n "$file" "$guide_dir/"
done
[ -e "$guide_dir/semantics.md" ] || cp -n "$guide_dir/semantics.example.md" "$guide_dir/semantics.md"
```

Open `~/.codex/semantics.md` and replace the prompts with your own writing. If you already maintain any of these guides, compare your copies with the files above and merge the changes you want.

## Make Engineer available across projects

This step is optional. From the root of this repository, link the skill into your personal [Codex skills directory](https://developers.openai.com/codex/skills). The link follows edits and branch changes in this checkout, so use a checkout you trust. The commands leave an existing skill with the same name alone.

```sh
skill_dir="$HOME/.agents/skills"
mkdir -p "$skill_dir"
if [ ! -e "$skill_dir/engineer" ] && [ ! -L "$skill_dir/engineer" ]; then
  ln -s "$PWD/.agents/skills/engineer" "$skill_dir/engineer"
fi
```

Start a new chat in another project and select Engineer. Ask what it would check before committing a bug fix. The answer should cover the failing and passing regression test, the staged snapshot, and a redacted secret scan. If the skill is missing, restart Codex and check that the link points to this checkout.

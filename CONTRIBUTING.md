# Contributing

Thanks for taking the time to contribute; the [Open Source Spirit](https://opensource.org/ "Open Source Initiative: open-source definition and standards") is what I rely on to keep these projects going in an effort to ensure they are maintained alongside other full-time responsibilities, while also remaining available to all.

Most of my projects are built around accessibility needs, thanks to the circumstantial UX advantage and the sad truth that most things built in this area are done without consulting the end-users who would benefit from them most. Even for the ones that aren't accessibility-focused, inclusive design using WOE (Write Once, for Everyone) is the core of my development principles. A **must-have**, not a **could-have**. This is one key guideline I expect all contributors to honor, and therefore the first thing inspected in any PR.

<details>
<summary>What WOE means in practice</summary>

- Not a dedicated app for disabled users, and not one that isolates them.
- One app for as many people as possible to use—baked into the system rather than retrofitted, so that we all may eat at the same table.

</details>

Speaking of expectations:

## Accessibility Is a First-Class Requirement

By accessibility, I mean specifically blind and low-vision screen-reader accessibility. Other accessibility fixes are 100% welcome as well, as long as they are well explained. I use screen-reader accessibility as the primary target because this is what I have experience with.

So if you use a screen reader (NVDA, JAWS, Narrator, VoiceOver, Orca), Braille display, or keyboard-only navigation and something fights you, that is a bug worth filing, even if it seems minor. Every user-facing change should preserve:

- Clear, descriptive labels and accessible names on all controls
- Full keyboard navigation without focus traps or mouse-only actions
- Clean structural outlines (headings, landmarks, and semantic HTML where applicable)
- Proper handling of dynamic fields (ARIA on the web, or abstraction libraries such as [Prism](https://github.com/ethindp/prism) that send text directly to the screen reader)
- For more info on accessibility on the web side, consider reading the [Web Content Accessibility Guidelines 2.2](https://www.w3.org/TR/WCAG22/)
- See [ACCESSIBILITY.md](./ACCESSIBILITY.md) for the full account-wide accessibility statement, supported environments, and barrier reporting process.

## Reporting Bugs & Suggesting Features

- Check the existing issues on that repository's Issues tab first to avoid duplicates.
- When filing a bug, include your OS, screen reader (if applicable), and steps to reproduce. The issue forms will prompt you for these automatically.

## Submitting Pull Requests

1. Fork the repository and create a focused branch from `main`. Pull requests from a fork's `main` branch are unlikely to be accepted.
2. Keep dependencies scoped locally (e.g., `uv venv` for Python projects, standard `cargo` workflows for Rust) rather than modifying global environments or committing dependency scaffolding.
3. Before opening it, run the project's test suite and any accessibility checks, and add new tests (accessibility or otherwise) for your PR.
4. Keep commits small and focused on one logical change using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/ "Conventional Commits v1.0.0 specification") delimiters (`feat`, `fix`, `docs`, etc.), with clear short messages.
5. In your PR description, explain **what** changed, **why**, and **how you tested it** (including screen-reader or keyboard verification if the change touches UI or output).
6. **Honor the License**: We all enjoy building things and the validation that comes from people approving of them. Unfortunately, especially after the emergence of certain technologies in the past few years, this has driven people to carelessly fork their own copies of source repos without even providing credit. Please do not do this; it is disrespectful to the hard work put into the project and to the ideas themselves. The repository is open source for a reason; there is nothing to reverse engineer. I welcome your contributions and would love to see your name on the contributor list. Follow the standard flow (fork, feature branch, PR); if you don't hear back, see [SUPPORT.md](./SUPPORT.md) for the escalation timeline.

## Licensing

Every repository has its own `LICENSE` file, and that is the license your contribution is released under. By opening a pull request you agree that your changes go in under that same license. You keep the copyright on what you wrote (I do not ask for copyright assignment), and your name stays in the history and on the contributor list. If I ever change a project's license, I will ask every contributor whose code is in it first.

Leave the license and copyright notices alone. If a project's source files start with a license header, new files get the same one, and a PR should not remove or rewrite existing headers or the `LICENSE` file. If you bring in code from somewhere else (a library, a forum answer, another project), say where it came from and under what license in your PR description, and do not add anything whose license does not fit the project's. The same goes for AI output that reproduces someone else's code.

## AI

Let us then address the [Elephant](https://github.com/google/elephant-goldfish-model "Google Elephant Goldfish model repository") in the room:

- You are allowed and even encouraged, though not pressured, to use artificial intelligence in your workflows.
- As mentioned above, however, ideas are the most valuable commodity. Therefore, I would like to see your own unique ideas in your feature request or implementation—ones that you thought of or came up with and used an LLM to crystallize.
- That being said, use of AI in your code **must** be properly cited. Tell me that you used AI: if throughout, say so; if for specific subfeatures or files, mention which ones.
- You can also tell me which model, parameters, or cite in the files themselves which parts were assisted by AI. That part is optional, and as an added bonus helps others see how models are performing.
- Ultimately, any and all code you submit for the repo you are responsible for.
- You are required to review LLM-generated code thoroughly and understand it. I require **your** voice in the PR to come through one way or another. You may use an LLM to help you write, but obvious LLM-isms make it clear when an LLM did the majority of the writing. Arguments about nuances and writing style will not be entertained. You may be asked to explain your rationale and justify your design choices, and should be able to articulate yourself clearly without purely LLM-generated walls of text.
- If English is not your first language, that is completely fine. It isn't my first language either. I value and respect who you are on the inside far more than how well you use a language. Words are a limited medium, and they can't always carry that. I would much rather read your own English, however far from the rulebook, than polished AI prose; it sounds like you, and I don't mind taking a little longer to understand it. If you do use a translator or an LLM to help with your English, just say so up front. It may come out sounding more like a machine than you meant (which you might not be able to tell), and that's alright as long as you can explain your change in your own words when I follow up. Short, plain answers are enough.

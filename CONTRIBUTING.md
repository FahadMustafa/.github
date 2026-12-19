# Contributing

Thanks for helping. These projects are small websites about Islam, so a wrong fact costs more than a missing feature. Corrections with a good source are the most useful thing you can send.

## Reporting a problem

Open an issue and pick the form that fits:

- **Content correction**: something on a page is wrong, unclear or badly translated. Give the page URL and a source for the correction.
- **Bug report**: something is broken or looks wrong in a browser.
- **Suggestion**: an idea for a new feature or page.

Security problems go through the **Report a vulnerability** form on the repository's Security tab, never a public issue. See [SECURITY.md](SECURITY.md).

## Sending a change

1. Fork the repository and create a branch from `main`.
2. Read the repository's `README.md` first. It holds the content rules (which sources count, how to cite them, how both languages must stay in step). Changes that ignore them will be sent back.
3. Make the change and run the same checks CI runs. For the Node projects that is `npm ci && npm run check && npm test && npm run build`; the README names any others.
4. Write commit messages and the pull request title as [Conventional Commits](https://www.conventionalcommits.org/): `fix(quran): correct the German translator's name`. The pull request title becomes the commit message when it is merged.
5. Open a pull request against `main` and fill in the template.

Small pull requests get reviewed faster than large ones. For anything bigger than a fix, open an issue first so we can agree on the approach before you spend the time.

## Content changes

- Cite a source for every factual claim: the Quran with surah and ayah, a hadith with its collection, number and grade, or a named scholarly work with a page or URL.
- Do not paste text from a source whose licence does not allow it. Link to it instead.
- Keep the tone plain and respectful. No polemics.

## Licence

By sending a contribution you agree that it is published under the repository's licences: code under the MIT licence and original written content under CC BY-SA 4.0, as the README's Licence section sets out.

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

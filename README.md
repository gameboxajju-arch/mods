# Starling Mods

The community mod index for Starling

## Note

Each mod is a Markdown file in `_mods/`

A workflow keeps the download links up to date from each mod's latest GitHub release

## Add a mod

1. Make sure your mod is on GitHub with a release that includes a `.smod` file
2. Copy `_mods/examplemod.md` to `_mods/<your-mod-id>.md`. It's the template, so just replace its values with your mod's details
3. Open a pull request. Mods are reviewed before they're listed

## Request a mod

Search the [Sunrise Registry](https://playsunrise.net/mods) first

If it isn't there, open a mod request issue or request mod on our official form: [Request Mod](https://starling.vasys.ru/req-mods)

## Run locally

You need **Ruby** and **Bundler** to run this site

```bash
bundle install
bundle exec jekyll serve
```

This will also install **Jekyll**, a static site generator

## License

Licensed under [MIT](LICENSE)

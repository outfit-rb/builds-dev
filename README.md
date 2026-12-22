# Outfit's rubies of Ruby's master

The [releases here](https://github.com/outfit-rb/builds-dev/releases) have Outfit's rubies of [Ruby](https://www.ruby-lang.org/)'s master branch, for developers who test their software on the next Ruby before its release. A ruby is Ruby in a folder that runs from anywhere. The repository has the commit of Ruby's master that the rubies are built from, with the other version pins, licenses, and notices, and the workflows that build and release them.

## Documentation

- [Run a program on Ruby's master](https://github.com/outfit-rb/.github/blob/trunk/docs/how-to/run-on-rubys-master.md): install these rubies, run your tests on them, and find the change in Ruby that broke them.
- [Releases](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/releases.md): platforms, file names, versions, and URLs.
- [Rubies](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/rubies.md): what is in a ruby on each platform.
- [Licenses in a ruby](https://github.com/outfit-rb/.github/blob/trunk/docs/explanation/licenses-in-a-ruby.md): what you distribute when you distribute a ruby.
- [Outfit's documentation](https://github.com/outfit-rb/.github/blob/trunk/docs/README.md): everything else, the rubies of Ruby's releases included.
- [Changelog](CHANGELOG.md): what changes in each release.
- [Get help](https://github.com/outfit-rb/.github/blob/trunk/docs/README.md#get-help) with a question or a problem.

Report a vulnerability privately, as the [security policy](SECURITY.md) says. To change how these rubies are released, read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Outfit's code here is under [AGPL-3.0-or-later](LICENSES/AGPL-3.0-or-later.txt) and its documentation under [CC-BY-SA-4.0](LICENSES/CC-BY-SA-4.0.txt). Files that go into a ruby have other licenses: [`REUSE.toml`](REUSE.toml) gives the license of every file.

## How this was made

I use three words for how code and prose comes to exist. Code or prose I wrote, I typed by hand, with nothing generated. Code or prose I wrought, an AI agent generated while I iterated with it, and I reviewed every change before committing it, so I take responsibility for every diff. Code or prose I requested, an agent built with little or no review from me, in the style of a "dark factory."

The version pins, license map, and workflows here, and this README, were requested. Agents built them from my goals and decisions, with little review of the diffs. In place of review, a release has only rubies that built and passed [ruby/spec](https://github.com/ruby/spec), but for [the examples listed with a reason](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/ruby-spec.md). [declare-ai.org](https://declare-ai.org/1.0.0/total.html).

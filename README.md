# teosiyan.com

My personal website, built with Jekyll and hosted on [GitHub Pages](https://teosiyan.com/).

## Running locally

Use Ruby 3.4.12 from `.ruby-version` and Bundler 2.6.9 from `Gemfile.lock`.

On macOS with Homebrew:

```sh
brew install ruby@3.4
export PATH="$(brew --prefix ruby@3.4)/bin:$PATH"
gem install bundler -v 2.6.9
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Open http://127.0.0.1:4000/. The PATH setting applies to the current shell.

To build without starting a server:

```sh
bundle exec jekyll build
```

GitHub Pages publishes the `master` branch. The `github-pages` gem controls the Jekyll and plugin versions. To refresh dependencies, run `bundle update`, then check the generated site before publishing.

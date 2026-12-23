# frozen_string_literal: true

source "https://rubygems.org"
gemspec

gem "jekyll", ENV["JEKYLL_VERSION"] if ENV["JEKYLL_VERSION"]
gem "kramdown-parser-gfm" if ENV["JEKYLL_VERSION"] == "~> 3.9"
gem 'jekyll-sitemap'

# Liquid 4 (used by Jekyll 4) requires bigdecimal, which Ruby 3.4 no longer
# ships as a default gem.
gem "bigdecimal"


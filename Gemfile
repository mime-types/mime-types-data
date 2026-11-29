# -*- ruby -*-
# frozen_string_literal: true

# NOTE: This file is not the canonical source of dependencies. Edit the Rakefile, instead.

source "https://rubygems.org/"

if ENV["DEV"]
  gem "mime-types", path: "../ruby-mime-types"
else
  gem "mime-types", "~> 3.7", ">= 3.7.1"
end

# hoe-halostatue 3 uses syntax (rightward pattern matching, argument forwarding with
# leading arguments) that is not available on older Rubies.
gem "hoe-halostatue", "~> 2.0" if RUBY_VERSION < "3.1"

gemspec

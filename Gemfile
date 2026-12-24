source "https://rubygems.org"

# Keep bundler on 2.x, the version Gemfile.lock was written with.
gem "bundler", "~>2.5"
gem "fastlane", "~>2.242.0"
gem "slather", "~>2.7.2"
# nokogiri 1.13.x ships no precompiled gem for current arm64-darwin / Ruby 3.2
# CI runners and fails to build from source there; use a modern line that has
# precompiled binaries for both arm64-darwin and x86_64-linux.
gem "nokogiri", "~>1.18"

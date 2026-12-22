# frozen_string_literal: true
source "https://rubygems.org", cooldown: 4

gem "archivesspace-client"
# Pin to SHA of v0.5.0-rails-8 tag. Pinning to the tag name causes issues with renovate
gem "arclight", github: "pulibrary/arclight", ref: "fe2faac31ffb2bdae02fe6eeb9ae241cd3d0d47b"
gem "blacklight", "~> 7.42"
gem "blacklight_dynamic_sitemap"
gem "blacklight_range_limit", "~> 7.1"
gem "bootsnap", ">= 1.1.0", require: false
gem "bootstrap", "~> 4.6"
gem "change_the_subject"
gem "connection_pool", "< 4"
gem "datadog", require: "datadog/auto_instrument"
gem "devise", ">= 4.7.1"
gem "devise-guests", "~> 0.6"
gem "dotenv-rails", groups: [:development, :test]
gem "email_validator"
gem "faraday"
gem "health-monitor-rails"
gem "honeybadger"
gem "jbuilder", "~> 2.5"
gem "jquery-rails"
gem "msgpack"
gem "omniauth", "2.4.3"
gem "omniauth-cas", "3.0.2"
gem "omniauth_openid_connect"
gem "omniauth-rails_csrf_protection"
gem "open3"
gem "opentelemetry-exporter-otlp"
gem "opentelemetry-instrumentation-all"
gem "opentelemetry-sdk"

gem "pg"
gem "popper_js"
gem "puma"
gem "rails", "~> 8.1.0"
gem "rails_semantic_logger"
gem "redis-namespace"
gem "rsolr", ">= 1.0", "< 4"
gem "rubytree"
gem "rubyzip", ">= 1.3.0"
gem "sassc-rails"
gem "sass-rails", "~> 6.0"
gem "sidekiq", "~> 8.0"
gem "simple_form"
gem "terser"
gem "twitter-typeahead-rails", "0.11.1"
gem "tzinfo-data"
gem "vite_rails"
gem "whenever", require: false

group :development, :test do
  gem "benchmark-ips"
  gem "byebug"
  gem "debug", require: "debug/prelude"
  gem "rails-controller-testing"
  gem "rspec-rails"
end

group :development do
  gem "bcrypt_pbkdf"
  gem "capistrano", "~> 3.10", require: false
  gem "capistrano-passenger", require: false
  gem "capistrano-rails", "~> 1.4", require: false
  gem "capistrano-rails-console"
  gem "ed25519"
  gem "factory_bot_rails"
  gem "foreman"
  gem "listen"
  gem "pry-byebug"
  gem "pry-rails"
  gem "solargraph"
  gem "spring"
  gem "web-console", ">= 3.3.0"
end

group :test do
  gem "axe-core-api", "4.14.0"
  gem "axe-core-rspec", "4.14.0"
  gem "capybara", ">= 3.18"
  gem "openssl" # fix cert error with webmock
  gem "rspec_junit_formatter"
  gem "selenium-webdriver"
  gem "simplecov", require: false
  gem "timecop"
  gem "webmock"
end

group :development, :test do
  gem "bixby", "~> 5.0.2"
  gem "database_cleaner"
end

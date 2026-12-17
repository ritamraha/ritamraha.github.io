require "rubygems"
require "bundler/setup"
require "jekyll"

desc "Build the site into _site (production settings)"
task :generate do
  ENV["JEKYLL_ENV"] = "production"
  Jekyll::Site.new(Jekyll.configuration({
    "source"      => ".",
    "destination" => "_site"
  })).process
end

# Publishing is done by .github/workflows/deploy.yml on every push to `source`.

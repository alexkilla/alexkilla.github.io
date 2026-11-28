# syntax=docker/dockerfile:1
# Production image for curriculum.alexkilla.dev
# Build from the repo root:  docker build -f deploy/curriculum/Dockerfile -t curriculum .

# ---- build stage: Jekyll (Ruby pinned to match .ruby-version) ----
# The full (non-slim) image already ships gcc/make/libxml2, so no apt-get is
# needed. Debian buster repos are archived, so avoiding apt keeps this buildable.
FROM ruby:2.6.5 AS build
WORKDIR /src
RUN gem install bundler -v 1.17.2
COPY Gemfile Gemfile.lock ./
# The lockfile pins nokogiri to aarch64; compile for whatever platform builds it.
RUN bundle config force_ruby_platform true \
 && bundle install --jobs 4 --retry 3
COPY . .
RUN JEKYLL_ENV=production bundle exec jekyll build --destination /out

# ---- runtime stage: static files behind nginx ----
FROM nginx:1.27-alpine
COPY deploy/curriculum/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /out /usr/share/nginx/html
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1/ >/dev/null || exit 1

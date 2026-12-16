# Weapon: Web Hardening

Production configuration the Rails Security Guide mandates and no engine meaningfully checks. The files to read are few and cheap: `config/environments/production.rb`, `config/initializers/` (CSP, session store, filter parameters), `config/routes.rb` (mounted dashboards), `ApplicationController`. A vibecoded app ships with whatever the generator left — including everything that was generated *commented out*.

Reference: Rails Security Guide — link findings to its sections (https://guides.rubyonrails.org/security.html).

## Transport and cookies

- **`config.force_ssl` not `true` in production** — session cookies travel over HTTP; HSTS absent. One line, high impact. (Behind a proxy, check `assume_ssl` too.)
- **Backing-service connections in cleartext** — read `config/database.yml`, `config/cable.yml`, and Redis/cache config: Postgres without `sslmode: verify-full`, MySQL without `VERIFY_IDENTITY`, Redis without `ssl: true`. App↔database traffic in cleartext leaks every row in transit; visible in config, missed by every engine.
- **Session cookie flags**: `secure`, `httponly`, and an explicit `SameSite` on the session store config. Cross-check with `arsenal/authentication.md` for fixation/store issues.
- **Server-side session store without an explicit `same_site:`** — before Rails 8.1.4.1/8.0.5.2, `config.action_dispatch.cookies_same_site_protection` reached only `CookieStore`: `:cache_store`, `:mem_cache_store`, `redis-session-store` and other `AbstractStore`-based stores sent the session cookie with **no SameSite at all** ([GHSA-gmj8-hvj3-49mw](https://github.com/rails/rails/security/advisories/GHSA-gmj8-hvj3-49mw)). On an unpatched Rails, set it on the store itself.

  ```ruby
  config.session_store :cache_store, key: "_app_session"                       # Problem (< 8.1.4.1) — no SameSite on the cookie
  config.session_store :cache_store, key: "_app_session", same_site: :lax     # Fix — explicit, independent of the framework default
  ```

```ruby
# Problem — production serves over HTTP: session cookies travel in cleartext, HSTS absent
# config/environments/production.rb
config.force_ssl = false   # (or left commented out by the generator)

# Fix — force TLS app-wide (sets Secure cookies + HSTS in one line)
config.force_ssl = true
```

## Headers and CSP

- **Content-Security-Policy**: Rails generates `config/initializers/content_security_policy.rb` *commented out* — the most common state is "exists, disabled". Flag CSP absent, or stuck in `report_only` with nobody reading reports.
- Default header set (X-Frame-Options, X-Content-Type-Options) is fine out of the box — flag code that *removes* defaults.

```ruby
# Problem — the generated CSP initializer ships entirely commented out: no policy at all
# config/initializers/content_security_policy.rb
# Rails.application.config.content_security_policy do |policy|
#   policy.default_src :self
# end

# Fix — enable a real policy (don't sit forever in report_only with nobody reading reports)
Rails.application.config.content_security_policy do |policy|
  policy.default_src :self
  policy.script_src  :self
end
```

## CSRF and hosts

- `protect_from_forgery` skipped (`skip_before_action :verify_authenticity_token`) with a broad `only:`/`except:` list — legitimate for token-authenticated APIs, a hole for cookie-authenticated actions.
- **Host authorization** (`config.hosts`) cleared or wildcarded in production — DNS-rebinding protection off.
- **Client IP read from a raw header** — `request.headers["X-Forwarded-For"]`, `request.env["HTTP_X_FORWARDED_FOR"]` or `X-Real-IP` used for a rate limit, an IP allowlist, an audit trail or fraud scoring. Any client sets those headers; only `request.remote_ip` walks the proxy chain and runs the spoofing check (since 8.1.4.1 it also rejects a `Forwarded`/`X-Forwarded-For` conflict, [GHSA-2gff-2mmg-m73p](https://github.com/rails/rails/security/advisories/GHSA-2gff-2mmg-m73p)). Also flag `config.action_dispatch.ip_spoofing_check = false` and a `trusted_proxies` list wider than the real load balancers (`0.0.0.0/0`, a whole cloud range).

  ```ruby
  rate_limit to: 5, within: 1.minute, by: -> { request.headers["X-Forwarded-For"] }  # Problem — attacker rotates the header, limit never trips
  rate_limit to: 5, within: 1.minute, by: -> { request.remote_ip }                     # Fix — the proxy-aware, spoof-checked IP
  ```

```ruby
# Problem — CSRF protection disabled on a cookie-authenticated controller → forgeable state changes
class TransfersController < ApplicationController
  skip_before_action :verify_authenticity_token   # not a token-only API: this is a hole
end

# Fix — keep CSRF on for cookie-auth actions; skip only for genuinely token-authenticated APIs
class TransfersController < ApplicationController
  protect_from_forgery with: :exception
end
```

## Exposure through config

- **Unauthenticated mounted dashboards** — `mount Sidekiq::Web`, `mount MissionControl::Jobs::Engine` (the Solid Queue dashboard, default in Rails 8), PgHero, Flipper UI in `routes.rb` without an authentication constraint: confirmed-critical territory (job args often contain PII; some dashboards can retry/discard jobs or execute things), not a config nit. On a modern Rails 8 app the exposed dashboard is usually Mission Control, not Sidekiq — check for both.
- **Debug/console gems reachable in production** — `web-console`, `better_errors`, `binding_of_caller` in the default or `production` Gemfile group (not confined to `:development`), or `config.web_console.*` left enabled: an exposed console is remote code execution. Read the Gemfile groups and the production config. Confirmed-critical.
- `config.consider_all_requests_local = true` in production — stack traces to users.
- `config.filter_parameters` missing the app's actual sensitive fields (tokens, documents, card data) — secrets in logs.

```ruby
# Problem — Sidekiq's web UI mounted with no auth: job args (often PII) exposed to anyone who finds
# the path, and the dashboard can retry/kill jobs. config/routes.rb
mount Sidekiq::Web => "/sidekiq"

# Fix — gate it behind authentication (admins only)
authenticate :user, ->(u) { u.admin? } do
  mount Sidekiq::Web => "/sidekiq"
end
```

## Browser and proxy caching of authenticated content

Sensitive pages (account, payment, anything behind login) cached client-side or by an intermediary leak after logout or on shared machines. No engine checks this.

- Sensitive responses without `Cache-Control: no-store, private` (Rails doesn't set this by default for authenticated pages).
- Token-bearing URLs (password reset, email confirmation, magic links) without `<meta name="robots" content="noindex, nofollow">` — they get indexed and land in search results / referrer logs.
- `autocomplete="off"` missing on sensitive form fields (payment, SSN) where browser storage is a real exposure.
- `config.action_controller.default_url_options` host unset (host-header injection in generated links) and `asset_host` unset (cache-poisoning surface).
- **A publicly cached action that negotiates its format** — `expires_in …, public: true` (or a CDN caching on path) on an action with `respond_to` that picks HTML/JSON/JS from the `Accept` header. Without `Vary: Accept`, the shared cache stores whichever representation came first and serves it to everyone: the JSON body lands where the HTML page should be, or a JS response gets cached for a page. Rails before 8.1.4.1 omitted `Vary` when the request carried no usable `Accept` ([GHSA-r9jg-fmfx-2gv6](https://github.com/rails/rails/security/advisories/GHSA-r9jg-fmfx-2gv6)). Put the format in the URL (`/posts.json`) for anything a shared cache holds, or set `Vary` yourself.

  ```ruby
  expires_in 1.hour, public: true; respond_to { |f| f.html; f.json }            # Problem — one URL, two bodies, one cache entry
  expires_in 1.hour, public: true; response.headers["Vary"] = "Accept"         # Fix — or route the format through the URL
  ```
- **A page that renders a form, HTTP-cached** (`fresh_when`/`stale?`/`etag` on an action whose view has a `form_with`) — a returning visitor gets the cached page with a stale `authenticity_token`, and the next submit fails with `InvalidAuthenticityToken` (422). Don't HTTP-cache pages that carry a form.

```ruby
# Problem — an authenticated page is cacheable: it lingers in the browser/proxy after logout
def show
  @statement = current_user.statements.find(params[:id])   # no cache directives → shared-machine leak
end

# Fix — mark sensitive responses uncacheable
def show
  @statement = current_user.statements.find(params[:id])
  response.headers["Cache-Control"] = "no-store, private"
end
```

```ruby
# Problem — a form page is HTTP-cached: a returning visitor's stale CSRF token 422s on submit
def edit
  @post = current_user.posts.find(params[:id])
  fresh_when @post
end
# Fix — don't HTTP-cache a page that renders a form
def edit
  @post = current_user.posts.find(params[:id])
end
```

## Files

- Uploads: no content-type/extension allowlist, or user-uploaded HTML/SVG served from the app's own domain (stored XSS). And the `content_type` an allowlist validates is the **client-supplied header** — `malware.exe` renamed `pic.jpg` passes it; sniff the magic bytes (Marcel) for security-critical uploads. ActiveStorage/CarrierWave validations are semantic — Brakeman won't see their absence.
- **Public storage bucket** — `public: true` in `config/storage.yml` disables URL signing: every uploaded file is world-readable forever to anyone who learns the URL. Use `public: false` + short-TTL signed URLs for user content.
- **Uploaded media handed to ImageMagick or FFmpeg without a format allowlist** — the converter picks its decoder from the file's *content* (ImageMagick) or its *extension* (FFmpeg), and some decoders read other files, fetch URLs or run Ghostscript. Active Storage analyzes an image at attach time, so the upload alone reaches the decoder, with no variant call in the app. Rails 8.1.4.1/8.0.5.2 ship an ImageMagick `policy.xml` and an ffmpeg format allowlist ([GHSA-f3w6-w445-fwh9](https://github.com/rails/rails/security/advisories/GHSA-f3w6-w445-fwh9), [GHSA-3f4q-8x5m-76v8](https://github.com/rails/rails/security/advisories/GHSA-3f4q-8x5m-76v8), [GHSA-v924-7rp8-4mxh](https://github.com/rails/rails/security/advisories/GHSA-v924-7rp8-4mxh)); flag what switches that protection off or never gets it: `config.active_storage.ffmpeg_allowed_formats = nil`, a custom `MiniMagick.cli_env`/`cli_prefix`, GraphicsMagick (ignores ImageMagick policies), a host `policy.xml` that re-allows `PS`/`PDF`/`MSL`/`URL`, and the app's own code calling `convert`/`ffmpeg` on a tempfile named after `original_filename`.

  ```ruby
  Tempfile.new(["up", File.extname(upload.original_filename)])  # Problem — the uploader picks the decoder (.avs, .mvg) for ffmpeg/convert
  Tempfile.new("up")                                              # Fix — no uploader extension; name the format yourself (ffmpeg -f mp4, convert png:)
  ```
- **Direct uploads with no size bound** — `direct_upload: true` writes straight to the bucket; the app only sees the blob afterwards. Without a `byte_size` validation the uploader fills the bucket. On Google Cloud Storage, Rails 8.1.4.1 enforces the declared length with `x-goog-content-length-range` ([GHSA-hfr4-8rjc-97m2](https://github.com/rails/rails/security/advisories/GHSA-hfr4-8rjc-97m2)); the bucket's CORS `responseHeader` must list it, or browser uploads break after the upgrade.
- `send_file` / `send_data` with user-influenced paths or filenames (Brakeman flags some; confirm the rest).
- **User-supplied markdown/HTML rendered unsafely** — `Redcarpet::Render::HTML` (instead of `::Safe`) on user content, `filter_html: false`, CommonMarker without `:SAFE`, or `sanitize` with an over-broad tag allowlist: stored XSS that Brakeman doesn't reliably catch at the library-config level.
- **Search highlight rendered with `html_safe`** — `pg_search_highlight.html_safe` (Postgres `ts_headline` under the hood) wraps matches in `<mark>` but does **not** escape the surrounding document text, so user content containing `<script>` renders. The `<mark>` markup being app-controlled does not make the content safe — sanitize the highlight, allowing only `<mark>`.

  ```erb
  <%= post.pg_search_highlight.html_safe %>                  <%# Problem — <mark> is safe, the content around it is not → XSS %>
  <%= sanitize(post.pg_search_highlight, tags: %w[mark]) %>  <%# Fix — render only the highlight markup %>
  ```
- **Rails `highlight` with a `:highlighter` that puts the match inside an attribute** — `highlight(text, params[:q], highlighter: '<a href="/search?q=\1">\1</a>')`. Before Rails 8.1.4.1, `\1` was substituted unescaped, so a match containing a quote closed the `href` and added attributes of its own ([GHSA-v6rj-xm57-3p59](https://github.com/rails/rails/security/advisories/GHSA-v6rj-xm57-3p59)). On an unpatched Rails, keep the match out of attributes. The same release also fixed `strip_tags` leaving `"` and `'` unencoded in an `html_safe` string ([GHSA-rq8q-p985-fjq7](https://github.com/rails/rails/security/advisories/GHSA-rq8q-p985-fjq7)): `strip_tags` output interpolated into an attribute or a `<script>` is the same hole.

  ```erb
  <%= highlight(post.body, params[:q], highlighter: '<a href="/search?q=\1">\1</a>') %>  <%# Problem (< 8.1.4.1) — match breaks out of href %>
  <%= highlight(post.body, params[:q]) %>                                               <%# Fix — default <mark>, or upgrade %>
  ```

```ruby
# Problem — no content-type allowlist: a user uploads .svg/.html served from your domain → stored XSS
class Document < ApplicationRecord
  has_one_attached :file   # accepts anything
end

# Fix — validate the content type; for security-critical uploads sniff magic bytes (header is client-set)
class Document < ApplicationRecord
  has_one_attached :file
  validates :file, content_type: ["image/png", "image/jpeg", "application/pdf"]  # + a Marcel magic-byte check
end
```

```yaml
# Problem — config/storage.yml: a public bucket serves user uploads unsigned, readable forever
amazon: { service: S3, bucket: myapp, public: true }
# Fix — keep the bucket private; Active Storage then hands out short-TTL signed URLs
amazon: { service: S3, bucket: myapp, public: false }
```

## Server-side request forgery (SSRF)

A controller or service that fetches a **user-supplied URL** server-side — link unfurl/preview, import-from-URL, avatar-from-URL, webhook registration, PDF/screenshot-from-URL, SSO metadata fetch — lets an attacker point it at internal targets: cloud metadata (`169.254.169.254` → IAM credentials), internal services, `localhost`, or `file://`. Brakeman flags some `Net::HTTP`/`open`/`open-uri` sinks but not the missing allowlist or the reachability. Trace every outbound request whose URL derives from params, a DB field, or user content. OWASP 2025 A10.

```ruby
# Problem — fetches whatever URL the user provides; an attacker reads cloud IAM credentials
def import
  body = Net::HTTP.get(URI(params[:url]))   # → http://169.254.169.254/latest/meta-data/iam/...
end

# Fix — allow only http/https, resolve the host, reject private/loopback/link-local, no redirects
def import
  uri = URI(params[:url])
  return head :bad_request unless %w[http https].include?(uri.scheme)
  ip = IPAddr.new(Resolv.getaddress(uri.host))
  return head :forbidden if ip.private? || ip.loopback? || ip.link_local?
  body = Faraday.get(uri.to_s) { |f| f.options.timeout = 5 }.body
end
```

Allowlist hosts where you can. The hand-rolled check above still has a gap — a DNS that resolves differently on the second lookup, or an HTTP redirect to an internal address, slips past it; the `ssrf_filter` gem closes both (it re-checks on every redirect). SSRF to cloud metadata is **confirmed-critical** — it yields IAM credentials. The model-driven variant — a tool that fetches a URL the LLM chose — is in `arsenal/ai.md`.

## Severity and remedies

Most findings here are the **hardening tier**: above quality findings, below demonstrated exploits. Two exceptions that rank as confirmed-critical when present: an unauthenticated Sidekiq/admin dashboard, and a cookie-authenticated action with CSRF skipped. Remedies are almost always one line in `production.rb` or `routes.rb` — say which line. For throttling, the named remedy is rack-attack.

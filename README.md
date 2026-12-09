# Publish to kan.fyi

Publish a directory of static files to your [kan.fyi](https://kan.fyi) site
from CI. The publish is judged by its **outcome** — the exit code says
whether the site is actually live, not merely whether an upload was accepted.

## GitHub Actions

```yaml
- uses: kanfyi/kan-publish-action@v1
  with:
    token: ${{ secrets.KANFYI_TOKEN }}
    site: abc12345          # your site's ID: the <id> in <id>.onkan.app
    dir: ./dist
```

Setup, once:

1. Create the site in your [dashboard](https://app.kan.fyi) — CI publishes
   to an existing site, it never creates one.
2. Mint a token at **Settings → Access tokens** and save it as the
   `KANFYI_TOKEN` repository secret. The token is shown exactly once, and it
   can publish to **every** site on your account — treat it like a password.
   Revoke it from the same page if it ever leaks.

The step holds a token that can publish to every site on your account, so:

- **Pin the action to a full commit SHA**, as GitHub recommends for any
  third-party action: `uses: kanfyi/kan-publish-action@<commit sha> # v1`.
  The action checks the `onkan` binary it downloads against the
  `checksums.txt` committed next to it, so a SHA pin fixes the binary too.
  A tag such as `@v1` runs whatever the tag points at when the job starts.
- **Run it only on code you trust**: on pushes to your own branches, never
  on `pull_request_target` or another event that builds a fork's pull
  request with your secrets, or a stranger's pull request can put its own
  pages on your site.

The action publishes a folder that is already built. Build it in a step of
its own, before this one, and keep the token off that step: the build runs the
app's own code and its dependencies.

```yaml
- run: npm ci
- run: npm run build
- uses: kanfyi/kan-publish-action@v1
  with:
    token: ${{ secrets.KANFYI_TOKEN }}
    site: abc12345
    dir: ./dist
```

The action's `url` output carries the live URL for later steps, and `outcome`
carries what became of the publish (`live`, `held`, `pending`, `failed`).

A single-page app built with a browser-history router (React Router,
TanStack Router, Vue Router) needs the site's single-page-app fallback, so a
refresh or a shared link to `/about` opens the app instead of a 404. Add
`spa: on` (or `--spa on` with the CLI); `spa: off` switches it off, and leaving
it out keeps whatever the site has. The setting stays with the site, like its
visibility.

The action reports usage to kan.fyi. Every run, `onkan` sends one anonymous
event: the command and the names of its flags, onkan's version, the system, the
CI service, the exit code, how long it took and the kind of error. Never a
file or folder name, a path, a flag's value, a site id, a token or an email
address. onkan prints a one-line notice saying so, but it lands in the job's
log, where nobody may read it. To turn it off, add `telemetry: off`, or set
`KANFYI_TELEMETRY=off` or `DO_NOT_TRACK=1` in the job's environment:

```yaml
- uses: kanfyi/kan-publish-action@v1
  with:
    token: ${{ secrets.KANFYI_TOKEN }}
    site: abc12345
    dir: ./dist
    telemetry: off
```

The step fails on anything but `live`. To handle a held or pending publish
without failing the job, let the step continue and branch on the outcome:

```yaml
- uses: kanfyi/kan-publish-action@v1
  id: publish
  continue-on-error: true
  with:
    token: ${{ secrets.KANFYI_TOKEN }}
    site: abc12345
    dir: ./dist
- if: steps.publish.outputs.outcome == 'held'
  run: echo "Under review — nothing further is needed."
- if: steps.publish.outputs.outcome == 'failed'
  run: exit 1
```

## Any other CI (GitLab, Jenkins, a laptop)

The CLI was called `kan` before 0.7.0, and the name `kan` still works until
0.10.0: it does the same and prints one line on stderr saying it is now
`onkan`. Each release also carries the `kan-<os>-<arch>` files, the same
binaries under the old name. The `KANFYI_*` variables keep their names.

Download the `onkan` binary for your platform from
[Releases](https://github.com/kanfyi/kan-publish-action/releases) and verify
it against that release's `checksums.txt`
([the commands](https://docs.kan.fyi/agents/onkan-cli/#install)). Set
`KANFYI_TOKEN` to a token from Settings → Access tokens, from your CI's secret
store (a masked GitLab variable, a Jenkins credential), never written into the
script, then:

```sh
onkan publish ./dist --site abc12345
```

From 0.4.0, `onkan build` runs the app's own build script and prints the folder
it wrote, such as `./dist`. It needs no token. Run it in a job or step that
never gets `KANFYI_TOKEN`:

```sh
onkan build
```

and publish in the job or step that has the token:

```sh
onkan publish ./dist --site abc12345
```

Where your CI gives a secret to a whole job, as a GitLab CI/CD variable does,
give the build a job of its own and pass the built folder on to the publish
job. Name the folder in the publish command: passing `onkan build`'s output to
`onkan publish` inside `$( )` runs the build where the token is set, and the
shell drops `onkan build`'s exit code. `onkan build` has not yet run on macOS, or
under a real package manager on Windows.

From 0.3.0, `onkan serve ./dist` previews the folder on your own computer the
way kan.fyi will serve it, with no token, and `onkan check` says how an app is
built and which folder to publish. Every command, installing on a laptop, and
when an AI agent should use `onkan` instead of the MCP server:
[docs.kan.fyi/agents/onkan-cli](https://docs.kan.fyi/agents/onkan-cli/).

## Static sites only

kan.fyi serves files — nothing runs on the server. There is no Node runtime,
no functions, no database. Publish your generator's **built output**, never
the project source. `onkan publish` refuses a directory with `node_modules` at
its root, and one with `package.json` at its root unless it also has an
`index.html` there: that's a source tree, not built output.

| Generator | Publish this |
|-----------|--------------|
| Next.js with `output: 'export'` | `./out` |
| Astro, Vite | `./dist` |
| SvelteKit (`adapter-static`) | `./build` |
| Hugo | `./public` |
| Eleventy | `./_site` |
| Plain HTML/CSS/JS | the folder itself |

`onkan check` (from 0.3.0) names the folder for your app, and
[Frameworks and build tools](https://docs.kan.fyi/reference/frameworks/) lists
every framework it knows and the setting each one needs.

Not supported: SSR, API routes, middleware, image-optimization endpoints —
anything that needs a server. For Next.js, three config lines matter:

```js
// next.config.js
module.exports = {
  output: 'export',
  trailingSlash: true,           // /about resolves as /about/index.html here
  images: { unoptimized: true }, // there is no image-optimization server
}
```

## Usage events

From 0.6.0, every `onkan` command sends kan.fyi one anonymous event, the same
one the action sends (see GitHub Actions above). In any other CI, set
`KANFYI_TELEMETRY=off` or `DO_NOT_TRACK=1` in the job's environment to stop
it; no command needs to run. Each CI run prints the notice and uses a new
random id. On a laptop, the first command prints the notice and sends nothing,
and `onkan telemetry off` stops the events for good. What each field holds:
[docs.kan.fyi/reference/cli-telemetry](https://docs.kan.fyi/reference/cli-telemetry/).

## Exit codes — the contract

| Code | Meaning |
|------|---------|
| 0 | The publish outcome is **live**. The URL is printed to stdout (and nothing else is). |
| 1 | The publish **failed** or the site is not being served — the reason is on stderr. Also any usage or API error. |
| 2 | The site is **held** for review: the scan asked for a person to look at it. Nothing further is needed. Do not retry — republishing will not clear a review. |
| 3 | Still **pending** when the wait ran out. Check later with `onkan status --site <id>`; do not republish, that spends one of your daily publishes. |

`onkan status --site <id>` re-reads the outcome any time, with the same exit
codes and the same stdout shape.

## Good to know

- Directories are validated locally before upload with the same rules the
  server enforces: no `.git`/`.env*`/credentials files, no executables,
  no symlinks, at most 2000 files and 25 MB per site, and at most 30 MB
  uploaded. A site's size is counted as the server counts it: each file in
  whole 4 KB blocks, each folder as one block, and each text file with the
  compressed copy kept beside it, so a site of many small pages takes more
  than its files add up to. Pre-compressed siblings (`.gz`/`.br`/`.zst`) are
  dropped and regenerated at publish time.
- A release replaces the site's content atomically. Visibility (public,
  link-only, private) is a separate setting the CLI never touches — set it
  in the dashboard. The single-page-app fallback changes only when you pass
  `spa`.
- Limits per account: 100 publishes in a rolling 24 hours, 3 publishes
  running at once, and 10 sites (100 once the account is approved).

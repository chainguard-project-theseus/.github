# Chainguard Project Theseus

Chainguard Project Theseus is an effort to rebuild the core components
of open source and eliminate entire classes of bugs. We're doing it one
component at a time, in the open.

## Why

The open source software the world runs on was built for a different
threat landscape. Finding bugs has gotten much faster than fixing them:
AI finds bugs around the clock, and every fix still has to be written,
reviewed, released and deployed. Many of those bugs come from the same
few kinds of mistakes.

Project Theseus rewrites core components so that entire classes of
mistakes can't happen in them, starting with memory-safety bugs.

## Guarded Components

Each repository here holds a Guarded Component, a replacement for a core
open source component, built so a whole class of bugs isn't possible in
it. Some are rewrites we build with AI agents and others are existing
rewrites that we adopt and harden. Both are held to the same bar:

- **Tested against the original.** Each one is fuzzed against the
  component it replaces and tested across Chainguard's catalog of more
  than 3,000 production images before it becomes a default.
- **Evidence in the open.** We publish conformance results and
  performance comparisons as they're ready, and formal proofs for the
  most critical pieces.

Drop-in rewrites we build use a `cg-` prefix. Components that are new
designs keep their own names.

## Components

- **[challoc](https://github.com/chainguard-project-theseus/challoc)**: a
  memory allocator written in Rust, built to replace glibc malloc,
  jemalloc, tcmalloc and mimalloc. Status: experimental.
- **[Thwart](https://github.com/chainguard-project-theseus/thwart)**: a server-side template engine for Spring web apps, built to replace runtime template engines like Thymeleaf, JSP and FreeMarker. It compiles templates to Java at build time, so template injection can't happen. Not a drop-in component: use the included Claude Code plugin for migration. Status: experimental.
- **[cg-pcre2](https://github.com/chainguard-project-theseus/cg-pcre2)**: a
  memory-safe rewrite of the PCRE2 regular expression library in Rust,
  ABI-compatible with PCRE2 10.49. Status: experimental.
- **[cg-libpng](https://github.com/chainguard-project-theseus/cg-libpng)**: a
  memory-safe rewrite of the libpng PNG image library in Rust,
  ABI-compatible with libpng 1.6.59. Status: experimental.

## Try the -theseus images

Chainguard ships Guarded Components in experimental `-theseus` container
images. Each one is the standard image with every applicable Guarded
Component swapped in. For example, `nginx-theseus` uses cg-pcre2 in
place of PCRE2. Run them in test or staging environments.

You need Custom Assembly turned on for your Chainguard organization, and
the matching standard image: to get `nginx-theseus`, your organization
needs `nginx`. If you don't have Custom Assembly, contact your account
team.

You also need [`chainctl`](https://www.chainguard.dev/docs/platform/chainctl-usage/how-to-install-chainctl)
0.2.424 or later. Run `chainctl update` to update it.

To turn on `-theseus` images, create a Custom Assembly overlay that sets
`guarded_components`, then attach it to a repository. Replace
`example.com` with your organization:

```shell
cat > guarded.yaml <<EOF
guarded_components:
  enabled: true
EOF

chainctl images overlays create guarded --parent example.com --file guarded.yaml
chainctl images overlays attach --overlay guarded --parent example.com --repo nginx --all-tags
```

Chainguard then adds `nginx-theseus` to your organization. It can take
5 to 10 minutes before you can pull it. To turn on every `-theseus`
image, attach the overlay with `--all-repos` in place of `--repo nginx`.

To leave one repository out of an `--all-repos` binding, attach a
second overlay that sets `enabled: false` to that repository. The
repository's own binding wins over the organization-wide one:

```shell
cat > guarded-off.yaml <<EOF
guarded_components:
  enabled: false
EOF

chainctl images overlays create guarded-off --parent example.com --file guarded-off.yaml
chainctl images overlays attach --overlay guarded-off --parent example.com --repo redis --all-tags
```

For the full guide, read [Test Guarded Components with experimental
-theseus images](https://www.chainguard.dev/docs/chainguard/containers/guarded-components).

## Get involved

Try a component in a test environment. If something breaks or behaves
differently from the component it replaces, file an issue in
[chainguard-project-theseus/feedback](https://github.com/chainguard-project-theseus/feedback/issues).

We aren't accepting pull requests.

For the full story, read [Introducing Chainguard Project Theseus](https://www.chainguard.dev/unchained/introducing-project-theseus-starting-with-challoc) and
[Rebuild the planet](https://www.chainguard.dev/unchained/rebuild-the-planet).

## Trademarks

Use of the Chainguard and challoc names, as well as other Chainguard
trademarks, logos, and brand assets, is governed by the
[Chainguard Trademark Use Policy](https://www.chainguard.dev/legal/chainguard-trademark-use-policy).

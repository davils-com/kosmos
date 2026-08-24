# Maintenance and Updates

<link-summary>
How %product% releases, updates and registry cleanup work — and what stays manual.
</link-summary>

<web-summary>
How %product% is versioned and released, how base-image and Action updates are automated with
Dependabot, how the registry is pruned, and which tool bumps stay manual.
</web-summary>

<card-summary>
Releases, the tag scheme, automated updates, registry cleanup, and the manual bumps.
</card-summary>

## Releasing

A release is a Git **tag** push. The build workflow then, for every variant, builds, scans, signs
and promotes the tags (see [](Security.md)). Tags follow semantic versioning; the tag name may
carry a leading `v`, which is stripped for the image tag.

### Tag scheme

| Tag | Points at |
|---|---|
| `:<variant>-%version%` | the exact release of a variant |
| `:<variant>-%major_minor%` | the latest patch of that variant's minor line |
| `:<variant>-latest` | the latest release of that variant |
| `:%version%` / `:%major_minor%` / `:latest` | **full** (backward-compatible plain tags) |

## Automated updates

[Dependabot](%repo%/blob/main/.github/dependabot.yml) opens PRs for:

- **Base image** — the `eclipse-temurin` digest pinned in the `Dockerfile`. This is how base-OS
  security patches arrive.
- **GitHub Actions** — every Action is pinned by commit SHA and kept current.

## Manual updates

Dependabot does **not** track the toolchain versions baked into the image — Gradle, the Android
command-line and build-tools, Trivy and Chrome. Bump these with a normal PR:

- Gradle and Android versions live in [`docker-bake.hcl`](%repo%/blob/main/docker-bake.hcl).
- Trivy and Chrome are installed from their upstream apt repositories by the scripts in
  [`scripts/`](%repo%/tree/main/scripts) and track their repository's current release.

After bumping, cut a new version tag so the change is built, scanned and published.

## Registry cleanup

Publishing by digest — plus SBOM and provenance attestations — leaves untagged manifest versions
behind when a tag is overwritten. A [scheduled workflow](%repo%/blob/main/.github/workflows/cleanup-ghcr.yml)
prunes those weekly, so the package does not accumulate dangling storage.

<warning>
<b>"Untagged" is not the same as "unused", and getting that wrong destroys the whole package.</b>
In an OCI index the platform manifest and the attestation manifest carry no tag of their own — only
the index does — and GHCR lists each of them as its own package version. A cleanup that deletes
every untagged version therefore deletes exactly what every tag points at. Nothing about the result
looks wrong: the tags are all still there and still resolve to an index, and only a
<code>docker pull</code> discovers that the manifest underneath is gone. That is what happened on
2026-08-24, and it took every release back to 1.0.0 with it.
</warning>

The workflow uses `dataaxiom/ghcr-cleanup-action`, which reads the indexes before it deletes
anything and treats a manifest referenced by one as in use whatever its tags. Three settings guard
the rest:

<deflist>
    <def title="older-than: 7 days">
        Publishing is not atomic. The build phase pushes manifests by digest and the promote phase
        tags them once every variant has passed its scan; in between, a live image is untagged. The
        grace period is longer than that window can plausibly get.
    </def>
    <def title="validate: true">
        Checks that every index still has its platform manifests when the run finishes, and fails
        the job when one does not. The failure this guards against is silent from the tag list, so
        it has to be checked rather than noticed.
    </def>
    <def title="dry-run">
        An input on `workflow_dispatch`, defaulting to on. Run the workflow by hand after changing
        it and read what it intends to delete before letting it run for real.
    </def>
</deflist>

> For an organisation-owned package the default `GITHUB_TOKEN` may lack delete rights. If the
> cleanup job cannot remove versions, provide a PAT with `delete:packages`.
>
{style="note"}

## Keeping the image small

The size discipline is structural, not a maintenance chore: multi-stage builds keep archives and
caches out of the shipped layers (see [](Build-Configuration.md)). When adding a tool, install it
in a builder stage and copy only the finished artifact, or scope it to the variant that needs it
rather than `base`.

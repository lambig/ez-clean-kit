# npm release procedure

This repository validates the actual npm tarball in Node CI. The verification
installs it in a separate consumer project without development dependencies,
then checks its public entry points. TypeScript packages also verify declarations
and the ESM file declared by the bundler-oriented `module` field. Node bare
imports use the CommonJS `main` entry and are checked separately through their
default export. See README for this contract. `npm run test:package` prints the candidate tarball
path, integrity and file list.

## Prepare the candidate

1. Start from the reviewed commit and a clean checkout.
2. Use the Node version pinned in `.nvmrc` and record the npm version.
   Consumers must update their Node runtime separately.
3. Check the exact candidate against the official registry immediately before
   publication. Substitute the version from package.json for VERSION:
   `npm view ez-clean-kit@VERSION version --registry=https://registry.npmjs.org/`.
   Also retrieve the full history with
   `npm view ez-clean-kit versions --json --registry=https://registry.npmjs.org/`.
   Stop if the candidate exists under any tag or in that history. Proceed only
   when the package history lookup succeeds and excludes the candidate, and
   the exact lookup reports no matching version. Authentication, network and
   other lookup failures are not evidence that a version is unused. A version
   previously published and then unpublished must not be reused either.
   Update package.json and package-lock.json together. The current version is
   a release candidate; latest/dist-tags alone cannot establish availability.
4. Run `npm ci --registry=https://npm.flatt.tech/ --no-audit --no-fund`, the
   repository tests, and `npm run test:package`. Inspect the reported tarball
   file list and integrity. Confirm the same commit's Node CI succeeds.
5. Run `npm publish <verified-tarball> --dry-run --ignore-scripts --registry=https://registry.npmjs.org/ --access=public --tag=latest`.
   A dry run checks packaging; it does not prove authentication or publish
   authorization.

## Publish the reviewed artifact

The intended route is the maintainer's authenticated npm CLI, with 2FA.
Check `npm whoami --registry=https://registry.npmjs.org/` and package write
access immediately before release. If a fresh login is needed, obtain the
user's confirmation for that authentication attempt before opening the default
external browser; the user completes sign-in and 2FA.

After the user approves the concrete version and artifact, publish that exact
verified tarball with the dry-run command above minus `--dry-run`. Complete any
required 2FA interaction. Do not rebuild or silently change the artifact between
validation and publication. Record the commit, Node/npm versions, package
version, tarball integrity and published dist-tag.

## Verify the published version

1. Compare the registry version, latest tag and SHA-512 integrity with the
   approved candidate. Fetch the exact tarball from the official registry and
   compare its bytes with the approved tarball.
2. In a new project with an empty npm cache, install the exact published version
   from the official registry with `--ignore-scripts --omit=dev`. Copy
   `scripts/package-consumer.cjs` into that project and run it with Node.
   Repeat the strict TypeScript consumer check from `scripts/verify-package.cjs`.
3. Link the release record to the exact source commit, its Node CI run and the
   post-publication verification results. Use an annotated `vVERSION` tag.
   Check README version references and pin release-specific source links to
   that tag or commit.

Review downstream
dependency updates separately. An npm version cannot be overwritten.

CI has no automatic publish job. This preparation neither publishes the
candidate nor changes npm account settings.

The runtime dependency remains toolbox-ts 0.2.0, now under dependencies. No
unpublished toolbox-ts version is required, so these releases have no mandatory
publication order. Updating that dependency is a separate compatibility change.

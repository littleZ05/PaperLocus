# v0.3.0 - DeepSeek Harness support

PaperLocus v0.3.0 adds a DeepSeek Harness (dsh) integration. The Codex skill is unchanged: `paperlocus/` is byte-for-byte what v0.2.0 shipped.

## Highlights

- New `dsh/` bundle: opt-in, skill-only, installs the PaperLocus skill into DeepSeek Harness
- One isolated skill provider (`includeDefaultRoots: false`), so project and user skill roots are neither shadowed nor reordered
- Skill body kept verbatim from v0.2.0 — only `whenToUse` frontmatter and a "Tooling In DeepSeek Harness" mapping section are added
- MIT with the original copyright notice retained

## Install

```bash
dsh plugin --profile web add dsh-paperlocus
```

Or from a checkout of this repository:

```bash
dsh plugin --profile web add ./dsh
```

## Included

- `dsh/` bundle — `package.json`, `cordis.patch.yml`, `lib/index.js`, `skills/paperlocus/`, tests and `LICENSE`
- README section and repository layout entry for the new integration
- `whenToUse` frontmatter so dsh can select the skill from its catalog

## Best For

- reading papers inside DeepSeek Harness
- keeping one skill definition across Codex and dsh
- users who want their skill catalog untouched apart from `paperlocus`

## Compatibility

- DeepSeek Harness 0.1.5-rc.1 or newer
- Codex users: no change, `paperlocus/SKILL.md` is untouched

## Packaging status

The bundle is versioned with the repository (0.3.0). It is not published to npm yet; install from this checkout or a packed tarball until it is.

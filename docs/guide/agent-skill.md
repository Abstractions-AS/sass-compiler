---
order: 80
summary: The NuGet package brings a skill for AI coding agents, such as Claude Code and GitHub Copilot, that tells them how the compiler works.
---
# The agent skill

<!-- navigation -->
[Abstractions Sass Compiler](index.md) › The agent skill
<!-- /navigation -->

The NuGet package `Abstractions.Sass.CIBuild` brings a skill for AI coding agents, such as Claude Code and GitHub Copilot, that tells them how the compiler
works: `sassconfig.json` and its options, that LibSass, the default, has no `@use` or `sass:math`, how urls are written, and how the build reports an error.

<!-- navigation -->
**On this page**

- [Where it is copied](#where-it-is-copied)
- [Turning it off](#turning-it-off)
- [Choosing the folders](#choosing-the-folders)
<!-- /navigation -->

## Where it is copied

When the repository already uses an agent, the build copies the skill into it: into `skills/abstractions-sass-compiler` in the nearest `.claude` or
`.agents` folder (both, when both are there), looking in the folder of the project and then in the folders above it, up to the root of the repository.
Outside a repository, only the folder of the project is looked in. A repository without such a folder gets nothing, and the folder of the user
(`~/.claude`) is never written to.

The skill is only written when it changed, so it changes in the repository when an update of the package changes it. Commit it, or ignore it, as you do
with the other skills of the repository, and do not edit it: the next update overwrites it.

## Turning it off

```xml
<PropertyGroup>
  <SassAgentSkills>False</SassAgentSkills>
</PropertyGroup>
```

## Choosing the folders

To choose the folders yourself, set `AbstractionsAgentSkills` to `claude` (`.claude/skills`), `agents` (`.agents/skills`) or `all`:

```xml
<PropertyGroup>
  <AbstractionsAgentSkills>claude</AbstractionsAgentSkills>
  <AbstractionsAgentSkillsRoot>$(MSBuildThisFileDirectory)</AbstractionsAgentSkillsRoot>
</PropertyGroup>
```

The skill goes into the folder of the project, or the folder that `AbstractionsAgentSkillsRoot` names: set both in the `Directory.Build.props` at the root
of the repository, as above, so that an agent finds the skills wherever it is started. The other Abstractions packages, and the Herreruud.Framework
packages, read the same properties, so one setting copies the skills of all of them. `HerreruudAgentSkills` and `HerreruudAgentSkillsRoot`, their first
names, work too.

The skills are then copied by `Abstractions.AgentSkills.Targets`, which comes with the package. It keeps a list of what it wrote in
`.abstractions-agent-skills` in the skills folder, which you leave out of git:

```gitignore
.claude/skills/.abstractions-agent-skills/
.agents/skills/.abstractions-agent-skills/
```

It deletes a skill that an update of a package removes, never one that you put there yourself, and it copies nothing on a build server unless
`AbstractionsAgentSkillsOnBuildServer` is `true`.

<!-- navigation -->
---

[‹ Previous: Relative urls](relative-urls.md) · [Up: Abstractions Sass Compiler](index.md)
<!-- /navigation -->

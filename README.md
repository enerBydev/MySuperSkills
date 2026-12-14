# MySuperSkills

Repositorio centralizado de las **SuperSkills** de [enerBydev](https://github.com/enerBydev):
bases de conocimiento vivas y auto-actualizables para agentes de IA
(OpenCode, Claude Code, Codex, Cursor…), cada una en su propio repositorio
y aquí reunidas como **git submodules**.

## SuperSkills incluidas

| Submodule | Qué es | Repositorio |
| --- | --- | --- |
| `dotnet-super-skill` | Skills .NET universales: 18 skills (C#, ASP.NET Core, Blazor, EF Core, MAUI, Aspire, testing, cloud…) con pipeline de verificación ejecutable | [dotnet-Super-Skills](https://github.com/enerBydev/dotnet-Super-Skills) |
| `latex-super-skill` | Super Skill LaTeX: router + 6 skills de dominio, KB local-first con índice FTS5, CLI `latexkb`, servidor MCP y CI | [latex-Super-Skills](https://github.com/enerBydev/latex-Super-Skills) |
| `nix-super-skill` | Pipeline activo de conocimiento Nix: flakes, NixOS, Home Manager, nixpkgs; tooling MCP (`nix.*`) para agentes | [nix-super-skill](https://github.com/enerBydev/nix-super-skill) |
| `Nuxt-Super-Skills` | Ecosistema Nuxt fullstack para agentes: arquitectura y gobierno M0 integrados; conocimiento determinista, CLI y MCP en desarrollo | [Nuxt-Super-Skills](https://github.com/enerBydev/Nuxt-Super-Skills) |
| `rust-super-skill` | Base de conocimiento Rust fullstack: router + 6 skills de dominio, CLI `ruststack`, conocimiento generado desde fuentes canónicas con procedencia y hash | [Rust-Super-Skills](https://github.com/enerBydev/Rust-Super-Skills) |
| `universal-ci-cd` | Sistema universal de CI/CD: workflows reutilizables de GitHub Actions, políticas de repo y adapters por ecosistema (fase de diseño/documentación) | [universal-ci-cd](https://github.com/enerBydev/universal-ci-cd) |

## Clonar todo

```bash
git clone --recurse-submodules https://github.com/enerBydev/MySuperSkills.git
```

Si ya clonaste sin `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

> Varias superskills incluyen submodules anidados de documentación
> (`docs/public`, `docs/internal`). Los privados usan URLs SSH y requieren
> tus claves de GitHub; sin ellas esos submodules concretos fallarán, pero el
> resto del árbol se clona igual.

## Actualizar los punteros de los submodules

Cada submodule apunta a un commit fijo (builds reproducibles). Para traer lo
último de la rama configurada en `.gitmodules` (`develop`/`main`):

```bash
git submodule update --remote --recursive
git add .
git commit -m "chore: bump superskills"
```

O una sola:

```bash
git submodule update --remote dotnet-super-skill
git add dotnet-super-skill
git commit -m "chore: bump dotnet-super-skill"
```

## Trabajar dentro de una superskill

Cada submodule es un repo completo e independiente: entra en su carpeta,
commitea en su rama (`develop` o `main`) y haz push a **su** remoto.
Después, en este repo, registra el nuevo commit:

```bash
git add <carpeta-del-submodule>
git commit -m "chore: bump <submodule>"
```

## Notas

- `arquitectura/` es un borrador local (no es un repo git) y está en `.gitignore`.

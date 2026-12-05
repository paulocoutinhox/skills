# README layout and content

Read this when you write or review a README. The [writing style](writing-style.md) applies to it too, with the one exception of its emoji section headings below.

## Default reading order

| Section | Purpose and inclusion rule |
| --- | --- |
| Logo | Center the existing logo linked to the canonical project with meaningful alt text, if available. |
| Title | Center the project name below a symbol-only logo. Use the existing wordmark as the title when it already includes the name. Without a logo, use one text title. |
| Subtitle | Center one short sentence stating the actual value immediately below the title. |
| Badges | Center compact flat status and metadata badges below the subtitle, never above it. |
| 🚀 Project | Explain the problem, audience, purpose and main distinction. |
| ✨ Features | Concise implemented capabilities; omit if they repeat Project. |
| 📦 Install | Required runtimes/tools, actual install method and first setup. |
| 💡 How to use | Smallest useful example and its observable result. |
| ⚙️ Commands | Common real commands if readers need more than the quick start. |
| 🧩 Architecture / 🖥️ Platforms | Only for meaningful components or targets; link to details. |
| 🔑 Configuration | Essential settings and safe sample values; link to complete guide. |
| 📸 Screenshots | Real product visuals when they clarify the experience. |
| 📚 Documentation | One link to `docs/README.md` when the project has a docs tree (see [docs tree](docs-tree.md)), or a few curated links to guides, reference and examples when it has none. |
| 🤝 Contributing / 🔐 Security | Actual contribution and private reporting process when available. |
| ☕ Buy me a coffee | Existing owner-approved support link only. |
| 📄 License | Exact license and retained copyright notices; do not invent licensing. |

Choose the useful subset, not every row. A public README should provide a useful action even if the visitor has no prior knowledge of the project. For a short utility, a tagline, install, usage and license may suffice. For an established collection, place install and usage before the full catalog. Prefer the headings and wording that already work for the project. A table of contents is optional for a longer page; do not duplicate navigation in a short README.

## Choose by project type

| Project type | First useful example | Additional information |
| --- | --- | --- |
| Library | Install and call the smallest public API | Supported runtime, public imports, registry, API docs |
| CLI | Install and run a real command | Shell/platform requirements, output, help, exit behavior |
| Web or desktop app | Local start or actual download | Screenshots, local URLs, config, requirements |
| Mobile app or game | Actual distribution or source build | Real device/OS support, controls and screenshots |
| Service/framework | Start local instance or create minimal project | Dependencies, config, integration, health checks |
| Monorepo | Choose package and run root entrypoint | Workspace table, shared setup and direct package links |
| Collection of skills/assets | Install/select a real item | Alphabetical catalog, exact count, direct links |
| Documentation-only | Start reading or find a resource | Navigation, audience and scope; no invented build/install |

## Header and branding

Use the existing approved logo file and dimensions; prefer local assets. Use an SVG or raster appropriate to the host, maintain its aspect ratio, and avoid huge widths that cause horizontal overflow. The header order is logo, title, subtitle, badges. All four are centered when the renderer supports it. An approved wordmark can serve as the visual title in the owner's centered-logo style, with meaningful alt text; in that case the subtitle immediately follows the wordmark. If the page needs a semantic H1, use a text H1 or a heading containing the appropriately labeled image when the renderer supports it. A symbol-only logo needs a visible project name. Do not add a second redundant visual title merely to satisfy a generic template.

Example header for a symbol-only logo on a renderer that supports HTML (replace the example project, asset paths and widths with real values):

```html
<p align="center">
  <a href="https://github.com/OWNER/REPO">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="extras/images/logo-dark.svg">
      <img width="320" src="extras/images/logo.svg" alt="Project Name">
    </picture>
  </a><br>
  <strong>Project Name</strong>
</p>

<p align="center">A short sentence that explains the actual project.</p>

<!-- Insert the centered flat badge row here, using the verified badge examples. -->
```

Insert the badge row after the subtitle when applicable. Never put badges between the logo, title and subtitle. For a wordmark, omit the separate strong title if the name is already visible. The [badge reference](badges-and-topics.md) supplies the actual badge markup. If there is no dark variant, use a single img. If a host or package registry strips the markup, use an accessible plain Markdown heading/image and links. Do not assume GitHub, GitLab, Bitbucket, npm, PyPI and documentation sites sanitize HTML identically. Check the rendered result in both themes. Do not hotlink unapproved third-party art.

## Write for the reader

The first sentence should explain the purpose without requiring technical vocabulary the audience does not know. For example, “Generate native bindings from a single definition” is more useful than “The ultimate cross-platform ecosystem.” Add context beneath Project, not another version of the tagline. Use concrete verbs and consistent project casing. Avoid generic marketing, fake endorsements, unsupported comparisons and implementation history. Use one meaningful emoji at the beginning of each level-two section heading by default, and normal level-three headings for details. GitHub drops the emoji from the anchor and keeps its hyphen, so `## 📦 Install` links as `README.md#-install`. Pages of the docs tree keep plain section headings instead, as [writing style](writing-style.md#section-headings-and-anchors) explains, and a project whose written rules forbid emoji section headings everywhere keeps its README plain too. Do not use bold text as a substitute for hierarchy.

Prefer short paragraphs and bullets. Use parallel wording for feature lists and catalog descriptions: lead with a concrete verb, state the actual benefit, and avoid repeating the item name. Avoid a fixed feature count or mandatory technology list. Tables work for a compact catalog, platform support or commands when the columns add information. Keep tables readable on mobile; avoid long code or multi-paragraph descriptions in cells. Use direct links to each item. Where a collection uses a fixed icon column, match actual source assets and display size (for example, a 512 × 512 SVG displayed at 100 × 100 only when that is the repository convention). Sort catalogs alphabetically by exact name unless dependency or task order matters. Reconcile each row, link, icon and count with the actual inventory. Do not impose example dimensions on unrelated projects.

## Quick start and supporting content

Separate installation from first use, and first use from advanced configuration. Show the actual prerequisites and commands in order, with a small expected result. A source build requires the real compiler/runtime and build command; a public registry install requires a real accessible package. A private install must state the required access without exposing credentials. For multiple platforms, separate steps only where they differ and identify OS, shell and toolchain. For a documentation-only project, provide the first reading or navigation action instead of an installation. Show distinct Bash/PowerShell examples only if syntax differs. Do not show shell prompts in copyable commands. Use placeholders only for values the reader must supply and explain where they come from. Do not put secrets or destructive seed/reset operations in a default quick start.

Use real screenshots, not decorative stock or misleading mockups. If a mockup is requested, identify it as such. Use descriptive alt text, proportional dimensions and no sensitive data. Prefer links to detailed architecture, configuration, API, deployment, troubleshooting and contribution docs instead of repeating their procedures, since a subject lives in one page. Keep support and funding links owner-approved. Link bug reports, feature requests and security reporting to real destinations only when the project provides them. Do not invent a contribution workflow or tell visitors to open pull requests when the repository does not accept them. The Git skill owns issue templates, release templates and repository policy. Preserve the actual license, including dual-license choices or exceptions when applicable. A repository without a license must not get a fake MIT badge.

For monorepos, the root explains shared setup and package selection; module READMEs document local APIs and commands without restating shared instructions. Link using paths from each file and use package-specific names and version evidence. For multilingual READMEs, identify the declared source of truth and link to actual translations. Verify translated commands, links and technical facts. Do not introduce translations without a reason or request.

Use the [template](../assets/readme-template.md) and remove all authoring markers and irrelevant sections before delivery.

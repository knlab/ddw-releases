# Third-party dependencies

Application dependencies:

- Microsoft.CodeAnalysis.CSharp.Scripting / CSharp / Common / Scripting.Common 5.0.0 — MIT; see licenses/Roslyn.txt and licenses/Roslyn-ThirdPartyNotices.rtf. Source: https://github.com/dotnet/roslyn/tree/6c4a46a31302167b425d5e0a31ea83c9a9aa1d09

- draw.io 31.5.2 — editor: Apache-2.0, Copyright JGraph Holdings Ltd and draw.io AG. Unmodified static client files from the official draw.war are bundled for offline editing. See licenses/drawio.txt and WebAssets/drawio/LICENSE. Source: https://github.com/jgraph/drawio/tree/v31.5.2
  Upstream asset terms remain in WebAssets/drawio/img/LICENSE, shapes/LICENSE and stencils/LICENSE; templates/LICENSE is CC-BY-4.0. These notices and individual file headers are retained. Per the recorded Phase 8 review, the asset restriction concerns use in Atlassian products/marketplace software and does not prevent bundling with DDW; it does not apply to end-user diagram exports.
  The upstream libavoid component (LGPL-2.1) is **not bundled**: its compiled form (js/libavoid-js/ and the copy concatenated into js/extensions.min.js) is excluded by tools/drawio/sync.ps1 because the upstream build repository https://github.com/jgraph/drawio-libavoid is private and the complete corresponding source cannot be provided (investigated 2026-09-27; the public pieces are https://github.com/mjwybrow/adaptagrams and https://github.com/Aksem/libavoid-js 0.5.0-beta.5). The dev-mode-only js/elk/ (EPL-2.0, same private-build provenance) and js/plantuml/ bundles are excluded for the same reason; neither is loaded by DDW. If upstream publishes the build sources, the exclusion can be lifted; see docs/phase8-licenses.md and tools/drawio/README.md.

- Marpit 3.2.3 — MIT; bundled for offline slide previews. Marpit and dependency notices are included in licenses/mermaid-dependencies.txt (shared preview dependency inventory). https://github.com/marp-team/marpit

- KaTeX 0.18.9 — MIT (including bundled fonts); see licenses/katex.txt. https://github.com/KaTeX/KaTeX

- Mermaid 11.17.2 — MIT; rebuilt from locked dependencies. See licenses/mermaid-dependencies.txt for Mermaid and dependency notices. https://github.com/mermaid-js/mermaid

- Markdig 1.3.2 — BSD-2-Clause; see licenses/Markdig.txt. https://github.com/xoofx/markdig

- Microsoft.Web.WebView2 1.0.4191.47 — Microsoft WebView2 SDK license; see licenses/WebView2.txt. The redistributable runtime loader is included; the Evergreen WebView2 Runtime itself is not bundled. https://www.nuget.org/packages/Microsoft.Web.WebView2
- markdown-it 14.3.2 — MIT; see licenses/markdown-it.txt. https://github.com/markdown-it/markdown-it
  The browser bundle includes entities, linkify-it, mdurl, punycode.js and uc.micro (MIT); their license texts are included in licenses/.
- markdown-it-deflist 4.0.0 — MIT; see licenses/markdown-it-deflist.txt. https://github.com/markdown-it/markdown-it-deflist
- markdown-it-footnote 4.0.0 — MIT; see licenses/markdown-it-footnote.txt. https://github.com/markdown-it/markdown-it-footnote
- highlight.js 11.12.0 — BSD-3-Clause; bundled for code-fence highlighting in previews and exports. See licenses/highlight.js.txt. https://github.com/highlightjs/highlight.js

- LibGit2Sharp 0.32.0 — MIT; see licenses/LibGit2Sharp.txt. https://github.com/libgit2/libgit2sharp
- LibGit2Sharp.NativeBinaries 2.0.324 / libgit2 — GPLv2 with linking exception and bundled component licenses; see licenses/libgit2.txt.

- ReadJEnc 1.3.1.2 — Copyright (C) 2014–2018 hnx8 (H. Takahashi).
  MIT License; see licenses/ReadJEnc.txt. https://github.com/hnx8/ReadJEnc/blob/master/LICENSE

- AvalonEdit 6.3.1.120 — MIT; see licenses/AvalonEdit.txt. https://github.com/icsharpcode/AvalonEdit
- CommunityToolkit.Mvvm 8.4.2 — MIT; see licenses/CommunityToolkit.Mvvm.txt and licenses/CommunityToolkit.Mvvm-THIRD-PARTY-NOTICES.txt. https://github.com/CommunityToolkit/dotnet

Development/test dependencies (not shipped with the application):

- esbuild 0.28.2 — preview bundle build tool only; not shipped with the application.

- xUnit.net — Apache-2.0. https://github.com/xunit/xunit
- xUnit Visual Studio runner — Apache-2.0. https://github.com/xunit/visualstudio.xunit
- Microsoft.NET.Test.Sdk — MIT. https://github.com/microsoft/vstest
- FluentAssertions 6.12.2 — Apache-2.0. https://github.com/fluentassertions/fluentassertions/tree/6.12.2

The application is self-contained and includes the .NET runtime.
The .NET 10.0.12 runtime is MIT-licensed; see licenses/DotNet-Runtime-LICENSE.txt, licenses/DotNet-Runtime-THIRD-PARTY-NOTICES.txt and licenses/DotNet-WindowsDesktop-LICENSE.txt. Update these copies when upgrading the SDK/runtime.
Full application dependency license texts are stored in licenses/ and copied into published output.
D&D Works 2026 itself is freeware distributed under the terms in LICENSE.txt. Those terms do not restrict any rights granted by the third-party licenses listed here.

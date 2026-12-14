# Preview 与验收

按约定设备比对设计稿，修复后复验受影响状态，遇到能力缺口保留未验项。

Follow the current project's build, Preview, and device tool rules. Confirm each Preview's actual destination. If the tool cannot select the required destination, crashes, or fails to produce a valid result, record that Preview as incomplete; another device's render cannot satisfy it. When the user has authorized the corresponding runtime verification and tools are available, continue the affected checks there and label the evidence as runtime rather than Preview. Missing capabilities stop only the affected operation; continue independent implementation and validation work.

### 8. Save Preview snapshots

Store Preview validation screenshots outside `Assets.xcassets` and source code. Unless the project defines another output root, use:

```text
output/preview/
└── <Device>/
    └── <Module>/
        └── <ViewName[-state]>.png
```

Rules:

- Use the device display name for the first folder.
- Use the feature or business module name for the second folder.
- Use the exact code `View` name for the screenshot filename, such as `WelcomeView.png`.
- When one View has multiple states, add only a state suffix, such as `WelcomeView-loading.png` or `WelcomeView-error.png`.
- Keep the same naming scheme across all devices so screenshots can be compared directly.
- Do not put screenshots or placeholder files into `Assets.xcassets`.
- Follow project output conventions first; do not require migration of historical artifacts.

For a visual review or comparison report, use `review-figma-swiftui` when available and join its cumulative `output/ui-review` evidence flow. Do not create a separate `Docs/Preview` report tree or copy the review protocol into this workflow.

## Acceptance checklist

- [ ] The applicable Figma context and screenshot were verified for this version.
- [ ] Existing project components, tokens, routing, and state conventions were checked.
- [ ] Required raster assets were downloaded from Figma at `@2x` and `@3x` when applicable.
- [ ] New images use `.imageset` directories under module or submodule namespace folders whose `Contents.json` sets `properties.provides-namespace` to `true`; suitable existing resources were reused.
- [ ] Asset target membership and references were checked; compilation and actual Preview or runtime visibility were verified separately.
- [ ] No image was generated, redrawn, upscaled, or used as a private placeholder.
- [ ] The page runs with Mock data without real service dependencies.
- [ ] Required loading, content, empty, error, and interaction states are covered.
- [ ] The actual destinations in the agreed device matrix were rendered and checked; incomplete Previews and any runtime evidence are identified separately.
- [ ] No device-specific copy of the page was created.
- [ ] Text, images, controls, and safe areas do not overlap or overflow.
- [ ] Preview snapshots follow the project output convention, defaulting to `output/preview/<Device>/<Module>/<ViewName[-state]>.png`.
- [ ] Remaining visual deviations and unavailable assets are reported for human review.

## Common issues

### Figma output is truncated

Use `get_metadata` to map the node tree, then fetch only the relevant child nodes with `get_design_context`.

### The reference device matches but another device breaks

Find the fixed frame, screen-bound calculation, missing safe-area handling, or non-wrapping text. Replace it with a shared adaptive rule and re-render the full device matrix.

### The Preview does not match Figma

Compare the Figma screenshot and Preview side by side. Check container geometry first, then typography, spacing, colors, assets, and state-specific content.

### Assets do not load

Verify the Figma MCP asset URL and use the returned `localhost` source without rewriting it. Request the `@2x` and `@3x` exports again if the endpoint supports scale selection. If the asset or required scale is genuinely unavailable, keep the missing-asset state isolated and report it; do not generate a substitute.

### The project has no design system

Use the project's existing primitives and keep new tokens or components local to the Feature until a repeated pattern justifies promotion.

# 设计与实现

## 1. Establish the reference and device matrix

1. Parse the Figma URL into `fileKey` and `nodeId`. For `figma-desktop`, use the selected node.
2. Treat the supplied Figma frame as the reference viewport. Record its width, height, safe-area assumptions, and visible states.
3. Follow the agreed user and project scope. Suggest further coverage only when it would address a real risk.
4. Record the agreed matrix using the project's available simulator/device names. Keep device labels stable and human-readable; do not use UDIDs as output folder names.

Do not copy the page for each device. Use one adaptive implementation and validate it against the matrix.

## 2. Read the design context

1. Obtain the current design context under the active tool protocol.
2. Use the corresponding screenshot as the visual reference.
3. If the response is too large, call `get_metadata` first, then fetch the relevant child nodes individually.
4. Record layout constraints, typography, colors, spacing, component variants, image behavior, and interactive states.

## 3. Download and map assets

- Download raster image assets from Figma instead of recreating them locally. Request and keep the `@2x` and `@3x` exports when the Figma MCP or its asset export endpoint supports scale selection. Do not treat a single `1x` download as complete when `@2x` or `@3x` is required by the project.
- Use the exact Figma-exported asset content and preserve a stable project asset name. Do not generate, redraw, upscale, crop, or replace an unavailable image privately.
- Use Figma MCP asset URLs directly when they are provided through `localhost`. If the current MCP connection cannot provide the required `@2x` and `@3x` exports, report the missing export capability instead of silently substituting another image.
- Do not add an icon package when the required asset is already provided by Figma or the project design system.
- Reuse existing project assets and components where they match.
- Do not create placeholder image files, AI-generated images, or privately drawn substitutes. If an image is unavailable, keep the missing asset isolated in the Mock state, record it, and do not mark the asset task complete.

For new iOS asset catalog resources, first confirm the catalog's target membership, existing namespace, asset name, and reference convention. Reuse suitable existing resources without relocating them to enforce this structure. Add actual Figma-exported image files in an image set under a module namespace:

```text
Assets.xcassets/
└── <Module>/                         # Folder with Namespace
    ├── Contents.json                 # properties.provides-namespace: true
    └── <ImageName>.imageset/
        ├── Contents.json             # maps real files to the 2x and 3x scales
        ├── <ImageName>@2x.png
        └── <ImageName>@3x.png
```

If the feature needs a submodule, insert `<Submodule>/` between the module and image set; give it its own `Contents.json` with `properties.provides-namespace` set to `true`. A namespace folder's configuration includes:

```json
{
  "info": { "author": "xcode", "version": 1 },
  "properties": { "provides-namespace": true }
}
```

Use the resulting namespaced reference, such as `<Module>/<ImageName>` or `<Module>/<Submodule>/<ImageName>`, according to the project's convention. Loose PNG files directly inside a namespace folder do not replace an `.imageset`. Create only necessary directories and real resources. Verify the asset reference compiles, then separately verify the image is actually visible in Preview or at runtime; generated resource symbols alone do not establish visibility.

## 4. Build with Mock data first

Implement the page using project-native UI and a local Mock data source or Preview fixture. Keep Mock data behind the same input shape or UseCase protocol that the real implementation will use later.

At minimum, make these states reproducible when the page supports them:

- loading
- content
- empty
- error
- disabled or submitting, when applicable

Do not add network, database, authentication, or unrelated business behavior to finish a visual page. Keep business rules in the existing application layer.

## 5. Apply adaptive layout rules

Use the Figma measurements to derive layout rules rather than copying a single viewport's coordinates.

- Use safe-area-aware containers and the project's layout primitives.
- Prefer flexible container widths, `maxWidth`, grids, stacks, and intrinsic text sizing.
- Classify each dimension as fixed, fluid, or intrinsic before hardcoding it.
- Keep button, toolbar, tile, and image frames stable when their content changes.
- Preserve image aspect ratios and define behavior for unusual aspect ratios.
- Allow text to wrap or scroll where needed; do not truncate solely to fit the reference frame.
- Do not use `UIScreen.main.bounds` as the primary layout strategy.
- Do not solve overflow by blindly clipping content.

After matching the reference device, validate the remaining devices in the agreed matrix. Fix the shared layout rule instead of making a device-specific copy of the View. If an existing page needs a focused compact-screen pass, use `adapt-swiftui-compact-screens` when available.

## 6. Translate to project conventions

- Reuse the project's routing, design tokens, typography, components, state management, and dependency injection.
- Keep business logic out of the View body and do not call concrete network or database services from the View.
- Match the project's MVVM and Clean boundaries when they exist.
- Follow the project's SwiftUI View structure and comment conventions.
- Record any intentional deviation from Figma and the reason.

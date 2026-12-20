# AN View Assets

Public image assets used by AN View digital properties.

## Repository policy

- This repository contains only files intentionally published for public website use.
- Application source code, private working files, customer information, credentials and internal documents must remain in private repositories or private systems.
- Do not change the visibility of private repositories to solve image delivery.
- Do not commit API keys, access tokens, signed URLs or personal data.

## Product image workflow

1. Add the approved image file to this repository.
2. Use lowercase, descriptive filenames with hyphens. Prefer a stable product SKU in the name.
3. Keep the original aspect ratio. Prefer optimized WebP; use JPEG when compatibility or the source file requires it.
4. Commit the file to `main`.
5. Use the direct raw URL in AN View Workspace, not the GitHub file-view page.

Direct URL pattern:

```text
https://raw.githubusercontent.com/theanview/anview-assets/main/<path-to-file>
```

Example current asset:

```text
https://raw.githubusercontent.com/theanview/anview-assets/main/HU2DpY0aIAADJkM.jpg
```

In Workspace:
- Main image URL: one direct HTTPS image URL.
- Gallery URLs: optional, one direct HTTPS URL per line.
- Leave Gallery URLs empty when there are no additional product images.
- Reopen the saved product and verify the image before publishing.

## Recommended organization

```text
products/
  books/
  art/
  stationery/
  everyday/
  pod/
```

Use names such as `<product-sku>-main.webp`, `<product-sku>-detail-01.webp`, and `<product-sku>-lifestyle-01.webp`.

Do not rename or delete an asset already referenced by a published product until its Workspace URL has been updated and verified.

## Current published asset

- `HU2DpY0aIAADJkM.jpg` — image source copied from the private AN View project and verified by matching the original Git blob SHA.
- This file is retained under its original filename so the existing Workspace URL remains stable.

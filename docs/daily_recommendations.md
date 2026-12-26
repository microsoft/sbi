# Daily Recommended Images by Language

_Generated: 2026-12-26T02:21:16Z. Criteria: lowest critical → high → total vulnerabilities → size. Top 10 per language per base OS._

**Note:** A count of 0 means Trivy reported no vulnerabilities, not that the image has none. If Trivy has no advisories for the OS version or can't identify installed OS packages, counts may be too low and affect rankings.

**Note:** Image sizes are based on Linux amd64 platform as reported by `docker images` on GitHub runners. Actual sizes may vary significantly on other platforms (macOS, Windows, etc.).

## Scanned Repositories and Images

This report includes analysis from **57 configured sources** across 12 groups (see [repositories.json](../config/repositories.json)):

**Base / minimal images (no runtime):**

- `mcr.microsoft.com/azurelinux/base/core:3.0`
- `mcr.microsoft.com/azurelinux/distroless/base:3.0`
- `mcr.microsoft.com/azurelinux/distroless/minimal:3.0`
- `mcr.microsoft.com/azurelinux/busybox:1.36`
- `mcr.microsoft.com/azurelinux/catalog/busybox:1.37-azl4`
- `mcr.microsoft.com/azurelinux/core:4`
- `mcr.microsoft.com/azurelinux/core:4-distroless`
- `mcr.microsoft.com/azurelinux/core:4-distroless-minimal`

**.NET self-contained / Native AOT deployment bases:**

- `mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled`
- `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux3.0-distroless`
- `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux4.0-distroless`

**Azure Linux Python and Node.js images:**

- `azurelinux/base/python`
- `azurelinux/base/nodejs`
- `mcr.microsoft.com/azurelinux/catalog/python:3.14-azl4`
- `mcr.microsoft.com/azurelinux/catalog/nodejs:22-azl4`
- `mcr.microsoft.com/azurelinux/catalog/nodejs:24-azl4`

**Azure Linux distroless runtime images:**

- `azurelinux/distroless/python`
- `azurelinux/distroless/nodejs`

**.NET Azure Linux images:**

- `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux3.0-distroless`
- `mcr.microsoft.com/dotnet/aspnet:9.0-azurelinux3.0-distroless`
- `mcr.microsoft.com/dotnet/aspnet:8.0-azurelinux3.0-distroless`
- `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux3.0-distroless`
- `mcr.microsoft.com/dotnet/runtime:9.0-azurelinux3.0-distroless`
- `mcr.microsoft.com/dotnet/runtime:8.0-azurelinux3.0-distroless`
- `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux3.0`
- `mcr.microsoft.com/dotnet/sdk:9.0-azurelinux3.0`
- `mcr.microsoft.com/dotnet/sdk:8.0-azurelinux3.0`
- `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux4.0-distroless`
- `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux4.0-distroless`
- `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux4.0`

**.NET Ubuntu (Noble) images:**

- `mcr.microsoft.com/dotnet/aspnet:10.0-noble`
- `mcr.microsoft.com/dotnet/aspnet:9.0-noble`
- `mcr.microsoft.com/dotnet/aspnet:8.0-noble`
- `mcr.microsoft.com/dotnet/runtime:10.0-noble`
- `mcr.microsoft.com/dotnet/runtime:9.0-noble`
- `mcr.microsoft.com/dotnet/runtime:8.0-noble`
- `mcr.microsoft.com/dotnet/sdk:10.0-noble`
- `mcr.microsoft.com/dotnet/sdk:9.0-noble`
- `mcr.microsoft.com/dotnet/sdk:8.0-noble`

**.NET Ubuntu Chiseled images:**

- `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled`
- `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra`

**.NET Alpine images:**

- `mcr.microsoft.com/dotnet/aspnet:10.0-alpine`

**.NET Debian images:**

- `mcr.microsoft.com/dotnet/aspnet:8.0`
- `mcr.microsoft.com/dotnet/runtime:8.0`
- `mcr.microsoft.com/dotnet/sdk:8.0`

**Go images:**

- `mcr.microsoft.com/oss/go/microsoft/golang:1.26-azurelinux3.0`
- `mcr.microsoft.com/oss/go/microsoft/golang:1.25-azurelinux3.0`

**Rust build images:**

- `mcr.microsoft.com/azurelinux/base/rust:1`

**OpenJDK images:**

- `mcr.microsoft.com/openjdk/jdk:25-azurelinux`
- `mcr.microsoft.com/openjdk/jdk:25-distroless`
- `mcr.microsoft.com/openjdk/jdk:25-ubuntu`
- `mcr.microsoft.com/openjdk/jdk:21-azurelinux`
- `mcr.microsoft.com/openjdk/jdk:21-distroless`
- `mcr.microsoft.com/openjdk/jdk:21-ubuntu`
- `mcr.microsoft.com/openjdk/jdk:17-distroless`
- `mcr.microsoft.com/openjdk/jdk:17-ubuntu`
- `mcr.microsoft.com/openjdk/jdk:11-distroless`

## Dotnet

### Alpine

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/aspnet:10.0-alpine` | 10.0.16 | - | 0 | 9 | 18 | 127.0 MB | 2026-12-08 | `sha256:9dd98219c969` | `mcr.microsoft.com/dotnet/aspnet:10.0-alpine@sha256:9dd98219c969bce690111b002347724bbcb903c4604ec3bd09b452ed640b816a` |

### Azure Linux

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux3.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 113.0 MB | 2026-12-09 | `sha256:9b19daf196a7` | `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux3.0-distroless@sha256:9b19daf196a7861ad1c5dae0b71e952375ec514b5988a58a5c4dfc1921acdaee` |
| 2 | `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux4.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 120.0 MB | 2026-12-22 | `sha256:3919f09cc381` | `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux4.0-distroless@sha256:3919f09cc381a6ae723fd50f99049a63386b1e93c3c870614585b743989d77cd` |
| 3 | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux3.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 140.0 MB | 2026-12-09 | `sha256:7a37efa64ad2` | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux3.0-distroless@sha256:7a37efa64ad2b50be3f8813042f02a880cd30f63e0c0489df7956f13654fe429` |
| 4 | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux4.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 147.0 MB | 2026-12-22 | `sha256:bedbb3717280` | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux4.0-distroless@sha256:bedbb3717280c288e2ae6d5ac5ab831bdd37c1babba48ebe15dcdf4b217a4118` |
| 5 | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux4.0` | 10.0.405 | - | 0 | 1 | 1 | 943.0 MB | 2026-12-22 | `sha256:f64ac9e04bee` | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux4.0@sha256:f64ac9e04bee5412dcaf15454bc93c8ddfe3a6ed6c9ca9528104fe6f5048f8ca` |
| 6 | `mcr.microsoft.com/dotnet/runtime:8.0-azurelinux3.0-distroless` | 8.0.34 | - | 0 | 6 | 22 | 102.0 MB | 2026-11-10 | `sha256:c67eb11d6d5a` | `mcr.microsoft.com/dotnet/runtime:8.0-azurelinux3.0-distroless@sha256:c67eb11d6d5a6275561190f3e842d5f1172212ba52e32181eb379ec8ef3000fe` |
| 7 | `mcr.microsoft.com/dotnet/runtime:9.0-azurelinux3.0-distroless` | 9.0.23 | - | 0 | 6 | 22 | 108.0 MB | 2026-11-10 | `sha256:b48c851f943e` | `mcr.microsoft.com/dotnet/runtime:9.0-azurelinux3.0-distroless@sha256:b48c851f943e086425c2a16c79553337f678eede0634ccf5ce597b3db0ab4fa0` |
| 8 | `mcr.microsoft.com/dotnet/aspnet:8.0-azurelinux3.0-distroless` | 8.0.34 | - | 0 | 6 | 22 | 127.0 MB | 2026-11-10 | `sha256:9cc006d455a5` | `mcr.microsoft.com/dotnet/aspnet:8.0-azurelinux3.0-distroless@sha256:9cc006d455a547ce9f45370f482454e78cdd2940ea31e89fd79ca9f0a87e15b6` |
| 9 | `mcr.microsoft.com/dotnet/aspnet:9.0-azurelinux3.0-distroless` | 9.0.23 | - | 0 | 6 | 22 | 133.0 MB | 2026-11-10 | `sha256:55738825e188` | `mcr.microsoft.com/dotnet/aspnet:9.0-azurelinux3.0-distroless@sha256:55738825e1888742f8b214b32a2cbc4d94d849aa57f0bf15c31974bdab0e1cc3` |
| 10 | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux3.0` | 10.0.405 | - | 0 | 53 | 110 | 957.0 MB | 2026-12-09 | `sha256:aa3133453686` | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux3.0@sha256:aa3133453686c0b46e594991b9ab14316a411273f00ae8ff9025f1a1f6c1d611` |

### Debian

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime:8.0` | 8.0.34 | - | 1 | 29 | 282 | 194.0 MB | 2026-11-10 | `sha256:21b0f8ba67be` | `mcr.microsoft.com/dotnet/runtime:8.0@sha256:21b0f8ba67bef2f121781d17a8e21956aeaa2d8da8e4b5db0da1ea8f91e2b6a1` |
| 2 | `mcr.microsoft.com/dotnet/aspnet:8.0` | 8.0.34 | - | 1 | 29 | 282 | 218.0 MB | 2026-11-10 | `sha256:dccacae9e0e1` | `mcr.microsoft.com/dotnet/aspnet:8.0@sha256:dccacae9e0e103b5d3ba5fbe442dd8d3316b990cd8f2ec9be0a0ec9db0c0e520` |
| 3 | `mcr.microsoft.com/dotnet/sdk:8.0` | 8.0.428 | - | 1 | 145 | 664 | 868.0 MB | 2026-11-10 | `sha256:1b955f179b02` | `mcr.microsoft.com/dotnet/sdk:8.0@sha256:1b955f179b02df4f0eb5fadedaa898cbe44d620a64aab52eec72c8e91d1355b5` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled` | 10.0.16 | - | 0 | 0 | 26 | 124.0 MB | 2026-12-15 | `sha256:b0d2fb5222be` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled@sha256:b0d2fb5222beaf8dd6501192a8cafbef42a04fcfcc72602ecd4c4e756aacc2fb` |
| 2 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra` | 10.0.16 | - | 0 | 0 | 27 | 162.0 MB | 2026-12-15 | `sha256:d423e62cc928` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra@sha256:d423e62cc92855b5bfcd0ddde7d03d11731d5e689ec82f7e93a1756302a400a8` |
| 3 | `mcr.microsoft.com/dotnet/runtime:10.0-noble` | 10.0.16 | - | 0 | 0 | 40 | 203.0 MB | 2026-12-24 | `sha256:5248d1fe87c7` | `mcr.microsoft.com/dotnet/runtime:10.0-noble@sha256:5248d1fe87c7a74753b99db96a1509850cd22329285e614a2b58a21956ab785d` |
| 4 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble` | 10.0.16 | - | 0 | 0 | 40 | 230.0 MB | 2026-12-24 | `sha256:482bca7e7729` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble@sha256:482bca7e7729e4a3231f67968b91a9ae167943e8d9f1c9b3e8f4ec0216c3afeb` |
| 5 | `mcr.microsoft.com/dotnet/sdk:10.0-noble` | 10.0.405 | - | 0 | 1 | 62 | 911.0 MB | 2026-12-24 | `sha256:20ea3ff66cb4` | `mcr.microsoft.com/dotnet/sdk:10.0-noble@sha256:20ea3ff66cb468380b277c332b64cf816a385e44179a11f43fbd9385de4b0f60` |
| 6 | `mcr.microsoft.com/dotnet/runtime:8.0-noble` | 8.0.34 | - | 0 | 4 | 104 | 193.0 MB | 2026-11-10 | `sha256:7f2884767083` | `mcr.microsoft.com/dotnet/runtime:8.0-noble@sha256:7f28847670838ca16b8d8e228cfacd023fe74b279927d3cd01c640ce1b453283` |
| 7 | `mcr.microsoft.com/dotnet/runtime:9.0-noble` | 9.0.23 | - | 0 | 4 | 104 | 198.0 MB | 2026-11-10 | `sha256:1830446e7cef` | `mcr.microsoft.com/dotnet/runtime:9.0-noble@sha256:1830446e7cef0e0b2eeb9251ac430908fdb91a23909c5cc754cb09b20416e883` |
| 8 | `mcr.microsoft.com/dotnet/aspnet:8.0-noble` | 8.0.34 | - | 0 | 4 | 104 | 217.0 MB | 2026-11-10 | `sha256:fb50a3d0efad` | `mcr.microsoft.com/dotnet/aspnet:8.0-noble@sha256:fb50a3d0efad014b4fa8ee85fa498818172e38216cc73742821319f9db827bb2` |
| 9 | `mcr.microsoft.com/dotnet/aspnet:9.0-noble` | 9.0.23 | - | 0 | 4 | 104 | 223.0 MB | 2026-11-10 | `sha256:d3c3622111a4` | `mcr.microsoft.com/dotnet/aspnet:9.0-noble@sha256:d3c3622111a4f6b380975634fb20dd18b5ecf9b230731017e5eb49ddd765db64` |
| 10 | `mcr.microsoft.com/dotnet/sdk:9.0-noble` | 9.0.321 | - | 0 | 5 | 290 | 863.0 MB | 2026-11-10 | `sha256:eeaa543fc683` | `mcr.microsoft.com/dotnet/sdk:9.0-noble@sha256:eeaa543fc683baaae7389e83786f749add545f68cd2fecff19212f23a3bec58f` |

## Java

### Azure Linux

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/openjdk/jdk:11-distroless` | 11.0.33.1 | - | 0 | 0 | 0 | 324.0 MB | 2026-12-25 | `sha256:25629c80d554` | `mcr.microsoft.com/openjdk/jdk:11-distroless@sha256:25629c80d5542e7322aeb0b7bbbff1edb3d91e041f75c1f5b99cc5365fe6f332` |
| 2 | `mcr.microsoft.com/openjdk/jdk:17-distroless` | 17.0.21.1 | - | 0 | 0 | 0 | 327.0 MB | 2026-12-25 | `sha256:329048beba1b` | `mcr.microsoft.com/openjdk/jdk:17-distroless@sha256:329048beba1baed69d067476103da75159e5d8fe527bae9a97c81b57f32ee78e` |
| 3 | `mcr.microsoft.com/openjdk/jdk:21-distroless` | 21.0.13.1 | - | 0 | 0 | 0 | 355.0 MB | 2026-12-25 | `sha256:b6d7955e3368` | `mcr.microsoft.com/openjdk/jdk:21-distroless@sha256:b6d7955e33683a908ac7b6d74274223a1a6e1427fcf151847df14fdc67504f7e` |
| 4 | `mcr.microsoft.com/openjdk/jdk:25-distroless` | 25.0.5.1 | - | 0 | 0 | 0 | 400.0 MB | 2026-12-25 | `sha256:5801dc839152` | `mcr.microsoft.com/openjdk/jdk:25-distroless@sha256:5801dc839152022072022dae4f52e23b5f057158e725364766a0f3b5165d9a71` |
| 5 | `mcr.microsoft.com/openjdk/jdk:21-azurelinux` | 21.0.13.1 | - | 0 | 0 | 0 | 487.0 MB | 2026-12-25 | `sha256:3d82d5c8ca4e` | `mcr.microsoft.com/openjdk/jdk:21-azurelinux@sha256:3d82d5c8ca4e885a1ed7fe6a2a89c7e527b6f5e469fdd302851bd082180024bd` |
| 6 | `mcr.microsoft.com/openjdk/jdk:25-azurelinux` | 25.0.5.1 | - | 0 | 0 | 0 | 531.0 MB | 2026-12-25 | `sha256:55ac6b227b3a` | `mcr.microsoft.com/openjdk/jdk:25-azurelinux@sha256:55ac6b227b3acf8aa3aa7ff56d8c5c9af87777736fc49113a744674e2e5e706f` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/openjdk/jdk:17-ubuntu` | 17.0.21.1 | - | 0 | 0 | 104 | 456.0 MB | 2026-12-25 | `sha256:1d7a2f631c9b` | `mcr.microsoft.com/openjdk/jdk:17-ubuntu@sha256:1d7a2f631c9bc117547ef1e37fbf7b89f5ded077715156090679c35394a24c88` |
| 2 | `mcr.microsoft.com/openjdk/jdk:21-ubuntu` | 21.0.13.1 | - | 0 | 0 | 104 | 484.0 MB | 2026-12-25 | `sha256:ba7ac266786d` | `mcr.microsoft.com/openjdk/jdk:21-ubuntu@sha256:ba7ac266786d1bf75d7061dd26a61e8cdc43bc07c48ae6720d29dc8af9db4411` |
| 3 | `mcr.microsoft.com/openjdk/jdk:25-ubuntu` | 25.0.5.1 | - | 0 | 0 | 104 | 528.0 MB | 2026-12-25 | `sha256:d19eb0793d43` | `mcr.microsoft.com/openjdk/jdk:25-ubuntu@sha256:d19eb0793d4347e692444cec3f11708ebebb7eb92b306eff933b6c251e7af4c2` |

## Node

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/catalog/nodejs:22-azl4` | 22.22.2 | - | 0 | 0 | 0 | 127.0 MB | 2026-11-17 | `sha256:45977310b6f3` | `mcr.microsoft.com/azurelinux/catalog/nodejs:22-azl4@sha256:45977310b6f303dfee560a7b18eebc4e937c5f34f40dee11b7fe684728f0a3ec` |
| 2 | `mcr.microsoft.com/azurelinux/catalog/nodejs:24-azl4` | 24.24.0 | - | 0 | 23 | 29 | 182.0 MB | 2026-12-22 | `sha256:0b8123979ff5` | `mcr.microsoft.com/azurelinux/catalog/nodejs:24-azl4@sha256:0b8123979ff5a8c90f977e573a0f008237a4e99813ada99eaf45a56a9424c239` |
| 3 | `mcr.microsoft.com/azurelinux/base/nodejs:24.23` | 24.23.0 | :24 | 0 | 28 | 103 | 200.0 MB | 2026-12-07 | `sha256:71e1e7195cc8` | `mcr.microsoft.com/azurelinux/base/nodejs:24.23@sha256:71e1e7195cc8811513b5a82f8baea5af24f29ca8bfe7af4b1b8e9e4b96930a93` |
| 4 | `mcr.microsoft.com/azurelinux/base/nodejs:24.22` | 24.22.3 | - | 0 | 34 | 121 | 200.0 MB | 2026-12-01 | `sha256:2a3f16227988` | `mcr.microsoft.com/azurelinux/base/nodejs:24.22@sha256:2a3f16227988c4ac3900224e04189fde22abdd79acaa2ee7e1616775068dbba0` |
| 5 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23-nonroot` | 24.23.0 | :24-nonroot | 0 | 44 | 110 | 159.0 MB | 2026-12-07 | `sha256:58c5e47c02d4` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23-nonroot@sha256:58c5e47c02d4a1280df86d5e9e04c29c29be4292e49d464969389d452fdb3e3f` |
| 6 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23` | 24.23.0 | :24 | 0 | 44 | 110 | 159.0 MB | 2026-12-07 | `sha256:ba8d6f2b62e8` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23@sha256:ba8d6f2b62e8f3d44cef4ed1236fb1e1930589d6182efa896edab95684d1c3d5` |
| 7 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22-nonroot` | 24.22.3 | - | 0 | 55 | 141 | 159.0 MB | 2026-12-01 | `sha256:98e7f032f4eb` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22-nonroot@sha256:98e7f032f4eb6b2897f70d5caa41c3456840c002a072281f769fbd021c938f2c` |
| 8 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22` | 24.22.3 | - | 0 | 55 | 141 | 159.0 MB | 2026-12-01 | `sha256:3912e9e8878d` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22@sha256:3912e9e8878d900d97a3a6e0b8c3a4c251ad9f940a369eab5e50ac3aa07ebf98` |
| 9 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.21-nonroot` | 24.21.0 | - | 4 | 73 | 213 | 158.0 MB | 2026-10-16 | `sha256:c1f9ccc08d03` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.21-nonroot@sha256:c1f9ccc08d03674c7644bd395e82584e0d16ce65bbb15a26eae4ea02239eec57` |
| 10 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.21` | 24.21.0 | - | 4 | 73 | 213 | 158.0 MB | 2026-10-16 | `sha256:802db036c3a8` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.21@sha256:802db036c3a84ddd010267727c85b582b61a378fe538368de6c611506b7475ec` |

## Python

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/catalog/python:3.14-azl4` | 3.14.11 | - | 0 | 0 | 0 | 88.9 MB | 2026-12-22 | `sha256:090e939ac57e` | `mcr.microsoft.com/azurelinux/catalog/python:3.14-azl4@sha256:090e939ac57eac3cfc63dbd7277e6f9ecee6f3ed3a2e71d51858e19acfa3c9c4` |
| 2 | `mcr.microsoft.com/azurelinux/distroless/python:3.12-nonroot` | 3.12.16 | :3-nonroot | 0 | 8 | 14 | 84.0 MB | 2026-12-07 | `sha256:7effeb4fce7c` | `mcr.microsoft.com/azurelinux/distroless/python:3.12-nonroot@sha256:7effeb4fce7c7d0073974f03b6e3262c1eca74998089c0eacd5f71a10efe6778` |
| 3 | `mcr.microsoft.com/azurelinux/distroless/python:3.12` | 3.12.16 | :3 | 0 | 8 | 14 | 84.0 MB | 2026-12-07 | `sha256:013fde72e818` | `mcr.microsoft.com/azurelinux/distroless/python:3.12@sha256:013fde72e8189adae8ac62c70df9eda754ff4c6ee7923b98e5089f925760377e` |
| 4 | `mcr.microsoft.com/azurelinux/base/python:3.12` | 3.12.16 | :3 | 0 | 13 | 28 | 140.0 MB | 2026-12-07 | `sha256:1c2474330800` | `mcr.microsoft.com/azurelinux/base/python:3.12@sha256:1c2474330800aa8e2d29a823d4efbf55100360284a5823dd5fd74a14c10d6c37` |

## Go

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/oss/go/microsoft/golang:1.26-azurelinux3.0` | 1.26.12 | - | 0 | 42 | 89 | 849.0 MB | 2026-12-23 | `sha256:44a6a753f081` | `mcr.microsoft.com/oss/go/microsoft/golang:1.26-azurelinux3.0@sha256:44a6a753f08153c9ad6c8072d6203963255c15a1f5d7326b93316badac1498d3` |
| 2 | `mcr.microsoft.com/oss/go/microsoft/golang:1.25-azurelinux3.0` | 1.25.14 | - | 3 | 194 | 546 | 811.0 MB | 2026-11-09 | `sha256:a5d4b744e914` | `mcr.microsoft.com/oss/go/microsoft/golang:1.25-azurelinux3.0@sha256:a5d4b744e9142c24601aef0d780820834a3d46d47e11a414dbef1a20f1d11fab` |

## Rust

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/base/rust:1` | 1.98.1 | - | 0 | 53 | 108 | 1.74 GB | 2026-12-18 | `sha256:1c3a270fa26f` | `mcr.microsoft.com/azurelinux/base/rust:1@sha256:1c3a270fa26f1edfc358a35fdb2bdb52a56ced497ac9355a77e57cb79f34d08b` |

## Base / No Runtime

### Azure Linux

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/distroless/minimal:3.0` | 3.0 | - | 0 | 0 | 0 | 3.8 MB | 2026-12-07 | `sha256:05942a71b5c9` | `mcr.microsoft.com/azurelinux/distroless/minimal:3.0@sha256:05942a71b5c9164d6ef7d055e739732c0abec5009f2a022553eef87c90ed8363` |
| 2 | `mcr.microsoft.com/azurelinux/catalog/busybox:1.37-azl4` | 4.0 | - | 0 | 0 | 0 | 4.0 MB | 2026-12-22 | `sha256:7a881d62ab37` | `mcr.microsoft.com/azurelinux/catalog/busybox:1.37-azl4@sha256:7a881d62ab37b8481cf4456a264289a74483e7b254bf9c1bf0221d958a05e511` |
| 3 | `mcr.microsoft.com/azurelinux/core:4-distroless-minimal` | 4.0 | - | 0 | 0 | 0 | 4.1 MB | 2026-12-22 | `sha256:9b958e14423e` | `mcr.microsoft.com/azurelinux/core:4-distroless-minimal@sha256:9b958e14423e8f76d68ab21b9847f7034fb67efc515832511295c2d2a6a2920b` |
| 4 | `mcr.microsoft.com/azurelinux/busybox:1.36` | 3.0 | - | 0 | 0 | 0 | 14.1 MB | 2026-12-07 | `sha256:ea12e467dac5` | `mcr.microsoft.com/azurelinux/busybox:1.36@sha256:ea12e467dac59a1876be921efe1e5474183be0f402a289aa3fb85b4345700217` |
| 5 | `mcr.microsoft.com/azurelinux/core:4-distroless` | 4.0 | - | 0 | 0 | 0 | 21.3 MB | 2026-12-22 | `sha256:86361014d1b5` | `mcr.microsoft.com/azurelinux/core:4-distroless@sha256:86361014d1b59bdc9cce11ff4a9650b8cef7ad18796e028835cf38b4c17de684` |
| 6 | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux3.0-distroless` | 3.0 | - | 0 | 0 | 0 | 29.7 MB | 2026-12-09 | `sha256:46f49d5776bc` | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux3.0-distroless@sha256:46f49d5776bc9a20bb550331f299f7b525846d3e7b13fb4316a814382a62c1d0` |
| 7 | `mcr.microsoft.com/azurelinux/distroless/base:3.0` | 3.0 | - | 0 | 0 | 0 | 34.3 MB | 2026-12-07 | `sha256:785a3d183fc5` | `mcr.microsoft.com/azurelinux/distroless/base:3.0@sha256:785a3d183fc52f45827cd2fcccdb629362a3df9126f45db637942e59130fef7b` |
| 8 | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux4.0-distroless` | 4.0 | - | 0 | 0 | 0 | 36.8 MB | 2026-12-22 | `sha256:d9dabedd52a9` | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux4.0-distroless@sha256:d9dabedd52a9ef0d5eea7d37a9cb15910e28a41e951cd11d47351977029bb5f2` |
| 9 | `mcr.microsoft.com/azurelinux/core:4` | 4.0 | - | 0 | 0 | 0 | 74.2 MB | 2026-12-22 | `sha256:52b703b16f91` | `mcr.microsoft.com/azurelinux/core:4@sha256:52b703b16f917620c0d131d74d11921c31961371df87572b635575fa616d32e1` |
| 10 | `mcr.microsoft.com/azurelinux/base/core:3.0` | 3.0 | - | 0 | 13 | 28 | 76.9 MB | 2026-12-07 | `sha256:3d80808f5246` | `mcr.microsoft.com/azurelinux/base/core:3.0@sha256:3d80808f5246bec33b0ba1c13c11ae5639fb322520b4781a8ca8e061e3817cf9` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled` | 24.04 | - | 0 | 0 | 26 | 14.1 MB | 2026-12-15 | `sha256:60f122b04983` | `mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled@sha256:60f122b04983d628ade272415da828786a987d929162c9e73c7e7baf6a8c2871` |

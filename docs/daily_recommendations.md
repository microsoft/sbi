# Daily Recommended Images by Language

_Generated: 2027-01-02T02:18:05Z. Criteria: lowest critical → high → total vulnerabilities → size. Top 10 per language per base OS._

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
| 2 | `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux4.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 120.0 MB | 2026-12-31 | `sha256:1029e055277f` | `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux4.0-distroless@sha256:1029e055277fffe1920a769c128a80e1904e792f14e262b15328263ca991ddb0` |
| 3 | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux3.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 140.0 MB | 2026-12-09 | `sha256:7a37efa64ad2` | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux3.0-distroless@sha256:7a37efa64ad2b50be3f8813042f02a880cd30f63e0c0489df7956f13654fe429` |
| 4 | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux4.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 147.0 MB | 2026-12-31 | `sha256:61716cd45937` | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux4.0-distroless@sha256:61716cd45937fa36f39a5206b9059f71600be47adab8642a754d79dd1ed8fdcf` |
| 5 | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux4.0` | 10.0.405 | - | 0 | 1 | 1 | 943.0 MB | 2026-12-31 | `sha256:b99ab724520e` | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux4.0@sha256:b99ab724520ec02ad8179320e1c734a621fbb44e6cfe22b332daa8c6681ec492` |
| 6 | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux3.0` | 10.0.405 | - | 0 | 1 | 1 | 957.0 MB | 2027-01-01 | `sha256:84b58ab4453c` | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux3.0@sha256:84b58ab4453c6902675bb8720892862e14bfb3766116ca062ae7e5c072f9e779` |
| 7 | `mcr.microsoft.com/dotnet/runtime:8.0-azurelinux3.0-distroless` | 8.0.34 | - | 0 | 6 | 22 | 102.0 MB | 2026-11-10 | `sha256:c67eb11d6d5a` | `mcr.microsoft.com/dotnet/runtime:8.0-azurelinux3.0-distroless@sha256:c67eb11d6d5a6275561190f3e842d5f1172212ba52e32181eb379ec8ef3000fe` |
| 8 | `mcr.microsoft.com/dotnet/runtime:9.0-azurelinux3.0-distroless` | 9.0.23 | - | 0 | 6 | 22 | 108.0 MB | 2026-11-10 | `sha256:b48c851f943e` | `mcr.microsoft.com/dotnet/runtime:9.0-azurelinux3.0-distroless@sha256:b48c851f943e086425c2a16c79553337f678eede0634ccf5ce597b3db0ab4fa0` |
| 9 | `mcr.microsoft.com/dotnet/aspnet:8.0-azurelinux3.0-distroless` | 8.0.34 | - | 0 | 6 | 22 | 127.0 MB | 2026-11-10 | `sha256:9cc006d455a5` | `mcr.microsoft.com/dotnet/aspnet:8.0-azurelinux3.0-distroless@sha256:9cc006d455a547ce9f45370f482454e78cdd2940ea31e89fd79ca9f0a87e15b6` |
| 10 | `mcr.microsoft.com/dotnet/aspnet:9.0-azurelinux3.0-distroless` | 9.0.23 | - | 0 | 6 | 22 | 133.0 MB | 2026-11-10 | `sha256:55738825e188` | `mcr.microsoft.com/dotnet/aspnet:9.0-azurelinux3.0-distroless@sha256:55738825e1888742f8b214b32a2cbc4d94d849aa57f0bf15c31974bdab0e1cc3` |

### Debian

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime:8.0` | 8.0.34 | - | 1 | 29 | 293 | 194.0 MB | 2026-11-10 | `sha256:21b0f8ba67be` | `mcr.microsoft.com/dotnet/runtime:8.0@sha256:21b0f8ba67bef2f121781d17a8e21956aeaa2d8da8e4b5db0da1ea8f91e2b6a1` |
| 2 | `mcr.microsoft.com/dotnet/aspnet:8.0` | 8.0.34 | - | 1 | 29 | 293 | 218.0 MB | 2026-11-10 | `sha256:dccacae9e0e1` | `mcr.microsoft.com/dotnet/aspnet:8.0@sha256:dccacae9e0e103b5d3ba5fbe442dd8d3316b990cd8f2ec9be0a0ec9db0c0e520` |
| 3 | `mcr.microsoft.com/dotnet/sdk:8.0` | 8.0.428 | - | 1 | 145 | 681 | 868.0 MB | 2026-11-10 | `sha256:1b955f179b02` | `mcr.microsoft.com/dotnet/sdk:8.0@sha256:1b955f179b02df4f0eb5fadedaa898cbe44d620a64aab52eec72c8e91d1355b5` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled` | 10.0.16 | - | 0 | 0 | 26 | 124.0 MB | 2026-12-15 | `sha256:b0d2fb5222be` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled@sha256:b0d2fb5222beaf8dd6501192a8cafbef42a04fcfcc72602ecd4c4e756aacc2fb` |
| 2 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra` | 10.0.16 | - | 0 | 0 | 27 | 162.0 MB | 2026-12-15 | `sha256:d423e62cc928` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra@sha256:d423e62cc92855b5bfcd0ddde7d03d11731d5e689ec82f7e93a1756302a400a8` |
| 3 | `mcr.microsoft.com/dotnet/runtime:10.0-noble` | 10.0.16 | - | 0 | 0 | 40 | 203.0 MB | 2026-12-24 | `sha256:5248d1fe87c7` | `mcr.microsoft.com/dotnet/runtime:10.0-noble@sha256:5248d1fe87c7a74753b99db96a1509850cd22329285e614a2b58a21956ab785d` |
| 4 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble` | 10.0.16 | - | 0 | 0 | 40 | 230.0 MB | 2026-12-24 | `sha256:482bca7e7729` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble@sha256:482bca7e7729e4a3231f67968b91a9ae167943e8d9f1c9b3e8f4ec0216c3afeb` |
| 5 | `mcr.microsoft.com/dotnet/sdk:10.0-noble` | 10.0.405 | - | 0 | 1 | 65 | 911.0 MB | 2026-12-24 | `sha256:20ea3ff66cb4` | `mcr.microsoft.com/dotnet/sdk:10.0-noble@sha256:20ea3ff66cb468380b277c332b64cf816a385e44179a11f43fbd9385de4b0f60` |
| 6 | `mcr.microsoft.com/dotnet/runtime:8.0-noble` | 8.0.34 | - | 0 | 4 | 104 | 193.0 MB | 2026-11-10 | `sha256:7f2884767083` | `mcr.microsoft.com/dotnet/runtime:8.0-noble@sha256:7f28847670838ca16b8d8e228cfacd023fe74b279927d3cd01c640ce1b453283` |
| 7 | `mcr.microsoft.com/dotnet/runtime:9.0-noble` | 9.0.23 | - | 0 | 4 | 104 | 198.0 MB | 2026-11-10 | `sha256:1830446e7cef` | `mcr.microsoft.com/dotnet/runtime:9.0-noble@sha256:1830446e7cef0e0b2eeb9251ac430908fdb91a23909c5cc754cb09b20416e883` |
| 8 | `mcr.microsoft.com/dotnet/aspnet:8.0-noble` | 8.0.34 | - | 0 | 4 | 104 | 217.0 MB | 2026-11-10 | `sha256:fb50a3d0efad` | `mcr.microsoft.com/dotnet/aspnet:8.0-noble@sha256:fb50a3d0efad014b4fa8ee85fa498818172e38216cc73742821319f9db827bb2` |
| 9 | `mcr.microsoft.com/dotnet/aspnet:9.0-noble` | 9.0.23 | - | 0 | 4 | 104 | 223.0 MB | 2026-11-10 | `sha256:d3c3622111a4` | `mcr.microsoft.com/dotnet/aspnet:9.0-noble@sha256:d3c3622111a4f6b380975634fb20dd18b5ecf9b230731017e5eb49ddd765db64` |
| 10 | `mcr.microsoft.com/dotnet/sdk:9.0-noble` | 9.0.321 | - | 0 | 5 | 293 | 863.0 MB | 2026-11-10 | `sha256:eeaa543fc683` | `mcr.microsoft.com/dotnet/sdk:9.0-noble@sha256:eeaa543fc683baaae7389e83786f749add545f68cd2fecff19212f23a3bec58f` |

## Go

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/oss/go/microsoft/golang:1.26-azurelinux3.0` | 1.26.12 | - | 0 | 0 | 0 | 853.0 MB | 2026-12-30 | `sha256:aaaece891535` | `mcr.microsoft.com/oss/go/microsoft/golang:1.26-azurelinux3.0@sha256:aaaece891535510fc30376e464b827ac9b70b00ecdc5e52f62fc3c59c6777523` |
| 2 | `mcr.microsoft.com/oss/go/microsoft/golang:1.25-azurelinux3.0` | 1.25.14 | - | 3 | 194 | 546 | 811.0 MB | 2026-11-09 | `sha256:a5d4b744e914` | `mcr.microsoft.com/oss/go/microsoft/golang:1.25-azurelinux3.0@sha256:a5d4b744e9142c24601aef0d780820834a3d46d47e11a414dbef1a20f1d11fab` |

## Java

### Azure Linux

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/openjdk/jdk:11-distroless` | 11.0.33.1 | - | 0 | 0 | 0 | 324.0 MB | 2027-01-01 | `sha256:ddf27fe67bef` | `mcr.microsoft.com/openjdk/jdk:11-distroless@sha256:ddf27fe67bef45af95067644199324b5aedb38ec754e552ffd1f2241a546d87d` |
| 2 | `mcr.microsoft.com/openjdk/jdk:17-distroless` | 17.0.21.1 | - | 0 | 0 | 0 | 327.0 MB | 2027-01-01 | `sha256:2d65bb2cfaf6` | `mcr.microsoft.com/openjdk/jdk:17-distroless@sha256:2d65bb2cfaf6aac4a0bbf318deeb9eca21ed6bf502219642f225b0f4300fb940` |
| 3 | `mcr.microsoft.com/openjdk/jdk:21-distroless` | 21.0.13.1 | - | 0 | 0 | 0 | 355.0 MB | 2027-01-01 | `sha256:f8a2628ead2c` | `mcr.microsoft.com/openjdk/jdk:21-distroless@sha256:f8a2628ead2c07b4f664dde5b28d6f6a1b99da39bfbb8f29fbb97d458753acb0` |
| 4 | `mcr.microsoft.com/openjdk/jdk:25-distroless` | 25.0.5.1 | - | 0 | 0 | 0 | 400.0 MB | 2027-01-01 | `sha256:641fa6acfe83` | `mcr.microsoft.com/openjdk/jdk:25-distroless@sha256:641fa6acfe837ae95cbca43e40079abb66cd3d4cae0738bc7130bd8d8ecbecfb` |
| 5 | `mcr.microsoft.com/openjdk/jdk:21-azurelinux` | 21.0.13.1 | - | 0 | 0 | 0 | 487.0 MB | 2027-01-01 | `sha256:41d4511e6944` | `mcr.microsoft.com/openjdk/jdk:21-azurelinux@sha256:41d4511e6944d9168c0628b3784db2d4e14757d57ce686ceedf79127bff44a43` |
| 6 | `mcr.microsoft.com/openjdk/jdk:25-azurelinux` | 25.0.5.1 | - | 0 | 0 | 0 | 531.0 MB | 2027-01-01 | `sha256:cef993620219` | `mcr.microsoft.com/openjdk/jdk:25-azurelinux@sha256:cef99362021932fcf9fba38c1ab42fb6f4301317e47baa1cd0a3c662a8bb17a5` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/openjdk/jdk:17-ubuntu` | 17.0.21.1 | - | 0 | 0 | 104 | 457.0 MB | 2027-01-01 | `sha256:b369ca154719` | `mcr.microsoft.com/openjdk/jdk:17-ubuntu@sha256:b369ca15471946d227e80599ae30e0e19ce21619560d73ad4f55fc9dc8feca76` |
| 2 | `mcr.microsoft.com/openjdk/jdk:21-ubuntu` | 21.0.13.1 | - | 0 | 0 | 104 | 484.0 MB | 2027-01-01 | `sha256:3cf78473b30d` | `mcr.microsoft.com/openjdk/jdk:21-ubuntu@sha256:3cf78473b30d1cbbca4e75fe7dc4bc1c685dc795409c285fad973401d1cc971a` |
| 3 | `mcr.microsoft.com/openjdk/jdk:25-ubuntu` | 25.0.5.1 | - | 0 | 0 | 104 | 528.0 MB | 2027-01-01 | `sha256:d35ff0bea40a` | `mcr.microsoft.com/openjdk/jdk:25-ubuntu@sha256:d35ff0bea40ab64765845f4172ef918ea7bc8b91de37578eefce37dc60e3af44` |

## Node

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/catalog/nodejs:22-azl4` | 22.22.2 | - | 0 | 0 | 0 | 127.0 MB | 2026-11-17 | `sha256:45977310b6f3` | `mcr.microsoft.com/azurelinux/catalog/nodejs:22-azl4@sha256:45977310b6f303dfee560a7b18eebc4e937c5f34f40dee11b7fe684728f0a3ec` |
| 2 | `mcr.microsoft.com/azurelinux/base/nodejs:24.24` | 24.24.0 | :24 | 0 | 0 | 0 | 200.0 MB | 2026-12-31 | `sha256:e724efa5e4cb` | `mcr.microsoft.com/azurelinux/base/nodejs:24.24@sha256:e724efa5e4cbcd611994161713eb50fb5c7c3bf0e9e91ec3075ca7a0f951c66d` |
| 3 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.24-nonroot` | 24.24.0 | :24-nonroot | 0 | 23 | 42 | 159.0 MB | 2026-12-31 | `sha256:ecb91e6679d5` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.24-nonroot@sha256:ecb91e6679d5bfb463470cf0c0c4608ce596bba1ca4b27c7ccc6073e335167eb` |
| 4 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.24` | 24.24.0 | :24 | 0 | 23 | 42 | 159.0 MB | 2026-12-31 | `sha256:65f7dd6a56bf` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.24@sha256:65f7dd6a56bfaaa52cb25ff935c10d454d58f53aeb675053c5e3476d6448159d` |
| 5 | `mcr.microsoft.com/azurelinux/catalog/nodejs:24-azl4` | 24.24.0 | - | 0 | 23 | 42 | 182.0 MB | 2026-12-30 | `sha256:5e8d3420a433` | `mcr.microsoft.com/azurelinux/catalog/nodejs:24-azl4@sha256:5e8d3420a433e03b6a1a1042141e1cc4d86b1a55cf92bf983ef7abcb81b0af66` |
| 6 | `mcr.microsoft.com/azurelinux/base/nodejs:24.23` | 24.23.0 | - | 0 | 28 | 103 | 200.0 MB | 2026-12-07 | `sha256:71e1e7195cc8` | `mcr.microsoft.com/azurelinux/base/nodejs:24.23@sha256:71e1e7195cc8811513b5a82f8baea5af24f29ca8bfe7af4b1b8e9e4b96930a93` |
| 7 | `mcr.microsoft.com/azurelinux/base/nodejs:24.22` | 24.22.3 | - | 0 | 34 | 121 | 200.0 MB | 2026-12-01 | `sha256:2a3f16227988` | `mcr.microsoft.com/azurelinux/base/nodejs:24.22@sha256:2a3f16227988c4ac3900224e04189fde22abdd79acaa2ee7e1616775068dbba0` |
| 8 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23-nonroot` | 24.23.0 | - | 0 | 44 | 123 | 159.0 MB | 2026-12-07 | `sha256:58c5e47c02d4` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23-nonroot@sha256:58c5e47c02d4a1280df86d5e9e04c29c29be4292e49d464969389d452fdb3e3f` |
| 9 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23` | 24.23.0 | - | 0 | 44 | 123 | 159.0 MB | 2026-12-07 | `sha256:ba8d6f2b62e8` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23@sha256:ba8d6f2b62e8f3d44cef4ed1236fb1e1930589d6182efa896edab95684d1c3d5` |
| 10 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22-nonroot` | 24.22.3 | - | 0 | 55 | 154 | 159.0 MB | 2026-12-01 | `sha256:98e7f032f4eb` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22-nonroot@sha256:98e7f032f4eb6b2897f70d5caa41c3456840c002a072281f769fbd021c938f2c` |

## Python

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/distroless/python:3.12-nonroot` | 3.12.16 | :3-nonroot | 0 | 0 | 0 | 84.0 MB | 2026-12-31 | `sha256:2008a605b373` | `mcr.microsoft.com/azurelinux/distroless/python:3.12-nonroot@sha256:2008a605b3734b375be1d0a01a4444416c124465fea8adf716c8f5e0bb70cde0` |
| 2 | `mcr.microsoft.com/azurelinux/distroless/python:3.12` | 3.12.16 | :3 | 0 | 0 | 0 | 84.0 MB | 2026-12-31 | `sha256:907c0e3f06e5` | `mcr.microsoft.com/azurelinux/distroless/python:3.12@sha256:907c0e3f06e5d8111fc3fd482ff24d604f1bcc34ef6f86bfa268ca43dcce5ae7` |
| 3 | `mcr.microsoft.com/azurelinux/catalog/python:3.14-azl4` | 3.14.11 | - | 0 | 0 | 0 | 88.9 MB | 2026-12-30 | `sha256:d2026765486d` | `mcr.microsoft.com/azurelinux/catalog/python:3.14-azl4@sha256:d2026765486d29c33a66a684ada6c959760825636519cb63cfdfa3eee598a7a9` |
| 4 | `mcr.microsoft.com/azurelinux/base/python:3.12` | 3.12.16 | :3 | 0 | 0 | 0 | 140.0 MB | 2026-12-31 | `sha256:a0d4f9554a71` | `mcr.microsoft.com/azurelinux/base/python:3.12@sha256:a0d4f9554a7167f8690dfdb1da021eaa209b5a0c57b4600afec3dddead5b06b5` |

## Rust

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/base/rust:1` | 1.98.1 | - | 0 | 0 | 0 | 1.74 GB | 2026-12-31 | `sha256:5b67350dac12` | `mcr.microsoft.com/azurelinux/base/rust:1@sha256:5b67350dac12b9ebae05087ab5ae2135c1edee65fe2280b3eb6c35d0e7a387d4` |

## Base / No Runtime

### Azure Linux

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/distroless/minimal:3.0` | 3.0 | - | 0 | 0 | 0 | 3.8 MB | 2026-12-07 | `sha256:05942a71b5c9` | `mcr.microsoft.com/azurelinux/distroless/minimal:3.0@sha256:05942a71b5c9164d6ef7d055e739732c0abec5009f2a022553eef87c90ed8363` |
| 2 | `mcr.microsoft.com/azurelinux/catalog/busybox:1.37-azl4` | 4.0 | - | 0 | 0 | 0 | 4.0 MB | 2026-12-30 | `sha256:11a583e931c0` | `mcr.microsoft.com/azurelinux/catalog/busybox:1.37-azl4@sha256:11a583e931c0520c5af48964e3959d7148635be92cc9e665b270f3381b2b10c4` |
| 3 | `mcr.microsoft.com/azurelinux/core:4-distroless-minimal` | 4.0 | - | 0 | 0 | 0 | 4.1 MB | 2026-12-30 | `sha256:03b997244d13` | `mcr.microsoft.com/azurelinux/core:4-distroless-minimal@sha256:03b997244d1346ba4825558784557f8cd5e1f4a6eddf11dd6cfed42899008e78` |
| 4 | `mcr.microsoft.com/azurelinux/busybox:1.36` | 3.0 | - | 0 | 0 | 0 | 14.1 MB | 2026-12-31 | `sha256:0916cc1d4743` | `mcr.microsoft.com/azurelinux/busybox:1.36@sha256:0916cc1d4743774db279846cf509c9f7ef96d6d531fd7371076a9bc5a213de5a` |
| 5 | `mcr.microsoft.com/azurelinux/core:4-distroless` | 4.0 | - | 0 | 0 | 0 | 21.3 MB | 2026-12-30 | `sha256:b251307426fa` | `mcr.microsoft.com/azurelinux/core:4-distroless@sha256:b251307426fa648eb4ba7a25cdb9adb7ae376735529b54bb4148af87bde5c463` |
| 6 | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux3.0-distroless` | 3.0 | - | 0 | 0 | 0 | 29.7 MB | 2026-12-09 | `sha256:46f49d5776bc` | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux3.0-distroless@sha256:46f49d5776bc9a20bb550331f299f7b525846d3e7b13fb4316a814382a62c1d0` |
| 7 | `mcr.microsoft.com/azurelinux/distroless/base:3.0` | 3.0 | - | 0 | 0 | 0 | 34.3 MB | 2026-12-31 | `sha256:9b564c1d2409` | `mcr.microsoft.com/azurelinux/distroless/base:3.0@sha256:9b564c1d240969ed3a4ab7571a5af7d3cad05968de1bbc8042b24613eb0527ce` |
| 8 | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux4.0-distroless` | 4.0 | - | 0 | 0 | 0 | 36.7 MB | 2026-12-31 | `sha256:be4fd4b6de07` | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux4.0-distroless@sha256:be4fd4b6de07bcc46bebab6e74ee64cacb9ff5d218ec4e37cbcf084d742a0793` |
| 9 | `mcr.microsoft.com/azurelinux/core:4` | 4.0 | - | 0 | 0 | 0 | 74.2 MB | 2026-12-30 | `sha256:a30efbbaea04` | `mcr.microsoft.com/azurelinux/core:4@sha256:a30efbbaea046b2b6a717c8dc7862ae09feed2149b2b58104a1de5287dab9749` |
| 10 | `mcr.microsoft.com/azurelinux/base/core:3.0` | 3.0 | - | 0 | 0 | 0 | 76.9 MB | 2026-12-31 | `sha256:5004ab67cc14` | `mcr.microsoft.com/azurelinux/base/core:3.0@sha256:5004ab67cc14ef99c4689e2e96022e79703b485ea1b331ce767b6d400cbd8250` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled` | 24.04 | - | 0 | 0 | 26 | 14.1 MB | 2026-12-15 | `sha256:60f122b04983` | `mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled@sha256:60f122b04983d628ade272415da828786a987d929162c9e73c7e7baf6a8c2871` |

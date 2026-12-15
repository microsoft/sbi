# Daily Recommended Images by Language

_Generated: 2026-12-15T02:18:15Z. Criteria: lowest critical → high → total vulnerabilities → size. Top 10 per language per base OS._

**Note:** Image sizes are based on Linux amd64 platform as reported by `docker images` on GitHub runners. Actual sizes may vary significantly on other platforms (macOS, Windows, etc.).

## Scanned Repositories and Images

This report includes analysis from **46 configured sources** across 12 groups (see [repositories.json](../config/repositories.json)):

**Base / minimal images (no runtime):**

- `mcr.microsoft.com/azurelinux/base/core:3.0`
- `mcr.microsoft.com/azurelinux/distroless/base:3.0`
- `mcr.microsoft.com/azurelinux/distroless/minimal:3.0`
- `mcr.microsoft.com/azurelinux/busybox:1.36`

**.NET self-contained / Native AOT deployment bases:**

- `mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled`
- `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux3.0-distroless`

**Azure Linux Python and Node.js images:**

- `azurelinux/base/python`
- `azurelinux/base/nodejs`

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
| 1 | `mcr.microsoft.com/dotnet/aspnet:10.0-alpine` | 10.0.16 | - | 0 | 3 | 3 | 127.0 MB | 2026-12-08 | `sha256:9dd98219c969` | `mcr.microsoft.com/dotnet/aspnet:10.0-alpine@sha256:9dd98219c969bce690111b002347724bbcb903c4604ec3bd09b452ed640b816a` |

### Azure Linux

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux3.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 113.0 MB | 2026-12-09 | `sha256:9b19daf196a7` | `mcr.microsoft.com/dotnet/runtime:10.0-azurelinux3.0-distroless@sha256:9b19daf196a7861ad1c5dae0b71e952375ec514b5988a58a5c4dfc1921acdaee` |
| 2 | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux3.0-distroless` | 10.0.16 | - | 0 | 0 | 0 | 140.0 MB | 2026-12-09 | `sha256:7a37efa64ad2` | `mcr.microsoft.com/dotnet/aspnet:10.0-azurelinux3.0-distroless@sha256:7a37efa64ad2b50be3f8813042f02a880cd30f63e0c0489df7956f13654fe429` |
| 3 | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux3.0` | 10.0.405 | - | 0 | 1 | 1 | 957.0 MB | 2026-12-09 | `sha256:aa3133453686` | `mcr.microsoft.com/dotnet/sdk:10.0-azurelinux3.0@sha256:aa3133453686c0b46e594991b9ab14316a411273f00ae8ff9025f1a1f6c1d611` |
| 4 | `mcr.microsoft.com/dotnet/runtime:8.0-azurelinux3.0-distroless` | 8.0.34 | - | 0 | 6 | 22 | 102.0 MB | 2026-11-10 | `sha256:c67eb11d6d5a` | `mcr.microsoft.com/dotnet/runtime:8.0-azurelinux3.0-distroless@sha256:c67eb11d6d5a6275561190f3e842d5f1172212ba52e32181eb379ec8ef3000fe` |
| 5 | `mcr.microsoft.com/dotnet/runtime:9.0-azurelinux3.0-distroless` | 9.0.23 | - | 0 | 6 | 22 | 108.0 MB | 2026-11-10 | `sha256:b48c851f943e` | `mcr.microsoft.com/dotnet/runtime:9.0-azurelinux3.0-distroless@sha256:b48c851f943e086425c2a16c79553337f678eede0634ccf5ce597b3db0ab4fa0` |
| 6 | `mcr.microsoft.com/dotnet/aspnet:8.0-azurelinux3.0-distroless` | 8.0.34 | - | 0 | 6 | 22 | 127.0 MB | 2026-11-10 | `sha256:9cc006d455a5` | `mcr.microsoft.com/dotnet/aspnet:8.0-azurelinux3.0-distroless@sha256:9cc006d455a547ce9f45370f482454e78cdd2940ea31e89fd79ca9f0a87e15b6` |
| 7 | `mcr.microsoft.com/dotnet/aspnet:9.0-azurelinux3.0-distroless` | 9.0.23 | - | 0 | 6 | 22 | 133.0 MB | 2026-11-10 | `sha256:55738825e188` | `mcr.microsoft.com/dotnet/aspnet:9.0-azurelinux3.0-distroless@sha256:55738825e1888742f8b214b32a2cbc4d94d849aa57f0bf15c31974bdab0e1cc3` |
| 8 | `mcr.microsoft.com/dotnet/sdk:9.0-azurelinux3.0` | 9.0.321 | - | 3 | 60 | 235 | 901.0 MB | 2026-11-10 | `sha256:c785479263b3` | `mcr.microsoft.com/dotnet/sdk:9.0-azurelinux3.0@sha256:c785479263b326cbb43a64940eb16dc0e07f3adf67e2508500242b80d64a17f7` |
| 9 | `mcr.microsoft.com/dotnet/sdk:8.0-azurelinux3.0` | 8.0.428 | - | 3 | 75 | 251 | 899.0 MB | 2026-11-10 | `sha256:d925a0008079` | `mcr.microsoft.com/dotnet/sdk:8.0-azurelinux3.0@sha256:d925a0008079bdde6e19a8d73c0b91d77654b1df20a2eabb3d72ccc6fa36a56e` |

### Debian

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime:8.0` | 8.0.34 | - | 1 | 24 | 274 | 194.0 MB | 2026-11-10 | `sha256:21b0f8ba67be` | `mcr.microsoft.com/dotnet/runtime:8.0@sha256:21b0f8ba67bef2f121781d17a8e21956aeaa2d8da8e4b5db0da1ea8f91e2b6a1` |
| 2 | `mcr.microsoft.com/dotnet/aspnet:8.0` | 8.0.34 | - | 1 | 24 | 274 | 218.0 MB | 2026-11-10 | `sha256:dccacae9e0e1` | `mcr.microsoft.com/dotnet/aspnet:8.0@sha256:dccacae9e0e103b5d3ba5fbe442dd8d3316b990cd8f2ec9be0a0ec9db0c0e520` |
| 3 | `mcr.microsoft.com/dotnet/sdk:8.0` | 8.0.428 | - | 1 | 128 | 603 | 868.0 MB | 2026-11-10 | `sha256:1b955f179b02` | `mcr.microsoft.com/dotnet/sdk:8.0@sha256:1b955f179b02df4f0eb5fadedaa898cbe44d620a64aab52eec72c8e91d1355b5` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime:10.0-noble` | 10.0.16 | - | 0 | 0 | 45 | 203.0 MB | 2026-12-15 | `sha256:fd9f0ef6eebb` | `mcr.microsoft.com/dotnet/runtime:10.0-noble@sha256:fd9f0ef6eebba5a6b277dc9bdc035f0e026b01cd76b7f31ebb589fae2ed552b6` |
| 2 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble` | 10.0.16 | - | 0 | 0 | 45 | 230.0 MB | 2026-12-15 | `sha256:70aed2775011` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble@sha256:70aed2775011f119f2f2cca25a498b252db7bd67e6a683fd2b76ac729c21e784` |
| 3 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled` | 10.0.16 | - | 0 | 1 | 32 | 124.0 MB | 2026-12-08 | `sha256:2721816bf06e` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled@sha256:2721816bf06e13da5a162a9e3ee759ae475697f75730e25cca647976034896e0` |
| 4 | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra` | 10.0.16 | - | 0 | 1 | 33 | 162.0 MB | 2026-12-08 | `sha256:ec3eec864c19` | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra@sha256:ec3eec864c197dc642d95cb0c5439cf4c8b8b2d12a1de3d93438580f3dace63e` |
| 5 | `mcr.microsoft.com/dotnet/sdk:10.0-noble` | 10.0.405 | - | 0 | 1 | 80 | 911.0 MB | 2026-12-15 | `sha256:8e275ae10c1e` | `mcr.microsoft.com/dotnet/sdk:10.0-noble@sha256:8e275ae10c1e25bad09a33afd15ae38a96fb8c7b7183b3a158a35d58e4dd46da` |
| 6 | `mcr.microsoft.com/dotnet/runtime:8.0-noble` | 8.0.34 | - | 0 | 2 | 92 | 193.0 MB | 2026-11-10 | `sha256:7f2884767083` | `mcr.microsoft.com/dotnet/runtime:8.0-noble@sha256:7f28847670838ca16b8d8e228cfacd023fe74b279927d3cd01c640ce1b453283` |
| 7 | `mcr.microsoft.com/dotnet/runtime:9.0-noble` | 9.0.23 | - | 0 | 2 | 92 | 198.0 MB | 2026-11-10 | `sha256:1830446e7cef` | `mcr.microsoft.com/dotnet/runtime:9.0-noble@sha256:1830446e7cef0e0b2eeb9251ac430908fdb91a23909c5cc754cb09b20416e883` |
| 8 | `mcr.microsoft.com/dotnet/aspnet:8.0-noble` | 8.0.34 | - | 0 | 2 | 92 | 217.0 MB | 2026-11-10 | `sha256:fb50a3d0efad` | `mcr.microsoft.com/dotnet/aspnet:8.0-noble@sha256:fb50a3d0efad014b4fa8ee85fa498818172e38216cc73742821319f9db827bb2` |
| 9 | `mcr.microsoft.com/dotnet/aspnet:9.0-noble` | 9.0.23 | - | 0 | 2 | 92 | 223.0 MB | 2026-11-10 | `sha256:d3c3622111a4` | `mcr.microsoft.com/dotnet/aspnet:9.0-noble@sha256:d3c3622111a4f6b380975634fb20dd18b5ecf9b230731017e5eb49ddd765db64` |
| 10 | `mcr.microsoft.com/dotnet/sdk:9.0-noble` | 9.0.321 | - | 0 | 3 | 230 | 863.0 MB | 2026-11-10 | `sha256:eeaa543fc683` | `mcr.microsoft.com/dotnet/sdk:9.0-noble@sha256:eeaa543fc683baaae7389e83786f749add545f68cd2fecff19212f23a3bec58f` |

## Go

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/oss/go/microsoft/golang:1.26-azurelinux3.0` | 1.26.12 | - | 0 | 0 | 0 | 846.0 MB | 2026-12-14 | `sha256:70697257a471` | `mcr.microsoft.com/oss/go/microsoft/golang:1.26-azurelinux3.0@sha256:70697257a471421542080624bea4e6b25819ac942d3116d955583bbea586d409` |
| 2 | `mcr.microsoft.com/oss/go/microsoft/golang:1.25-azurelinux3.0` | 1.25.14 | - | 3 | 107 | 440 | 811.0 MB | 2026-11-09 | `sha256:a5d4b744e914` | `mcr.microsoft.com/oss/go/microsoft/golang:1.25-azurelinux3.0@sha256:a5d4b744e9142c24601aef0d780820834a3d46d47e11a414dbef1a20f1d11fab` |

## Java

### Azure Linux

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/openjdk/jdk:11-distroless` | 11.0.33.1 | - | 0 | 0 | 0 | 324.0 MB | 2026-12-14 | `sha256:e3868cd7310b` | `mcr.microsoft.com/openjdk/jdk:11-distroless@sha256:e3868cd7310bb9fdbe26ac8cc08a4bade295fd3f125e328c18d3d750fcedbd7b` |
| 2 | `mcr.microsoft.com/openjdk/jdk:17-distroless` | 17.0.21.1 | - | 0 | 0 | 0 | 327.0 MB | 2026-12-14 | `sha256:9e0bfc26b649` | `mcr.microsoft.com/openjdk/jdk:17-distroless@sha256:9e0bfc26b6498937a24a7d1b35c7a7a917452cc1a2fad1c75771e653ff054d52` |
| 3 | `mcr.microsoft.com/openjdk/jdk:21-distroless` | 21.0.13.1 | - | 0 | 0 | 0 | 355.0 MB | 2026-12-14 | `sha256:f5eb381c76da` | `mcr.microsoft.com/openjdk/jdk:21-distroless@sha256:f5eb381c76da4eeb64d677f61ff147f6e16b12ff5164aad71a211b9e3b309d4e` |
| 4 | `mcr.microsoft.com/openjdk/jdk:25-distroless` | 25.0.5.1 | - | 0 | 0 | 0 | 400.0 MB | 2026-12-14 | `sha256:d7d23dea74cf` | `mcr.microsoft.com/openjdk/jdk:25-distroless@sha256:d7d23dea74cf4358cdad66b6fc4ad85e547edb21979a2e65025f5d6147cd7e24` |
| 5 | `mcr.microsoft.com/openjdk/jdk:21-azurelinux` | 21.0.13.1 | - | 0 | 0 | 0 | 480.0 MB | 2026-12-14 | `sha256:f9b39d22424d` | `mcr.microsoft.com/openjdk/jdk:21-azurelinux@sha256:f9b39d22424dd6db9f38df6def27c9db163a92e2c10e8d6dc4061f50c0ae2cf4` |
| 6 | `mcr.microsoft.com/openjdk/jdk:25-azurelinux` | 25.0.5.1 | - | 0 | 0 | 0 | 524.0 MB | 2026-12-14 | `sha256:3aec51873d6b` | `mcr.microsoft.com/openjdk/jdk:25-azurelinux@sha256:3aec51873d6b979fd82c25bffd3fbea53628e0d1f54e8d8ef6139c6f3ea77b33` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/openjdk/jdk:17-ubuntu` | 17.0.21.1 | - | 0 | 0 | 108 | 468.0 MB | 2026-12-14 | `sha256:b0d581242c5f` | `mcr.microsoft.com/openjdk/jdk:17-ubuntu@sha256:b0d581242c5f1ba7bfeba1ea91f69ac596adf9c92c7eee7306d6645ff24525ce` |
| 2 | `mcr.microsoft.com/openjdk/jdk:21-ubuntu` | 21.0.13.1 | - | 0 | 0 | 108 | 495.0 MB | 2026-12-14 | `sha256:d50f9bb20ba3` | `mcr.microsoft.com/openjdk/jdk:21-ubuntu@sha256:d50f9bb20ba39336d4b2693ff2f38d37c38ae3adcada4a9685c93de1c15c1c68` |
| 3 | `mcr.microsoft.com/openjdk/jdk:25-ubuntu` | 25.0.5.1 | - | 0 | 0 | 108 | 539.0 MB | 2026-12-14 | `sha256:c6f0aa0e4a58` | `mcr.microsoft.com/openjdk/jdk:25-ubuntu@sha256:c6f0aa0e4a586e83d12c906569e79cef7c1e1b323b2b5327bce5671a34a0f544` |

## Node

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/base/nodejs:24.23` | 24.23.0 | :24 | 0 | 0 | 0 | 200.0 MB | 2026-12-07 | `sha256:71e1e7195cc8` | `mcr.microsoft.com/azurelinux/base/nodejs:24.23@sha256:71e1e7195cc8811513b5a82f8baea5af24f29ca8bfe7af4b1b8e9e4b96930a93` |
| 2 | `mcr.microsoft.com/azurelinux/base/nodejs:24.22` | 24.22.3 | - | 0 | 6 | 21 | 200.0 MB | 2026-12-01 | `sha256:2a3f16227988` | `mcr.microsoft.com/azurelinux/base/nodejs:24.22@sha256:2a3f16227988c4ac3900224e04189fde22abdd79acaa2ee7e1616775068dbba0` |
| 3 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23-nonroot` | 24.23.0 | :24-nonroot | 0 | 22 | 28 | 159.0 MB | 2026-12-07 | `sha256:58c5e47c02d4` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23-nonroot@sha256:58c5e47c02d4a1280df86d5e9e04c29c29be4292e49d464969389d452fdb3e3f` |
| 4 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23` | 24.23.0 | :24 | 0 | 22 | 28 | 159.0 MB | 2026-12-07 | `sha256:ba8d6f2b62e8` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.23@sha256:ba8d6f2b62e8f3d44cef4ed1236fb1e1930589d6182efa896edab95684d1c3d5` |
| 5 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22-nonroot` | 24.22.3 | - | 0 | 32 | 60 | 159.0 MB | 2026-12-01 | `sha256:98e7f032f4eb` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22-nonroot@sha256:98e7f032f4eb6b2897f70d5caa41c3456840c002a072281f769fbd021c938f2c` |
| 6 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22` | 24.22.3 | - | 0 | 32 | 60 | 159.0 MB | 2026-12-01 | `sha256:3912e9e8878d` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.22@sha256:3912e9e8878d900d97a3a6e0b8c3a4c251ad9f940a369eab5e50ac3aa07ebf98` |
| 7 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.21-nonroot` | 24.21.0 | - | 4 | 50 | 132 | 158.0 MB | 2026-10-16 | `sha256:c1f9ccc08d03` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.21-nonroot@sha256:c1f9ccc08d03674c7644bd395e82584e0d16ce65bbb15a26eae4ea02239eec57` |
| 8 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.21` | 24.21.0 | - | 4 | 50 | 132 | 158.0 MB | 2026-10-16 | `sha256:802db036c3a8` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.21@sha256:802db036c3a84ddd010267727c85b582b61a378fe538368de6c611506b7475ec` |
| 9 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.20-nonroot` | 24.20.0 | - | 4 | 62 | 191 | 158.0 MB | 2026-09-11 | `sha256:6538b9fc8550` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.20-nonroot@sha256:6538b9fc85501e2de5f68037b15eb7d08a7fe6220c1667861c79874238a5f9db` |
| 10 | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.20` | 24.20.0 | - | 4 | 62 | 191 | 158.0 MB | 2026-09-11 | `sha256:ca19b8b60f6a` | `mcr.microsoft.com/azurelinux/distroless/nodejs:24.20@sha256:ca19b8b60f6af9efeb5d884a824aa2925b45723919884a45c164615d6330ac6a` |

## Python

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/distroless/python:3.12-nonroot` | 3.12.16 | :3-nonroot | 0 | 0 | 0 | 84.0 MB | 2026-12-07 | `sha256:7effeb4fce7c` | `mcr.microsoft.com/azurelinux/distroless/python:3.12-nonroot@sha256:7effeb4fce7c7d0073974f03b6e3262c1eca74998089c0eacd5f71a10efe6778` |
| 2 | `mcr.microsoft.com/azurelinux/distroless/python:3.12` | 3.12.16 | :3 | 0 | 0 | 0 | 84.0 MB | 2026-12-07 | `sha256:013fde72e818` | `mcr.microsoft.com/azurelinux/distroless/python:3.12@sha256:013fde72e8189adae8ac62c70df9eda754ff4c6ee7923b98e5089f925760377e` |
| 3 | `mcr.microsoft.com/azurelinux/base/python:3.12` | 3.12.16 | :3 | 0 | 0 | 0 | 140.0 MB | 2026-12-07 | `sha256:1c2474330800` | `mcr.microsoft.com/azurelinux/base/python:3.12@sha256:1c2474330800aa8e2d29a823d4efbf55100360284a5823dd5fd74a14c10d6c37` |

## Rust

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/base/rust:1` | 1.98.1 | - | 0 | 0 | 0 | 1.74 GB | 2026-12-07 | `sha256:6438f1f60280` | `mcr.microsoft.com/azurelinux/base/rust:1@sha256:6438f1f602807bd6dc077e798d5ed96ad491aa5c58258fc350fc97f6e208a986` |

## Base / No Runtime

### Azure Linux

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/azurelinux/distroless/minimal:3.0` | 3.0 | - | 0 | 0 | 0 | 3.8 MB | 2026-12-07 | `sha256:05942a71b5c9` | `mcr.microsoft.com/azurelinux/distroless/minimal:3.0@sha256:05942a71b5c9164d6ef7d055e739732c0abec5009f2a022553eef87c90ed8363` |
| 2 | `mcr.microsoft.com/azurelinux/busybox:1.36` | 3.0 | - | 0 | 0 | 0 | 14.1 MB | 2026-12-07 | `sha256:ea12e467dac5` | `mcr.microsoft.com/azurelinux/busybox:1.36@sha256:ea12e467dac59a1876be921efe1e5474183be0f402a289aa3fb85b4345700217` |
| 3 | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux3.0-distroless` | 3.0 | - | 0 | 0 | 0 | 29.7 MB | 2026-12-09 | `sha256:46f49d5776bc` | `mcr.microsoft.com/dotnet/runtime-deps:10.0-azurelinux3.0-distroless@sha256:46f49d5776bc9a20bb550331f299f7b525846d3e7b13fb4316a814382a62c1d0` |
| 4 | `mcr.microsoft.com/azurelinux/distroless/base:3.0` | 3.0 | - | 0 | 0 | 0 | 34.3 MB | 2026-12-07 | `sha256:785a3d183fc5` | `mcr.microsoft.com/azurelinux/distroless/base:3.0@sha256:785a3d183fc52f45827cd2fcccdb629362a3df9126f45db637942e59130fef7b` |
| 5 | `mcr.microsoft.com/azurelinux/base/core:3.0` | 3.0 | - | 0 | 0 | 0 | 76.9 MB | 2026-12-07 | `sha256:3d80808f5246` | `mcr.microsoft.com/azurelinux/base/core:3.0@sha256:3d80808f5246bec33b0ba1c13c11ae5639fb322520b4781a8ca8e061e3817cf9` |

### Ubuntu

| Rank | Image | Version | Also Tagged As | Crit | High | Total | Size | Created | Digest | Pinned Reference |
|------|-------|---------|----------------|------|------|-------|------|---------|--------|------------------|
| 1 | `mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled` | 24.04 | - | 0 | 1 | 32 | 14.1 MB | 2026-12-08 | `sha256:2a1a9082e490` | `mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled@sha256:2a1a9082e490c69c4b0700970a78f1a1435eedaa3671fb2046b788046690485a` |

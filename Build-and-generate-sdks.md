### Prerequisites

Ensure the following tools are installed and present in your `$PATH`:

- [`pulumictl`](https://github.com/pulumi/pulumictl#installation)
- [Go](https://golang.org/dl/) or 1.latest
- [`golangci-lint`](https://golangci-lint.run/welcome/install/)
- [NodeJS](https://nodejs.org/en/) Active or maintenance version ([Node.js Releases](https://nodejs.org/en/about/previous-releases)).  We recommend using [nvm](https://github.com/nvm-sh/nvm) to manage NodeJS installations.
- [Yarn](https://yarnpkg.com/)
- [TypeScript](https://www.typescriptlang.org/)
- [Python](https://www.python.org/downloads/) (called as `python3`).  For recent versions of MacOS, the system-installed version is fine.
- [.NET](https://dotnet.microsoft.com/download)

Note: you don't need .net if you don't plan on generating it.

### Commands to build and generate sdks

- cd provider && go mod tidy && cd -

- make tfgen

- make build_sdks

### To run locally
## Go
- pulumi login --local
- pulumi new go
- pulumi stack
- pulumi plugin install -f <path_to_binary>
- pulumi up


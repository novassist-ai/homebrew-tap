# NovAssist Homebrew tap

This tap contains the Homebrew formulae of NovAssist.

## Install a formula

```bash
brew tap novassist-ai/tap
brew install <formula>
```

In a `Brewfile`:

```ruby
tap "novassist-ai/tap"
brew "<formula>"
```

## `vpn-node-builder`

This formula installs the launcher of the MyCS VPN node builder CLI. The launcher
runs the CLI in a Docker container. [Docker](https://docs.docker.com/get-docker/)
is necessary.

| Command | Docker image | Channel |
|---------|--------------|---------|
| `vpnb` | `ghcr.io/novassist-ai/vpn-node-builder:latest` | Production |
| `vpnb-dev` | `ghcr.io/novassist-ai/vpn-node-builder:dev` | Development |

1. Install the formula:

   ```bash
   brew tap novassist-ai/tap
   brew install vpn-node-builder
   ```

2. Show the help text. The first command also downloads the Docker image:

   ```bash
   vpnb --help
   ```

### Update

```bash
brew update && brew upgrade vpn-node-builder    # The launcher
vpnb update                                     # The Docker image
```

`brew upgrade` does not update the Docker image. To get a new release, run the two
commands.

### Other options

- To use a specified Docker image, set `VPNB_IMAGE`.
- To install the launcher from the `dev` branch, run
  `brew install --HEAD vpn-node-builder`.

For more data, see the
[CLI documentation](https://github.com/novassist-ai/mycs-node/tree/main/apps/clients/vpn-node-builder).

## How the formula gets updates

The production workflow of `mycs-node` updates the formula after each `vpnb_X.Y.Z`
release. Do not change the version in the formula manually. Development releases do
not change the formula.

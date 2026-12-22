# Opencode with tools

Just Opencode in a container with some tools.

## Usage:

```bash
podman run -it --rm \
  -v "$(pwd):/work$(pwd):Z" \
  -w "/work$(pwd)" \
  -v "$HOME/.local/share/opencode:/root/.local/share/opencode:Z" \
  -v "$HOME/.local/state/opencode:/root/.local/state/opencode:Z" \
  -v "$HOME/.config/opencode:/root/.config/opencode:Z" \
  -v "$HOME/.cache/opencode:/root/.cache/opencode:Z" \
  -v /tmp/.X11-unix:/tmp/.X11-unix:ro \
  -v $HOME/.Xauthority:/root/.Xauthority:ro \
  -e DISPLAY=$DISPLAY \
  -e OPENCODE_DISABLE_AUTOUPDATE=true \
  -e GIT_COMMITTER_NAME="Your Name" \
  -e GIT_COMMITTER_EMAIL="your@email.com" \
  -e EDITOR="gnome-text-editor" \
  -e ADW_DEBUG_COLOR_SCHEME="prefer-dark" \
  --security-opt=no-new-privileges \
  --network host \
  ghcr.io/randommm/opencode
```

You might need to create the dirs first:

```bash
mkdir -p \
  $HOME/.local/share/opencode \
  $HOME/.local/state/opencode \
  $HOME/.config/opencode \
  $HOME/.cache/opencode
```

You might also want to add more bind to you podman command, e.g.:

```bash
  -v $HOME/.cache/uv:/root/.cache/uv \
  -v $HOME/.local/share/uv:/root/.local/share/uv \
  -v $HOME/.cache/pip:/root/.cache/pip \
  -v $HOME/.cache/huggingface:/root/.cache/huggingface \
```

## Clipboard support

These lines were added to enable clipboard support (and to use gnome-text-editor when calling /editor):

```bash
  -v /tmp/.X11-unix:/tmp/.X11-unix:ro \
  -v $HOME/.Xauthority:/root/.Xauthority:ro \
  -e DISPLAY=$DISPLAY \
```

If you don't use them, you will need an OSC52 compliant terminal for clipboard to work, e.g.: kitty, konsole, ghostty.

## Alias on .bashrc

Add this function to your `.bashrc` to launch the containerized OpenCode with the current directory mounted as the working directory and your OpenCode configuration persisted between runs. Arguments are passed through to OpenCode; use `--podman-args "..."` to add whitespace-separated options to the Podman command, such as extra mounts or port mappings.

```bash
function opencode {
  local -a opencode_args=()
  local -a custom_podman_args=()

  while (($#)); do
    if [[ "$1" == "--podman-args" ]]; then
      if (($# < 2)); then
        echo "opencode: --podman-args requires an argument" >&2
        return 2
      fi
      # This option is a whitespace-separated list of Podman arguments.
      read -r -a custom_podman_args <<< "$2"
      shift 2
    else
      opencode_args+=("$1")
      shift
    fi
  done

  local network=opencode
  podman network exists "$network" || podman network create "$network" >/dev/null || return

  local podman_args=(
    run
    --network "$network"

    -v "$(pwd):/work$(pwd):Z"
    -w "/work$(pwd)"

    -v "$HOME/.local/share/opencode:/root/.local/share/opencode:Z"
    -v "$HOME/.local/state/opencode:/root/.local/state/opencode:Z"
    -v "$HOME/.config/opencode:/root/.config/opencode:Z"
    -v "$HOME/.cache/opencode:/root/.cache/opencode:Z"

    # Example of other binds you might want
    # -v "$HOME/.cache/uv:/root/.cache/uv"
    # -v "$HOME/.local/share/uv:/root/.local/share/uv"
    # -v "$HOME/.local/share/uv/python/:$HOME/.local/share/uv/python/:ro"
    # -v "$HOME/.config/uv/uv.toml:/root/.config/uv/uv.toml"
    # -v "$HOME/.cache/pip:/root/.cache/pip"
    # -v "$HOME/.cache/huggingface:/root/.cache/huggingface"

    -v /tmp/.X11-unix:/tmp/.X11-unix:ro
    -v $HOME/.Xauthority:/root/.Xauthority:ro
    -e DISPLAY=$DISPLAY
    -e OPENCODE_DISABLE_AUTOUPDATE=true
    -e GIT_COMMITTER_NAME="Your Name"
    -e GIT_COMMITTER_EMAIL="your@email.com"
    -e EDITOR="gnome-text-editor"
    -e ADW_DEBUG_COLOR_SCHEME="prefer-dark"
    --security-opt=no-new-privileges
    --network host

    "${custom_podman_args[@]}"

  )

  if [[ "${opencode_args[0]-}" == "pair" ]]; then
    local container_name="opencode-pair-$$"
    podman "${podman_args[@]}" -d --name "$container_name" \
      --entrypoint tail ghcr.io/randommm/opencode -F /dev/null || return
    podman exec -it "$container_name" opencode "${opencode_args[@]}"
  else
    podman "${podman_args[@]}" -it --rm \
      ghcr.io/randommm/opencode "${opencode_args[@]}"
  fi
}
```

Pass extra Podman options with `--podman-args`; other arguments are passed to
OpenCode. The Podman options are whitespace-separated, so individual options
cannot contain spaces:

`opencode pair` starts a detached container with a keepalive process, then runs
the pairing command interactively inside it. This keeps the container running
after the pairing link is printed.

```bash
opencode --some-opencode-arg --podman-args "-v something:something -p 1332 --network host" --some-other-opencode-arg
```

The wrapper uses the Podman network named `opencode`, creating it on the first
run if it does not already exist. All containers started by this wrapper join
that network.

# Zapret - Single Step, Bypass DPI Blocks

We save you the hassle of installing Zapret and make it easy to bypass access blocks with a single command.

## Installation

You can install it as follows.

```shell
curl -fsSL https://raw.github.com/keift/zapret/refs/heads/main/src/install.sh | sudo bash
```

## Uninstall

You can uninstall it as follows.

```shell
curl -fsSL https://raw.github.com/keift/zapret/refs/heads/main/src/uninstall.sh | sudo bash
```

## Screenshots

Here it is.

<img src="./assets/screenshot-1.png" width="100%"/>

## Parameters

Installation settings can be changed in the following ways.

> | Parameter             | Type   | Default     | Description                                                                                                                                                                             |
> | --------------------- | ------ | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
> | `--strict`            | Flag   | `false`     | This parameter allows you to use the strictest method among the blockcheck results.                                                                                                     |
> | `--parallel`          | Flag   | `false`     | This parameter allows you to run the blockcheck in parallel.                                                                                                                            |
> | `--blockcheck-domain` | Option | _automatic_ | This tool finds the correct domain name by sequentially testing blocked websites in different countries for blockcheck. This parameter allows you to specify this domain name yourself. |
>
> Example:
>
> ```shell
> curl -fsSL https://raw.github.com/keift/zapret/refs/heads/main/src/install.sh | sudo bash -s -- --strict
> ```

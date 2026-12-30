<p align="center">
  <a href="https://sp-night.github.io">
    <img src="https://raw.githubusercontent.com/sp-night/sp-night.github.io/main/public/logo-noite.svg" width="120" alt="SP Night — the Pico do Jaraguá at dusk, aviation beacon lit, the city's lights at the foot of the range">
  </a>
</p>

<h1 align="center">SP Night for <a href="https://github.com/atuinsh/atuin">Atuin</a></h1>

<p align="center">
  <strong>The sodium lamp turns the whole city this colour.</strong><br>
  A dark colour scheme with São Paulo as its reference — the sodium street lamp,<br>
  exposed concrete, the free span of the MASP, the drizzle before the rain.
</p>

<p align="center">
  <a href="https://sp-night.github.io"><strong>sp-night.github.io</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/palette">palette</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/spec">spec</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/ports">ports</a>
</p>

---

## The flavours

All three are dark, by decision. The previews below are synthetic — drawn from the
palette itself, so they can never drift from what you install.

### Noite Paulista — `sp_night_noite.toml`

The city at 3am. Blue-violet dark, the sodium lamp burning warm on top.

![Atuin themed with SP Night Noite Paulista](assets/preview-noite.svg)

### Garoa — `sp_night_garoa.toml`

The same window, seen through the drizzle. Flat grey — the garoa does not cool
the city down, it washes it out.

![Atuin themed with SP Night Garoa](assets/preview-garoa.svg)

### Pico do Jaraguá — `sp_night_jaragua.toml`

The same night, seen from the city's highest point. Near-black surfaces, with
the forest left to the accents — and the red-and-white tower lit at the summit.

![Atuin themed with SP Night Pico do Jaraguá](assets/preview-jaragua.svg)

## Install

atuin reads themes from a `themes` folder beside its `config.toml`. Run
`atuin info` to see where that is; this guide uses `~/.config/atuin`.

Grab the flavour you want (or all three):

```sh
mkdir -p ~/.config/atuin/themes
curl -Lo ~/.config/atuin/themes/sp_night_noite.toml \
  https://raw.githubusercontent.com/sp-night/atuin/main/themes/sp_night_noite.toml
```

Then name it in `config.toml`:

```toml
[theme]
name = "sp_night_noite"
```

> [!NOTE]
> An older atuin does not know the `Syntax…` names and refuses the whole
> theme. Upgrade it, or delete those lines.

## What gets themed

| atuin meaning | Role | Meaning |
|---|---|---|
| `Base` | `ui.fg` | the arguments, and all plain text |
| `Important` / `Title` | `ui.accent` | the selected tab and the titles, in *sódio* |
| `AlertInfo` | `diagnostic.ok` | how long a command took, when it worked |
| `AlertError` | `ui.accent` | the same when it failed, and also the whole selected line, which is why it is not red |
| `AlertWarn` | `ui.match` | atuin also paints the letters your search matched with this one |
| `Guidance` / `Annotation` / `Muted` | `ui.fg_dim` / `ui.fg_muted` | how long ago, the help and the counters stay behind the command |
| `SyntaxCommand` / `SyntaxFlag` | `syntax.function` / `syntax.attribute` | the same command line the fish port draws |
| `SyntaxString` / `SyntaxOperator` | `syntax.string` / `syntax.operator` | quotes in *ibira*, pipes and redirections in *sereno* |

No hex in this repo was picked by hand. Every value comes from the
[SP Night palette](https://sp-night.github.io/palette) through its role layer,
both published as data:
[`palette.json`](https://sp-night.github.io/palette.json) and
[`roles.json`](https://sp-night.github.io/roles.json). The contrast floors those
colours have to clear are [written down in the spec](https://sp-night.github.io/spec)
and enforced in CI.

## The mapping

[`atuin.toml.tmpl`](atuin.toml.tmpl) is the full record of which atuin meaning means which
role — the table above in complete form. The files in
[`themes/`](themes) are what it resolves to, one per flavour.

You never need it to use the theme: the shipped files are plain text and final.
It is here so the mapping survives, and so a retuned palette can be rolled
through this port without anyone re-deciding which command failed.

## License

[MIT](LICENSE)

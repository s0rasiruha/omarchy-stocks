# Stocks for Omarchy

Personal fork maintained by s0rasiruha, based on
[5d0tal1gat0r/omarchy-stocks](https://github.com/5d0tal1gat0r/omarchy-stocks).
Original MIT attribution is preserved. See [MAINTAINING.md](MAINTAINING.md).

A Wall-Street-style ticker tape for the Omarchy Quattro bar. The tape scrolls
your symbols (`AAPL 305.59 ▲0.42%  •  NVDA …`) in the theme's green/red; click
it for a panel with sparklines, a detail chart with range selector, key stats
and a currency switch. Quotes and FX rates come from Yahoo Finance — no API key.

![preview](preview.png)

## Install

```sh
omarchy plugin add https://github.com/s0rasiruha/omarchy-stocks.git --enable
```

The widget lands in the bar's centerEnd section (beside the clock). Move it with:

```sh
omarchy bar move io.github.s0rasiruha.stocks --section right
```

## Usage

| where | action | effect |
|-------|--------|--------|
| tape | left click | open / close the panel (Esc closes, Tab switches panels) |
| tape | middle click | refresh now |
| tape | right click / hover | pause the tape (hover pauses while pointing) |
| panel | `1D 5D 1M 6M 1Y` | chart range (persisted) |
| panel | `USD ⇄` chip | left click: next currency · right click: previous · `Native` = each quote in its own currency |
| panel | click a row | show that symbol's chart and stats |
| panel | `Open on Yahoo Finance ↗` | open the selected symbol in your browser |

IPC (for keybindings): `omarchy-shell io.github.s0rasiruha.stocks toggle|open|close|refresh|pause`

## Configure

Settings live on the widget's entry in `~/.config/omarchy/shell.json` and apply
instantly:

```sh
omarchy bar set io.github.s0rasiruha.stocks symbols '["AAPL","MSFT","BTC-USD","^GSPC"]' --json
omarchy bar set io.github.s0rasiruha.stocks tickerWidth 260
omarchy bar set io.github.s0rasiruha.stocks scrollSpeed 30
omarchy bar set io.github.s0rasiruha.stocks currency EUR
omarchy bar set io.github.s0rasiruha.stocks compact true --json    # "AAPL ▲0.42%" without the price
```

| key | default | meaning |
|-----|---------|---------|
| `symbols` | `["AAPL","NVDA","SPCX","GOOGL"]` | any Yahoo Finance symbols (stocks, ETFs, `BTC-USD`, `EURUSD=X`, `^GSPC`); a comma-separated string also works |
| `refreshMinutes` | `5` | quote refresh interval (minimum 1) |
| `tickerWidth` | `180` | tape width in px (minimum 80) |
| `barSymbol` | `""` | pin one watchlist symbol, e.g. `BTC-USD`, as a static bar label; empty keeps the scrolling tape |
| `scrollSpeed` | `20` | tape speed in px/s; `0` = static |
| `compact` | `false` | drop the price from the tape |
| `chartRange` | `1d` | one of `1d 5d 1mo 6mo 1y` (the panel chips set this) |
| `currency` | `""` (native) | show every price in this currency, e.g. `EUR` (the panel chip sets this) |
| `currencies` | `["USD","EUR","GBP","JPY","CHF"]` | what the currency chip cycles through |
| `upColor` / `downColor` | theme `green` / `red` | override the tints with a hex color, e.g. `"#a6e3a1"` |

Unknown symbols show as `Not Found` in the panel and are left out of the tape.
Colors follow the current theme's `colors.toml`; themes without a `green` get a
neutral fallback.

## Develop

From your development checkout:

```sh
node --test test/model.test.js
omarchy plugin validate "$PWD"
qmllint -I /usr/share/omarchy/shell BarWidget.qml Panel.qml
```

After testing and pushing changes, update the installed copy with:

```sh
omarchy plugin update io.github.s0rasiruha.stocks
```

Keep development in a separate checkout; the installed plugin follows this fork.

`Model.js` holds every piece of logic that does not need QML (parsing, formatting,
conversion, chart geometry) so it can be tested with plain Node.

## Remove

```sh
omarchy plugin remove io.github.s0rasiruha.stocks
```

## License

MIT

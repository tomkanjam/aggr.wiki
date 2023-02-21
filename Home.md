Indicator scripting is just javascript with a sprinkles of aggr specific things in it.<br>
It will be executed every time the chart needs a refresh, default to 1s defined by the Refresh Rate chart option.<br>
So the goal when writing those is to go straight to the point, and void loops, conditions as much as possible.<br> 

## Built in variables
`vbuy` amount of buys (reported amount of buys at market) <br>
`vsell` amount of sells (reported amount of sells at market) <br>
`cbuy` number of market orders executed on buy side <br>
`csell` number of market orders executed on sell side <br>
`lbuy` amount of short liquidations <br>
`lsell` amount of long liquidations <br>
`time` alias for renderer.localTimestamp<br>
`renderer` (or `bar`, alias of `renderer`) internal object describing the current state of the chart <br>
```typescript
{
  type: 'time' | 'tick' // type of timescale
  timeframe: number // current timeframe in second for time type, number of ticks for tick type
  timestamp: number // epoch time for time type, origin bar epoch time + number of ticks for tick type
  localTimestamp: number // timestamp adjusted  with timezone offset
  length: number // number of bars drawn (including this one)
  bar: Bar // simplified bar with volume sums of each activated sources
  sources: { [name: string]: Bar } // all sources bars (including the hidden ones)
}
```
`series` internal array containing the [series API](https://tradingview.github.io/lightweight-charts/docs#creating-a-series) of the current indicator <br><br>
`fns` internal array containing all utility function states<br><br>

## Built in functions
* `avg_close(bar: Bar)`: number<br>
return the averaged close of all activated sources in the given bar object

* `avg_ohlc(bar: Bar)`: {OHLC}<br>
return the averaged ohlc object of all activated sources in the given bar object

* `avg_heikinashi(bar: Bar)`: {OHLC}<br>
return the averaged Heikin Ashi ohlc object of all activated sources in the given bar object

* `ohlc(value: number)`: {OHLC}<br>
create a ohlc object out of a single value<br>
wicks will only be visible using realtime data (as the script will be executed multiple for each bars)

* `cum(value: number)`: number<br>
return the current value + value of the previous candle

* `cum_ohlc(value: number)`: {OHLC}<br>
same as `ohlc` except the output is cumulative

* `highest(value: number, length: number)`: number<br>
return the highest value within the last n bars

* `lowest(value: number, length: number)`: number<br>
return the lowest value within the last n bars

* `pivot_high(value: number, left: number, right: number)`: number | null<br>
will search for high price that was not exceeded during n bars to the left (past data) and n bars to the right (future data)

* `pivot_low(value: number, left: number, right: number)`: number | null<br>
same as pivot_high but instead will search for the low 

* `avg(value: number[])`: number<br>
simple average of a given set of values

* `sum(value: number, length: number)`: number<br>
return the sum of the last n values

* `linreg(value: number, length: number)`: number<br>
return the linear regression of a source (non optimized)

* `ema(value: number, length: number)`: number<br>
return the exponential moving average of a source

* `sma(value: number, length: number)`: number<br>
return the simple moving average of a source

## Plotting


### The basics of plotting

* `line(value: number)`<br>
Plot line

* `candlestick(ohlc: OHLC)`<br>
* `candlestick(open: number, high: number, low: number, close: number)`<br>
Plot candles

* `bar(ohlc: OHLC)`<br>
* `bar(open: number, high: number, low: number, close: number)`<br>
Plot OHLC (the one without body)

* `histogram(value: number)`<br>
Plot histogram bars, supports dynamic coloring

* `area(value: number)`<br>
Plot line with a gradient fill below it (from 0 to line)

* `cloudarea(lowerValue: number, higherValue: number)`<br>
Fill a continuous range, supports dynamic coloring<br>
Used for ichimoku, ma ribbon, bb

* `brokenarea(lowerValue: number, higherValue: number)`<br>
Same as cloudarea except it can have breaks (much like floating rectangles) 
Used to plot S/R, pivot points


### Customization

All plotting functions take options __arguments__ that you add **after** the ones described above. All series options are documented [here](https://tradingview.github.io/lightweight-charts/docs/api/interfaces/SeriesOptionsCommon) (and a few sections which follow that).

Simple line coloring and a title
```javascript
line($price.close, color=red, title=BTCUSD)
```

Simple line with custom color and width using option
```javascript
line($price.close, color=options.color, lineWidth=4)
```

The histogram series custom coloring require that you enter the full plot object into the plotting function
```javascript
histogram({
  time: time,
  value: vbuy - vsell,
  color: vbuy > vsell ? 'green' : 'red'
})
```

Cloud area use dedicated option for when higherValue is above or below lowerValue
```javascript
ma50=sma($price.close, 50)
ma20=sma($price.close, 20)

cloudarea(ma50, ma20, positiveColor=options.bullColor, negativeColor=options.bearColor)
```

Note that all series options are set when the serie is created and __CANNOT__ change during it's execution.<br>
Because of that, sadly, the following script won't work :
```javascript
var change = myvar - myvar[1]
var color = myvar > 0 ? 'green' : 'red'
line($price.close, color=color)
```

### Plots ordering
Within an indicator, the first plotted series is below the last plotted one.<br>
Accross multiple indicators, the first one to get processed will be in back, last in front.<br>

Note that an indicator being required by another will always get processed before the other, __and plotted before as well__ meaning it will be shown below the one requiring it. <br>
Grouping all your plots in the same indicator is the only way around it ATM.
```javascript
// first get the avg price ohlc
var price = avg_ohlc(bar)

// do whatever with it
line(sma(price.close, 50))
line(sma(price.close, 100))
line(sma(price.close, 200))

// then plot price
candlestick(price)
```


## Access series API
### Drawing horizontal lines
Accessing the series API let you use the priceLine feature from Lightweight Charts. 
You can come up with a script showing current support and resistance and use :
```
if (certainConditionMatch) {
  if (buyhere) {
    // remove previous line
    series[0].removePriceLine(buyhere)
  }
  buyhere = series[0].createpriceline({ 
    price: 41365, // y
    index: bar.length, // x
    title: 'right there'
  })`
}
```

You attach horizontal lines to an existing series, it will determine which scale the lines will use.

See [price line documentation](https://tradingview.github.io/lightweight-charts/docs/api/interfaces/PriceLineOptions) for details about horizontal lines. 

### Adding markers
When writing a script that give you signals, you may want use markers to print something distinctive at a specific time and price on the chart. <br>
The marker api works a little different from the priceLines : 
- Create a persistent variable (array) in your script to store all the markers
- When a certain condition match, add the marker to the variable
- **When you added a marker**, call series[* index of the serie*].setMarkers(*your variable*) to update the chart with the new marker

```javascript
// markers needs a serie to get attached to
line($price.close, color=transparent)

if (markers === 0) {
  // first script execution (0 is default values for all persistent variables)

  // create a var to store already drawn markers
  markers = []

  // contain the last marker that can change as the bar update
  repaintableMarker = null
}

if (repaintableMarker && repaintableMarker.time < time) {
  // bar is +1 since active marker was added, lock it in the array
  markers.push(repaintableMarker)

  // free up active marker
  repaintableMarker = null
}

var newMarker = null

// big money strategy
var bearSignal = lbuy > ema(vsell, 7) * 0.005
var bullSignal = lsell > ema(vbuy, 7) * 0.005

if (bearSignal) {
  // newMarker is a temporary variable (not included in the indicator state)
  // to avoid it being treated as persistent variable we wrap it inside parenthesis
  (newMarker) = {
    time: time,
    position: 'aboveBar',
    color: 'red',
    shape: 'arrowDown'
  }
}

if (bullSignal) {
  (newMarker) = {
    time: time,
    position: 'belowBar',
    color: 'lime',
    shape: 'arrowUp'
  }
}

if (newMarker || (repaintableMarker && !newMarker)) {
  // override persistent variable repaintable marker
  repaintableMarker = newMarker
  
  if (series[0].setMarkers) {
    series[0].setMarkers(markers.concat(repaintableMarker))
  }
}
```

See [markers documentation](https://tradingview.github.io/lightweight-charts/docs/api#seriesmarkerposition) for details about markers. 


## Defining custom options
All occurrences of 'options.`youOptionName`' from the script are automatically attached to a setting in the indicator window.<br>
The value and name of the option will determine the type of input that will appear in the indicator window, according to the following rules :
- an hex / rgb color as a value will show a color picker
- if the name start with "show" or "toggle" the option is a checkbox
- a default value of `14` if option name end with the word 'length'
- a default color of `#c3a87a` if option name end with the word 'color'
- otherwise it's a simple number input which reacts to mouse wheel, up/down arrow etc) 

## Variables
### Declaring a variable
Define a variable by writing an **alphanumeric** string (no dash, no underscore) in front of the `=` sign.
The declaration **will not work** if the variable is wrapped.

```javascript
myvar=1
console.log(myvar) // 1
```
`myvar` is now accessible and stored in the indicator state.<br>
From there, you can use it in any operations or plot :
```javascript
if (time % (60 * 60) === 0) {
  myvar = 0
}
myvar += 1
line(sma(myvar, 14))
```

or and access its previous value
```javascript
myvar=$price.close
var change = myvar - myvar[1]
histogram(sma(change, 14))

console.log(change) // output the difference
console.log(myvar) // output the last close
console.log(myvar[0]) // same
console.log(myvar[1]) // output previous close
console.log(#myvar) // prefixing the var name with a '#' will give you the full values of that var [number, number]
console.log(avg(#myvar)) // the # is perfect for avg function which require a set of values
```

The moment you start accessing past value of a variable, it becomes an array with length = the maximum bars that will get requested in the script.<br>

```javascript
myvar=$price.close
console.log(myvar[0], myvar[1], myvar[10])
console.log(#myvar.length) // 11 assuming the chart have more than 10 bars in it
```

You can force a variable to retain a certain number of values by wrapping the length in parenthesis when declaring it

```javascript
myvar(10)=$price.close
console.log(avg(#myvar)) // average of last 10 bars
```

### Declaring a temporary variable
If a variable is only temporary and has no persistance requirement it is recommended to prefix it with a `var`.<br>
This way it won't be included in the indicator state, in this example myvar is always undefined at the beginning of the script.
```javascript
var myvar=vbuy+vsell
```
And __WILL__ improve the memory footprint of your script.


## Accessing function state
Indicator's variables and functions have their own state, which is used by the chart to know what the previous values was<br>
All periodic functions (like sma, ema, sum etc) have a "sum", "count", and "points" state as described [here](https://github.com/Tucsky/aggr/blob/1c0e451f45614cd87027af015f520286dc11026c/src/components/chart/serieUtils.ts#L297).
__Even tho you won't need it most of the time__ these states can be mutated from the indicator script itself.
```javascript
// hourly VWAP
if (time % (60 * 60) === 0) {
  // top of the hour
  // clear both 'sum' fns states
  // bit hacky but it works 🤡
  fns[0].state.sum=fns[1].state.sum=0
  fns[0].state.count=fns[1].state.count=0
  fns[0].state.points=fns[1].state.points=[]
}
vol = vbuy + vsell
pricevol = $price.close * vol

line(sum(pricevol, options.length) / sum(vol, options.length))
```

## Referencing sources
In aggr term a `source` is a `market` aka an association of `exchange` + `symbol` where the symbol is a association of `base currency` and `quote currency`. 
> COINBASE:BTC-USD

You can reference those in the script **as long as the pane is listening to it**.<br>
On runtime the given source is transformed to an reference of the bar source object<br>
> renderer.sources['COINBASEBTC-USD']

Which contains the following properties

```javascript
{
  open: number,
  high: number,
  low: number,
  close: number,
  vbuy: number,
  vsell: number,
  csell: number,
  csell: number,
  lbuy: number,
  lsell: number,
  pair: string,
  exchange: string,
  active: boolean,
  empty: boolean,
}
```

This ensure only the coinbase price is plotted
```javascript
line(COINBASE:BTC-USD.close, title=BTCUSD)
```

Same as above but in the form of candlesticks
```javascript
candlestick(COINBASE:BTC-USD.open, COINBASE:BTC-USD.high, COINBASE:BTC-USD.low, COINBASE:BTC-USD.close)
```

Creating custom indexes
```javascript
candlestick(ohlc((COINBASE:BTC-USD.close + BITSTAMP:btcusd.close + BITFINEX:BTCUSD.close) / 3), title=CustomIndex)
```

## Referencing other indicators / plots
Plots reference is crucial to getting a decent performance score on the chart.<br>
For example I wouldn't call `avg_ohlc` more than **once** on the whole chart.<br>

Indicator has a `name` and an `id` which is generated from the name (special characters are replaced with dash, always lowercase, and unique across all indicators)<br>
Prefix the id of another indicator with a `$` to get his value. Assuming you have a "Price" indicator which is enabled by default, you can create an indicator and do that :

```javascript
line($price.close)
```

It will work because the indicator Price only have one plot, in that case l'ID of the plot become the indicator ID.<br>
But you might have many plots in a single indicator. In that case best option is to pass an id option in the plotting function.

In indicator 1
```javascript
plotcandlestick(avg_ohlc(bar), id=test)
```

In indicator 2
```javascript
line($test.close)
```
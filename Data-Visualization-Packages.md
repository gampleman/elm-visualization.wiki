Visualizing data can be a daunting task. Currently there exist a number of packages that can help.

**[gampleman/elm-visualization](https://github.com/gampleman/elm-visualization)** is a great choice, but perhaps someone has implemented something that suits your particular problem better? Here's a list of community packages and resources that can help you pick a data viz package for the job.

**Note:** A possibly more up to date listing can be found on the [Elm Catalog Data Visualization page](https://korban.net/elm/catalog/).

**Legend**  
🏗 - Not published in package catalog  
⚓️ - Requires JS through ports  
🗃 - Uses JS via a custom element

## General Purpose 

### [enetsee/facet-plot-alpha](http://package.elm-lang.org/packages/enetsee/facet-plot-alpha/latest)

A "Grammar of Graphics" based approach to data visualization, where you can compose a small set of primitive visual marks and that data can be encoded as some visual attribute of those marks.

### [terezka/elm-plot](http://package.elm-lang.org/packages/terezka/elm-plot/latest)

With smart defaults inspired by Edward Tufte, this package tries to be an opinionated guide for common data viz needs.

### [simonh1000/elm-charts](http://package.elm-lang.org/packages/simonh1000/elm-charts/latest)

A very simple library, but has some of the basics covered.

### [gicentre/elm-vega](http://package.elm-lang.org/packages/gicentre/elm-vega/latest) ⚓️ 

This is a type safe elm wrapper around the Vega-lite specification language that then is passed into the JS Vega client. 

## Particular Visualizations

### [justinmimbs/elm-arc-diagram](http://package.elm-lang.org/packages/justinmimbs/elm-arc-diagram/latest)

An arc diagram for visualizing acyclic digraphs.

### [brenden/elm-tree-diagram](http://package.elm-lang.org/packages/brenden/elm-tree-diagram/latest)

Drawing diagrams of trees.

### [folkertdev/elm-hexbin](http://package.elm-lang.org/packages/folkertdev/elm-hexbin/latest)

A HexBin plot is a scatter plot where the data is distributed over a grid of regular hexagons. This clustering makes it easier to spot the density of your data.

### [folkertdev/elm-treemap](http://package.elm-lang.org/packages/folkertdev/elm-treemap/latest)

Treemaps are a method of visualizing data to communicate the relative size of some value.

### [jweir/sparkline](http://package.elm-lang.org/packages/jweir/sparkline/latest)

Word-size data graphics - sparklines.

### [sixty-north/elm-price-chart](http://package.elm-lang.org/packages/sixty-north/elm-price-chart/latest)

Candlestick chart.

### [avh4/burndown-charts](https://package.elm-lang.org/packages/avh4/burndown-charts/latest/)

Burdown chart.

## Maps

### [kennib/elm-maps](http://package.elm-lang.org/packages/kennib/elm-maps/4.2.0/)

An elm library for interactive maps.

### [klaftertief/slippery-slope](https://github.com/klaftertief/slippery-slope) 🏗 

A WIP maps package.

### [gampleman/elm-mapbox](https://package.elm-lang.org/packages/gampleman/elm-mapbox/latest/) ⚓️ 🗃 

Wrapper around MapboxGL.js for high quality/high performance web maps.

## Utilities

These packages don't actually do data visualization, but can be useful in this domain.

- [dawehner/elm-colorbrewer](http://package.elm-lang.org/packages/dawehner/elm-colorbrewer/latest) - brewer colors suitable for data visualization
- [folkertdev/one-true-path-experiment](http://package.elm-lang.org/packages/folkertdev/one-true-path-experiment/latest) - SVG path based drawing primitives
- [elm-community/typed-svg](http://package.elm-lang.org/packages/elm-community/typed-svg/latest) - a much nicer replacement for elm-lang/svg
- [mgold/elm-geojson](http://package.elm-lang.org/packages/mgold/elm-geojson/latest) - dealing with GeoJSON
- [kuon/elm-hsluv](http://package.elm-lang.org/packages/kuon/elm-hsluv/1.0.1/HSLuv) - HSLuv perceptually uniform color space implementation
- [Janiczek/color-hcl](http://package.elm-lang.org/packages/Janiczek/color-hcl/latest) - HCL colorspace (also good for perceptual uniformity)
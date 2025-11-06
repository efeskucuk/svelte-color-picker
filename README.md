# Svelte Color Picker [\[Demo Page\]](https://efeskucuk.github.io/svelte-color-picker/)
 [![svelte-v3](https://img.shields.io/badge/svelte-v3-blueviolet.svg)](https://svelte.dev)
## Installation

With npm
```sh
$ cd yourSvelteProject
$ npm i svelte-color-picker
```

## Usage
In your component :
```jsx
<script>
import {HsvPicker} from 'svelte-color-picker';

function colorCallback(rgba) {
	console.log(rgba.detail)
}
</script>

<HsvPicker on:colorChange={colorCallback} startColor={"#FBFBFB"}/>
```


## Components

Svelte Color Picker currently has one type of colorpicker.

#### \</HsvPicker>
| Props | Value Type | Use |
| ----- | ---------- | --- |
| on:colorChange | function | Called whenever the color changes (event.detail contains { r, g, b, a }). |
| startColor | string | Initializes color picker with the value (hexadecimal without alpha), e.g. "#FF0000". |
| background | string | Background color of the picker container (CSS color). Default: "#f2f2f2". |
| opacity | number | Initial alpha value between 0 and 1. Default: 1. |
| alphaSelector | boolean | Show or hide the alpha (opacity) slider. Default: true. |
| colorInfoBox | boolean | Show or hide the color info box (hex and RGB). Default: true. |
| hexCodeInfo | boolean | Show or hide the hex code inside the info box. Default: true. |
| rgbInfo | boolean | Show or hide the RGB values inside the info box. Default: true. |
| width | number (px) | Overall picker width in pixels. Default: 240. |
| height | number (px) | Overall picker height in pixels. Default: 265. |
| colorsquareHeight | number \| null (px) | Optional explicit colorsquare height in pixels. If null, it's computed proportionally from `width`. Default: null. |

License
----

MIT

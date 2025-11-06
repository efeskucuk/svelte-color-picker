<script>
  // TODO change back to package hue selector import {HsvPicker} from 'svelte-color-picker';
  import HsvPicker from "../../src/HsvPicker.svelte";

  // alpha value (0-1) captured separately so we don't modify the original callback
  let a = 1;

  function colorCallback(rgb) {
    let r = rgb.detail.r;
    let g = rgb.detail.g;
    let b = rgb.detail.b;
    let a = rgb.detail.a;
    let bw = 255 - (r + g + b) / 4;

    let main = document.querySelector(".main");
    main.style.background = `rgb(${r},${g},${b}, ${a})`;
    let header = document.querySelector("h3");
    header.style.color = `rgb(${bw},${bw},${bw})`;
    let p = document.querySelector("p");
    p.style.color = `rgb(${bw},${bw},${bw})`;
    let body = document.querySelector("body");
    body.style.background = `rgb(${bw},${bw},${bw})`;
  }

  // separate handler to capture alpha for reactive display without changing colorCallback
  function captureAlpha(event) {
    a = event.detail.a;
  }
</script>

<head>
  <script async defer src="https://buttons.github.io/buttons.js"></script>
</head>

<div class="main">
  <div class="container">
    <h3>Svelte Color Picker</h3>
    <p>A color picker component for svelte.</p>
    <a
      class="github-button"
      href="https://github.com/qintarp/svelte-color-picker"
      data-icon="octicon-star"
      data-size="large"
      data-show-count="true"
      aria-label="Star qintarp/svelte-color-picker on GitHub">Star</a
    >
  </div>
  <div class="container">
    <HsvPicker on:colorChange={colorCallback} on:colorChange={captureAlpha} startColor={"#82EAEA"} width={600} height={600} />
  </div>
</div>

<style>
  h3 {
    padding: 0;
    margin: 0;
    font-family: sans-serif;
  }

  p {
    margin: 10px 5px;
  }

  .main {
    border-radius: 20px;
    width: 600px;
    padding: 20px;
    margin: 0 auto;
  }
  .container {
    display: inline-block;
    vertical-align: top;
  }
</style>

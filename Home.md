Welcome to the asif-khan wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Flying Dragon</title>
  <style>
    canvas {
      background: skyblue;
      display: block;
      margin: 0 auto;
    }
  </style>
</head>
<body>
<canvas id="dragonCanvas" width="800" height="400"></canvas>
<script>
  const canvas = document.getElementById('dragonCanvas');
  const ctx = canvas.getContext('2d');

  let dragon = {
    x: 0,
   
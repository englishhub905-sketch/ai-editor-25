<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>KG Editor .AI - Image Editor by Karan Garg</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@700&family=Roboto:wght@400;500&display=swap');

  body {
    margin: 0;
    background: linear-gradient(135deg, #141e30, #243b55);
    font-family: 'Roboto', sans-serif;
    color: #00fff7;
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
    padding: 2rem;
  }

  header {
    text-align: center;
    margin-bottom: 2rem;
  }

  header h1 {
    font-family: 'Orbitron', sans-serif;
    font-weight: 700;
    font-size: 3rem;
    letter-spacing: 0.1em;
    text-shadow:
      0 0 10px #00fff7,
      0 0 20px #00fff7,
      0 0 30px #00fff7;
  }

  header .author {
    font-size: 1.2rem;
    font-weight: 500;
    color: #00ffeaaa;
    letter-spacing: 0.05em;
    margin-top: 0.2rem;
    text-shadow: 0 0 8px #00fff7aa;
  }

  main {
    background: rgba(0, 0, 0, 0.75);
    padding: 2rem;
    border-radius: 15px;
    box-shadow:
      0 0 40px #00fff7,
      inset 0 0 30px #00fff7;
    max-width: 800px;
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  #canvas-container {
    background: #011f27;
    padding: 1rem;
    border-radius: 10px;
    box-shadow: inset 0 0 15px #00fff7;
    margin-bottom: 1rem;
    max-width: 100%;
    overflow: auto;
  }

  canvas {
    max-width: 100%;
    border-radius: 10px;
    box-shadow:
      0 0 20px #00fff7;
  }

  #controls {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    justify-content: center;
    margin-top: 1rem;
    width: 100%;
  }

  button, input[type="range"] {
    background: linear-gradient(90deg, #00fff7, #00bcd4);
    border: none;
    padding: 0.7rem 1.5rem;
    border-radius: 50px;
    font-family: 'Orbitron', sans-serif;
    font-weight: 700;
    font-size: 1rem;
    color: #000;
    cursor: pointer;
    box-shadow:
      0 0 15px #00fff7,
      0 0 40px #00fff7;
    transition: all 0.3s ease;
  }

  button:hover, input[type="range"]:hover {
    background: linear-gradient(90deg, #00bcd4, #00fff7);
    box-shadow:
      0 0 25px #00fff7,
      0 0 60px #00fff7;
  }

  input[type="file"] {
    display: none;
  }

  label[for="upload"] {
    background: linear-gradient(90deg, #00fff7, #00bcd4);
    padding: 0.7rem 1.5rem;
    border-radius: 50px;
    font-family: 'Orbitron', sans-serif;
    font-weight: 700;
    font-size: 1rem;
    color: #000;
    cursor: pointer;
    box-shadow:
      0 0 15px #00fff7,
      0 0 40px #00fff7;
    transition: all 0.3s ease;
    margin-bottom: 1rem;
  }

  label[for="upload"]:hover {
    background: linear-gradient(90deg, #00bcd4, #00fff7);
    box-shadow:
      0 0 25px #00fff7,
      0 0 60px #00fff7;
  }

  .slider-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 180px;
    color: #00fff7cc;
  }

  .slider-container label {
    font-family: 'Roboto', sans-serif;
    font-weight: 500;
    margin-bottom: 0.3rem;
  }

  #crop-area {
    border: 2px dashed #00fff7;
    position: absolute;
    cursor: move;
    display: none;
    background: rgba(0, 255, 255, 0.1);
  }

  /* Responsive */
  @media (max-width: 600px) {
    main {
      padding: 1rem;
    }
    #controls {
      gap: 0.7rem;
    }
    button, label[for="upload"], input[type="range"] {
      font-size: 0.9rem;
      padding: 0.5rem 1rem;
    }
    .slider-container {
      width: 140px;
    }
  }
</style>
</head>
<body>

<header>
  <h1>KG Editor .AI</h1>
  <div class="author">By Karan Garg</div>
</header>

<main>
  <label for="upload">Upload Image</label>
  <input type="file" id="upload" accept="image/*" />

  <div id="canvas-container" style="position:relative;">
    <canvas id="canvas"></canvas>
    <div id="crop-area"></div>
  </div>

  <div id="controls">

    <button id="start-crop">Crop</button>
    <button id="apply-crop" disabled>Apply Crop</button>
    <button id="cancel-crop" disabled>Cancel Crop</button>

    <button id="resize-smaller" title="Resize to 80%">Resize 80%</button>
    <button id="resize-original" title="Resize to 100%">Reset Size</button>

    <button id="reset-effects" title="Reset all effects">Reset Effects</button>

    <div class="slider-container" style="width: 150px;">
      <label for="brightness">Brightness</label>
      <input type="range" id="brightness" min="50" max="150" value="100" />
    </div>

    <button id="grayscale">Grayscale</button>
    <button id="sepia">Sepia</button>
    <button id="invert">Invert</button>
  </div>
</main>

<script>
  const upload = document.getElementById('upload');
  const canvas = document.getElementById('canvas');
  const ctx = canvas.getContext('2d');
  const cropArea = document.getElementById('crop-area');
  const startCropBtn = document.getElementById('start-crop');
  const applyCropBtn = document.getElementById('apply-crop');
  const cancelCropBtn = document.getElementById('cancel-crop');
  const resizeSmallerBtn = document.getElementById('resize-smaller');
  const resizeOriginalBtn = document.getElementById('resize-original');
  const resetEffectsBtn = document.getElementById('reset-effects');
  const brightnessSlider = document.getElementById('brightness');
  const grayscaleBtn = document.getElementById('grayscale');
  const sepiaBtn = document.getElementById('sepia');
  const invertBtn = document.getElementById('invert');

  let originalImage = null;
  let currentImage = null;
  let scale = 1;
  let filters = {
    brightness: 100,
    grayscale: false,
    sepia: false,
    invert: false,
  };

  // Crop variables
  let cropping = false;
  let cropStart = {x:0, y:0};
  let cropRect = {x:0, y:0, w:0, h:0};
  let dragging = false;
  let dragOffset = {x:0, y:0};

  function resetCanvasSize(img) {
    canvas.width = img.width;
    canvas.height = img.height;
    canvas.style.width = img.width + 'px';
    canvas.style.height = img.height + 'px';
  }

  function drawImage() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.filter = buildFilterString();
    ctx.drawImage(currentImage, 0, 0, canvas.width, canvas.height);
  }

  function buildFilterString() {
    let f = `brightness(${filters.brightness}%)`;
    if(filters.grayscale) f += ' grayscale(100%)';
    if(filters.sepia) f += ' sepia(100%)';
    if(filters.invert) f += ' invert(100%)';
    return f;
  }

  function applyFilters() {
    drawImage();
  }

  // Load Image from upload
  upload.addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = function(evt) {
      const img = new Image();
      img.onload = function() {
        originalImage = img;
        currentImage = img;
        scale = 1;
        filters = {
          brightness: 100,
          grayscale: false,
          sepia: false,
          invert: false,
        };
        resetCanvasSize(img);
        drawImage();
        resetEffectsBtn.disabled = false;
        resizeOriginalBtn.disabled = false;
        resizeSmallerBtn.disabled = false;
      }
      img.src = evt.target.result;
    }
    reader.readAsDataURL(file);
  });

  // Resize functions
  resizeSmallerBtn.addEventListener('click', () => {
    if (!currentImage) return;
    scale *= 0.8;
    resizeCanvas();
  });

  resizeOriginalBtn.addEventListener('click', () => {
    if (!originalImage) return;
    scale = 1;
    resizeCanvas(true);
  });

  function resizeCanvas(reset = false) {
    if(reset) {
      canvas.width = originalImage.width;
      canvas.height = originalImage.height;
      currentImage = originalImage;
    } else {
      canvas.width = originalImage.width * scale;
      canvas.height = originalImage.height * scale;
      // Draw scaled image to temp canvas to keep quality
      const tempCanvas = document.createElement('canvas');
      tempCanvas.width = canvas.width;
      tempCanvas.height = canvas.height;
      const tempCtx = tempCanvas.getContext('2d');
      tempCtx.filter = buildFilterString();
      tempCtx.drawImage(originalImage, 0, 0, canvas.width, canvas.height);
      currentImage = new Image();
      currentImage.src = tempCanvas.toDataURL();
      currentImage.onload = () => {
        drawImage();
      }
      return;
    }
    drawImage();
  }

  // Effects buttons
  grayscaleBtn.addEventListener('click', () => {
    filters.grayscale = !filters.grayscale;
    applyFilters();
  });

  sepiaBtn.addEventListener('click', () => {
    filters.sepia = !filters.sepia;
    applyFilters();
  });

  invertBtn.addEventListener('click', () => {
    filters.invert = !filters.invert;
    applyFilters();
  });

  brightnessSlider.addEventListener('input', (e) => {
    filters.brightness = e.target.value;
    applyFilters();
  });

  resetEffectsBtn.addEventListener('click', () => {
    filters = {
      brightness: 100,
      grayscale: false,
      sepia: false,
      invert: false,
    };
    brightnessSlider.value = 100;
    applyFilters();
  });

  // Crop functionality
  startCropBtn.addEventListener('click', () => {
    if (!currentImage) return;
    cropping = true;
    cropArea.style.display = 'block';
    cropArea.style.left = '20px';
    cropArea.style.top = '20px';
    cropArea.style.width = '150px';
    cropArea.style.height = '150px';
    cropRect = {x: 20, y: 20, w: 150, h: 150};
    applyCropBtn.disabled = false;
    cancelCropBtn.disabled = false;
    startCropBtn.disabled = true;
  });

  cancelCropBtn.addEventListener('click', () => {
    cropping = false;
    cropArea.style.display = 'none';
    applyCropBtn.disabled = true;
    cancelCropBtn.disabled = true;
    startCropBtn.disabled = false;
  });

  applyCropBtn.addEventListener('click', () => {
    if (!cropping) return;
    const sx = cropRect.x;
    const sy = cropRect.y;
    const sw = cropRect.w;
    const sh = cropRect.h;

    if(sw <= 0 || sh <= 0) {
      alert('Crop area invalid!');
      return;
    }

    // Create cropped image
    const croppedCanvas = document.createElement('canvas');
    croppedCanvas.width = sw;
    croppedCanvas.height = sh;
    const croppedCtx = croppedCanvas.getContext('2d');

    // Apply filters before cropping
    croppedCtx.filter = buildFilterString();
    croppedCtx.drawImage(canvas, sx, sy, sw, sh, 0, 0, sw, sh);

    // Update main canvas
    canvas.width = sw;
    canvas.height = sh;
    currentImage = new Image();
    currentImage.src = croppedCanvas.toDataURL();
    currentImage.onload = () => {
      drawImage();
      cropping = false;
      cropArea.style.display = 'none';
      applyCropBtn.disabled = true;
      cancelCropBtn.disabled = true;
      startCropBtn.disabled = false;
    }
  });

  // Drag and resize crop area
  cropArea.addEventListener('mousedown', (e) => {
    if(!cropping) return;
    dragging = true;
    dragOffset.x = e.clientX - cropArea.offsetLeft;
    dragOffset.y = e.clientY - cropArea.offsetTop;
    e.preventDefault();
  });

  window.addEventListener('mouseup', () => {
    dragging = false;
  });

  window.addEventListener('mousemove', (e) => {
    if(!dragging) return;
    let newX = e.clientX - dragOffset.x;
    let newY = e.clientY - dragOffset.y;

    // Constrain inside canvas container
    const containerRect = canvas.parentElement.getBoundingClientRect();
    newX = Math.max(0, Math.min(newX, containerRect.width - cropArea.offsetWidth));
    newY = Math.max(0, Math.min(newY, containerRect.height - cropArea.offsetHeight));

    cropArea.style.left = newX + 'px';
    cropArea.style.top = newY + 'px';

    cropRect.x = newX;
    cropRect.y = newY;
  });
</script>

</body>
</html>

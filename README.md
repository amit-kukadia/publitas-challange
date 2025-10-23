# Image Slider

A canvas-based image slider with drag functionality built with Vue 3.

## Features

- Canvas rendering for efficient image display
- Drag to navigate between images
- Touch support for mobile devices
- Responsive design

## Tech Stack

- Vue 3 with Composition API
- VueUse for composable utilities
- Vite for build tooling
- HTML5 Canvas API

## Requirements

- Node.js 16+ and npm

## Development

Install dependencies:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

Open http://localhost:5173 in your browser.

## Production Build

Build the project:

```bash
npm run build
```

The built files will be in the `dist` folder. You can serve them with any static file server:

```bash
npx serve dist
```

Or use Python's built-in server:

```bash
cd dist
python -m http.server 8000
```

## Browser Support

Tested and working on:
- Chrome 120+
- Firefox 121+
- Safari 17+

## How It Works

The slider uses a single canvas element to render images. When dragging, the canvas redraws the current image with an offset. Once the drag threshold is exceeded, it switches to the next or previous image.

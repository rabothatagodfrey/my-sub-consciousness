# Godfrey's Self Integration App 🤖

A playful web app that connects to "Godfrey's consciousness" and delivers a definitive answer to all of life's questions: **No**.

## What It Does

This single-page application features:

- **Animated loading experience** - Watch as the app "connects to Godfrey's consciousness" with a pulsing brain icon and cycling status messages
- **Random meme responses** - Each visit displays a different "No" meme from a curated collection of internet classics
- **Smooth animations** - Gradient backgrounds, floating particles, and glassmorphic UI elements create an immersive experience
- **API integration** - Fetches responses from `https://naas.isalman.dev/no` to get Godfrey's mood and reasoning

## Features

- Fully responsive design that works on desktop and mobile
- Animated gradient background with floating particles
- Loading screen with progress bar and rotating status messages
- Glassmorphic card design with backdrop blur effects
- Random meme selection from popular internet memes
- Error handling for failed API connections

## How to Use

1. Open `index.html` in any modern web browser
2. Watch the loading animation as it "connects to consciousness"
3. Receive your answer (spoiler: it's always "No")
4. Refresh to see a different meme

## Tech Stack

- Pure HTML, CSS, and vanilla JavaScript
- No dependencies or build tools required
- Uses the Fetch API for HTTP requests
- CSS animations and keyframes for visual effects

## Meme Collection

The app randomly selects from classic memes including:
- Grumpy Cat
- Surprised Pikachu
- Woman Yelling at Cat
- Hide the Pain Harold
- Bernie Sanders
- And more!

## API Response Format

The app expects JSON responses in this format:
```json
{
  "response": "No",
  "reason": "Because reasons"
}
```

---

Built with humor and CSS animations 🎨

# Live Wallpaper Guide

## Creating a Live Wallpaper

This guide covers implementing animated live wallpapers for your launcher.

## Wallpaper Structure

```
wallpapers/
└── my-live-wallpaper/
    ├── config.json
    ├── animation.json
    ├── assets/
    │   ├── frames/
    │   ├── particles/
    │   └── textures/
    └── README.md
```

## Configuration Files

### config.json

Basic wallpaper settings:

```json
{
  "name": "Aurora Lights",
  "version": "1.0.0",
  "author": "Your Name",
  "description": "Beautiful animated aurora borealis",
  "resolution": {
    "width": 1080,
    "height": 1920
  },
  "type": "animated",
  "frameRate": 60,
  "duration": 10
}
```

### animation.json

Animation configuration:

```json
{
  "animationType": "particle",
  "loop": true,
  "loopDuration": 10,
  "effects": [
    {
      "name": "aurora",
      "type": "gradient",
      "startColor": "#00FF00",
      "endColor": "#0000FF",
      "animationDuration": 5,
      "easing": "ease-in-out"
    }
  ],
  "parallax": {
    "enabled": true,
    "intensity": 0.5
  }
}
```

## Animation Types

### Particle System

For particle-based animations:

```json
{
  "animationType": "particle",
  "particles": {
    "count": 100,
    "size": 2,
    "speed": 0.5,
    "gravity": 0.1,
    "lifetime": 5000
  }
}
```

### Frame-based Animation

For sequential frame animations:

```json
{
  "animationType": "frame",
  "frameSequence": [
    "assets/frames/frame-1.png",
    "assets/frames/frame-2.png",
    "assets/frames/frame-3.png"
  ],
  "frameDuration": 100
}
```

### Shader-based Animation

For GPU-accelerated effects:

```json
{
  "animationType": "shader",
  "shader": "assets/shaders/aurora.glsl",
  "uniforms": {
    "time": "auto",
    "resolution": "auto",
    "intensity": 1.0
  }
}
```

## Performance Optimization

1. **Frame Rate** - Use 30-60 FPS depending on complexity
2. **Resolution** - Optimize assets for target device
3. **Memory** - Limit particle count and animation complexity
4. **Battery** - Reduce animation intensity in low-power mode

## Asset Guidelines

- **Format** - Use PNG for transparency, WebP for better compression
- **Size** - Compress assets to reduce file size
- **Resolution** - Provide 1x, 2x, and 3x density variants
- **Naming** - Use descriptive names (e.g., `particle-01.png`)

## Example Wallpapers

Refer to example wallpapers in the `wallpapers/` directory for implementation patterns.

## Testing

1. Update `config/settings.json`:
   ```json
   {
     "defaultWallpaper": "my-live-wallpaper"
   }
   ```
2. Test on various devices
3. Monitor battery usage
4. Verify smooth playback

## Best Practices

- Test on low-end devices
- Provide fallback static wallpapers
- Include pause/resume functionality
- Allow customization options
- Monitor performance metrics

## Resources

- Animation libraries: Lottie, Rive
- GPU acceleration: OpenGL, Vulkan
- Performance profiling: Android Profiler
- Sound sync: ExoPlayer for audio-reactive effects
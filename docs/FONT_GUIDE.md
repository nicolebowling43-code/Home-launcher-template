# Font Management Guide

## Adding Custom Fonts

This guide explains how to manage and integrate custom fonts in your launcher.

## Font Structure

```
fonts/
├── roboto/
│   ├── Roboto-Light.ttf
│   ├── Roboto-Regular.ttf
│   ├── Roboto-Medium.ttf
│   ├── Roboto-Bold.ttf
│   └── metadata.json
├── open-sans/
│   ├── OpenSans-Light.ttf
│   ├── OpenSans-Regular.ttf
│   ├── OpenSans-Bold.ttf
│   └── metadata.json
└── fonts.json
```

## Font Metadata

### metadata.json

Define font properties:

```json
{
  "name": "Roboto",
  "family": "Roboto",
  "author": "Google Fonts",
  "license": "Apache 2.0",
  "url": "https://fonts.google.com/specimen/Roboto",
  "weights": [
    {
      "weight": 300,
      "style": "normal",
      "file": "Roboto-Light.ttf"
    },
    {
      "weight": 400,
      "style": "normal",
      "file": "Roboto-Regular.ttf"
    },
    {
      "weight": 500,
      "style": "normal",
      "file": "Roboto-Medium.ttf"
    },
    {
      "weight": 700,
      "style": "normal",
      "file": "Roboto-Bold.ttf"
    }
  ]
}
```

### fonts.json

Main font registry:

```json
{
  "defaultFont": "roboto",
  "availableFonts": [
    "roboto",
    "open-sans",
    "inter",
    "poppins"
  ],
  "fontSizes": {
    "small": 12,
    "medium": 16,
    "large": 20,
    "xlarge": 24,
    "title": 32
  }
}
```

## Supported Font Formats

- **TTF** - TrueType Font (recommended)
- **OTF** - OpenType Font
- **WOFF** - Web Open Font Format
- **WOFF2** - Web Open Font Format 2.0

## Font Optimization

### Subsetting

Reduce font file size by subsetting characters:

```bash
pyftsubset font.ttf --unicodes=U+0020-U+007E --output-file=font-subset.ttf
```

### Compression

Compress font files:

```bash
gzip -9 font.ttf
```

### Variable Fonts

Use variable fonts to reduce file size:

- Single file for multiple weights
- Smooth interpolation between weights
- Better performance

## Best Practices

1. **Licensing** - Ensure fonts are properly licensed
2. **Readability** - Choose fonts with good readability at small sizes
3. **Loading** - Lazy-load fonts to improve startup time
4. **Caching** - Implement font caching for faster load times
5. **Testing** - Test fonts on various device screens

## Using Google Fonts

Popular font sources:

- [Google Fonts](https://fonts.google.com) - Free, open-source fonts
- [Font Awesome](https://fontawesome.com) - Icon fonts
- [Material Design Icons](https://materialdesignicons.com) - Icon font

## Implementation Example

In your launcher code:

```java
// Load font
Typeface typeface = Typeface.createFromAsset(context.getAssets(), 
    "fonts/roboto/Roboto-Bold.ttf");

// Apply to TextView
TextView textView = findViewById(R.id.title);
textView.setTypeface(typeface);
```

## Accessibility Considerations

- Ensure sufficient contrast
- Use readable font sizes (minimum 12sp)
- Avoid overly decorative fonts
- Test with screen readers
- Support dynamic type scaling

## Performance Tips

- Load fonts on demand
- Cache font instances
- Limit number of font families
- Use system fonts as fallback
- Monitor memory usage

## Resources

- Google Fonts API: https://www.googleapis.com/webfonts/v1/
- Font Squirrel: https://www.fontsquirrel.com
- Fontello: https://fontello.com (icon font generator)
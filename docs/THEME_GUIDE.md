# Theme Guide

## Creating a Custom Theme

This guide walks you through creating a custom theme for the Home Launcher.

## Theme Structure

Each theme should follow this directory structure:

```
themes/
└── my-custom-theme/
    ├── colors.json
    ├── fonts.json
    ├── assets/
    │   ├── icons/
    │   ├── backgrounds/
    │   └── ui-elements/
    └── theme.json
```

## Theme Configuration Files

### colors.json

Define your color palette:

```json
{
  "primary": "#FF6B6B",
  "secondary": "#4ECDC4",
  "accent": "#FFE66D",
  "background": "#1A1A1A",
  "surface": "#2D2D2D",
  "text": "#FFFFFF",
  "textSecondary": "#B0B0B0",
  "error": "#FF6B6B",
  "success": "#51CF66"
}
```

### fonts.json

Specify font families and sizes:

```json
{
  "fontFamily": "Roboto",
  "sizes": {
    "small": 12,
    "medium": 16,
    "large": 20,
    "xlarge": 24,
    "title": 32
  },
  "weights": {
    "light": 300,
    "regular": 400,
    "medium": 500,
    "bold": 700
  }
}
```

### theme.json

Main theme configuration:

```json
{
  "name": "My Custom Theme",
  "version": "1.0.0",
  "author": "Your Name",
  "description": "A beautiful custom theme",
  "colorScheme": "dark",
  "cornerRadius": 12,
  "shadows": true,
  "animations": true
}
```

## Theme Assets

Place your theme assets in the `assets/` directory:

- **icons/** - App launcher icons and UI icons
- **backgrounds/** - Background images and patterns
- **ui-elements/** - Buttons, cards, and other UI components

## Best Practices

1. **Consistency** - Maintain consistent color usage throughout your theme
2. **Contrast** - Ensure text has adequate contrast against backgrounds
3. **Performance** - Optimize image sizes for faster loading
4. **Accessibility** - Use colors that are distinguishable for color-blind users
5. **Documentation** - Include a README in your theme folder

## Testing Your Theme

1. Place your theme in the `themes/` directory
2. Update `config/settings.json` to use your theme:
   ```json
   {
     "defaultTheme": "my-custom-theme"
   }
   ```
3. Test in your launcher application

## Sharing Your Theme

To share your theme with the community:

1. Create a pull request to this repository
2. Include screenshots of your theme
3. Follow the naming convention: `theme-name/`
4. Ensure all assets are optimized

## Resources

- Color palette generators: https://coolors.co
- Icon libraries: https://feathericons.com, https://materialdesignicons.com
- Design inspiration: https://dribbble.com
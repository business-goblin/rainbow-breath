# Rainbow Breath

A soothing, lazily shifting rainbow gradient background using pastel colors.

## Features

- Soft pastel rainbow colors
- Slow, perceptible gradient shifts (120s cycle)
- Dynamic gradient that changes position and scale
- Pure CSS animation, no JavaScript required

## Usage

Simply open `example.html` in your web browser to see the effect.

To use in your own project, include both `style.css` and the HTML structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rainbow Breath</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="gradient-background"></div>
</body>
</html>
```

## Files

- `example.html` - Example implementation
- `style.css` - Gradient styles and animations

## Customization

You can adjust the animation speed by changing the duration in `style.css`:

```css
animation: gradientShift 120s ease-in-out infinite;
```

Or modify the colors by editing the gradient color stops.

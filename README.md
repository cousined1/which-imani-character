# 🗡️ Which Imani Series Character Are You?

A viral personality quiz that drives traffic to Edward Brooks' fantasy book series on Amazon.

## Features

- **8 personality questions** mapping to 6 unique characters
- **Characters from 3 books**: Imani, Amara, Wendy series
- **Shareable results**: X (Twitter) and WhatsApp sharing
- **Book links**: Direct Amazon purchase links
- **Mobile-first**: Responsive design for all devices
- **Viral ready**: OG meta tags for social sharing

## Characters

| Character | Book | Emoji |
|-----------|------|-------|
| Imani | Imani: The Warrior Nun | ⚔️ |
| Sister Shade | Imani: The Warrior Nun | 🌑 |
| Archbishop Voss | Imani: The Warrior Nun | 👑 |
| Amara | Amara: The Enchantress | 🔮 |
| Lord Erebus | Amara: The Enchantress | 🌑 |
| Wendy | Wendy: The Chosen Empress | 👸 |

## Deployment

### GitHub Pages (Recommended)

```bash
cd which-imani-character
git init
git add .
git commit -m "Initial commit"
git branch -M gh-pages
git remote add origin https://github.com/cousined1/which-imani-character.git
git push -u origin gh-pages
```

Live at: `https://cousined1.github.io/which-imani-character/`

### Manual Upload

Upload `index.html` to any static host:
- Netlify (drag & drop)
- Vercel
- Any web server

## Customization

### Change Book Links

Edit the `characters` object in the JavaScript section:

```javascript
const characters = {
    imani: {
        amazon: "https://your-affiliate-link-here",
        // ...
    }
};
```

### Add More Characters

1. Add character to `characters` object
2. Add new option to each question in `questions` array
3. Update question text if needed

### Change Colors

Edit CSS variables in `<style>`:

```css
:root {
    --gold: #d4af37;
    --blood: #8b0000;
    --magic: #6b4ce6;
}
```

## Social Sharing

The quiz includes Open Graph meta tags for rich previews:

- **OG Title**: ⚔️ Which Imani Series Character Are You?
- **OG Description**: Take the quiz and discover your fantasy warrior identity!
- **OG Image**: Custom preview image (add og-image.png to repo)

## Analytics (Optional)

Add Google Analytics or any tracking script in `<head>`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
```

## License

© 2026 Edward Brooks — All Rights Reserved

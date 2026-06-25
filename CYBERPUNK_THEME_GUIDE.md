# 🌟 Cyberpunk/Neon Theme Guide

Your portfolio now features a stunning **Cyberpunk/Neon** theme with vibrant colors and futuristic effects!

## 🎨 Color Palette

### Primary Colors
- **Neon Pink**: `#ff006e` - Main accent color
- **Neon Cyan**: `#00f5ff` - Secondary accent
- **Neon Purple**: `#8b00ff` - Tertiary accent
- **Neon Yellow**: `#ffea00` - Highlight color

### Background Colors
- **Primary BG**: `#0a0e27` - Deep space blue
- **Secondary BG**: `#0f1729` - Darker blue
- **Tertiary BG**: `#1a1f3a` - Card backgrounds

## ✨ Special Effects

### 1. **Neon Glow Effects**
All interactive elements have glowing neon borders that pulse and change colors:
- Buttons glow on hover
- Social icons have individual neon colors
- Navigation links glow cyan when active
- Form inputs glow when focused

### 2. **Animated Gradient**
The main gradient flows through:
- Pink → Purple → Cyan
- Used in hero name, section titles, and buttons

### 3. **Glitch Animation**
- Hero name has subtle glitch effect
- Project and timeline titles glitch on hover
- Creates authentic cyberpunk feel

### 4. **Scanline Effect**
- Animated horizontal line moves across screen
- Simulates old CRT monitor effect
- Subtle and non-intrusive

### 5. **Rotating Border Animation**
- Stat cards have rotating neon borders
- Creates dynamic, futuristic look
- Smooth continuous animation

### 6. **Grid Background**
- Subtle cyber grid pattern on sections
- Pink and cyan grid lines
- Adds depth and texture

### 7. **Shimmer Effect**
- Project card images have light shimmer
- Creates holographic appearance
- Animated diagonal sweep

### 8. **Floating Animation**
- Hero image floats up and down
- Rotates through different neon glows
- Mesmerizing visual effect

### 9. **Neon Pulse**
- Logo pulses with pink glow
- Timeline dots pulse continuously
- Draws attention to key elements

### 10. **Custom Scrollbar**
- Gradient-colored thumb
- Neon glow on hover
- Matches overall theme

## 🎯 Interactive Elements

### Navigation
- **Logo**: Pulses with neon pink glow
- **Links**: Glow cyan on hover with underline animation
- **Theme Toggle**: Cyan border, glows on hover
- **Mobile Menu**: Smooth slide-in animation

### Buttons
- **Primary**: Pink gradient with ripple effect on click
- **Secondary**: Cyan border with glow on hover
- Both have enhanced shadow effects

### Social Links
- Each icon has unique neon color:
  - 1st: Pink
  - 2nd: Cyan
  - 3rd: Purple
  - 4th: Yellow
- Scale and glow on hover

### Cards
- **Project Cards**: Shimmer effect + border animation
- **Skill Tags**: Glow and scale on hover
- **Timeline Items**: Purple glow on hover
- **Stat Cards**: Rotating neon border

### Forms
- **Inputs**: Cyan glow on focus
- **Submit Button**: Pink gradient with ripple
- Background tints cyan when focused

## 🌓 Light Mode

The theme includes a cyberpunk-inspired light mode:
- Light blue/purple backgrounds
- Maintains neon accent colors
- Softer shadows and glows
- Toggle with moon/sun icon

## 🎨 Customization Options

### Change Primary Neon Color

In `styles.css`, find the `:root` section and modify:

```css
--neon-pink: #ff006e;  /* Change to your preferred neon color */
```

### Adjust Glow Intensity

Modify the glow variables:

```css
--glow-pink: 0 0 20px rgba(255, 0, 110, 0.6), 0 0 40px rgba(255, 0, 110, 0.4);
```

Increase the `px` values for stronger glow, decrease for subtler effect.

### Change Gradient

Update the accent gradient:

```css
--accent-gradient: linear-gradient(135deg, #ff006e 0%, #8b00ff 50%, #00f5ff 100%);
```

### Disable Specific Effects

To disable an effect, comment it out in CSS:

```css
/* Disable scanline effect */
/*
body::after {
    animation: scanline 8s linear infinite;
}
*/
```

## 🎭 Popular Cyberpunk Color Schemes

### Classic Cyberpunk (Current)
- Pink, Cyan, Purple

### Blade Runner
```css
--neon-pink: #ff0080;
--neon-cyan: #00ffff;
--neon-purple: #ff00ff;
```

### Tron
```css
--neon-pink: #00d9ff;
--neon-cyan: #00ffff;
--neon-purple: #0080ff;
```

### Synthwave
```css
--neon-pink: #ff006e;
--neon-cyan: #00f5d4;
--neon-purple: #9d4edd;
```

### Vaporwave
```css
--neon-pink: #ff71ce;
--neon-cyan: #01cdfe;
--neon-purple: #b967ff;
```

## 🚀 Performance Tips

1. **Reduce Animations**: If performance is slow, reduce animation complexity
2. **Disable Scanline**: Comment out the scanline effect for better performance
3. **Simplify Glows**: Reduce glow shadow layers from 2 to 1
4. **Optimize Images**: Compress project images for faster loading

## 📱 Mobile Experience

The cyberpunk theme is fully responsive:
- Neon effects scale appropriately
- Touch-friendly interactive elements
- Optimized animations for mobile devices
- Reduced complexity on smaller screens

## 🎨 Design Philosophy

This theme embodies:
- **Futuristic**: Advanced, tech-forward aesthetic
- **Vibrant**: Eye-catching neon colors
- **Dynamic**: Constant subtle motion
- **Immersive**: Multiple layers of effects
- **Professional**: Balanced, not overwhelming

## 💡 Tips for Best Results

1. **Use Dark Backgrounds**: Neon colors pop best on dark backgrounds
2. **High Contrast**: Ensure text remains readable
3. **Subtle Motion**: Animations should enhance, not distract
4. **Consistent Palette**: Stick to the 3-4 main neon colors
5. **Test in Light Mode**: Ensure both themes work well

## 🔧 Troubleshooting

### Colors Look Washed Out
- Check monitor brightness and contrast
- Ensure browser supports CSS filters
- Try increasing glow intensity

### Animations Stuttering
- Close other browser tabs
- Disable some effects
- Check GPU acceleration is enabled

### Text Hard to Read
- Increase text contrast
- Reduce background pattern opacity
- Adjust glow intensity on text

## 🌟 Inspiration

This theme draws inspiration from:
- Cyberpunk 2077
- Blade Runner
- Tron
- Synthwave aesthetic
- 80s neon culture
- Futuristic UI designs

---

**Enjoy your cyberpunk portfolio! 🚀✨**

*"The future is neon."*
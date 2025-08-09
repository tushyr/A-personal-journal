# For You - Personal Memory & Weather App

A beautiful, interactive web application that combines weather information, personal letters, message bottles, and memory lane features with stunning visual effects.

## Features

- 🌤️ **Live Weather Integration** - Click the animated weather icon to get real-time weather for your location
- 💌 **Personal Letters** - Write and save personal letters with timestamps
- 🍾 **Message in a Bottle** - Create time-locked messages for future dates
- 🌟 **Interactive Constellations** - Draw your own star patterns
- 🎵 **Background Music** - Optional ambient music player
- 🌙 **Goodnight Mode** - Special overlay for evening use
- 📸 **Memory Lane** - Slideshow of personal photos and messages

## Weather Functionality

The weather icon is now a beautiful animated Lottie animation that replaces the original mailbox:

- **Click the weather animation** to open the letter modal (same functionality as before)
- **Visual upgrade** - Animated weather icon instead of static mailbox
- **Same size** as the bottle icon next to it for consistency
- **Weather information** displays automatically in the bottom status area
- **Background effects** change based on current weather conditions
- **Weather sounds** play automatically based on conditions

## Adding Personal Pictures

### Option 1: Using Online Images (Recommended)
1. Upload your images to a hosting service:
   - **Imgur**: https://imgur.com (free, anonymous)
   - **Google Photos**: Get shareable links
   - **Dropbox/OneDrive**: Use public sharing links
   - **GitHub**: Upload to a repository and use raw URLs

2. Edit `config.js` file:
   ```javascript
   memories: {
     images: [
       "https://your-image-url-1.jpg",
       "https://your-image-url-2.jpg",
       "https://your-image-url-3.jpg",
       // Add more URLs here
     ],
   ```

### Option 2: Local Images
1. Create a folder: `resources/images/`
2. Add your images (jpg, png, gif supported)
3. Update `config.js`:
   ```javascript
   memories: {
     images: [
       "resources/images/photo1.jpg",
       "resources/images/photo2.png",
       "resources/images/photo3.gif",
       // Add more local paths
     ],
   ```

### Image Guidelines
- **Format**: JPG, PNG, or GIF
- **Size**: 400x300px recommended for best display
- **File size**: Keep under 2MB for faster loading
- **Names**: Use simple names without spaces (use underscores or hyphens)

## Customization Guide

### Personal Messages
Edit the messages array in `config.js`:
```javascript
memories: {
  messages: [
    "Your custom message here",
    "Another personal message",
    // Add more messages
  ],
}
```

### Weather Settings
```javascript
weather: {
  apiKey: "your-openweather-api-key", // Get from openweathermap.org
  city: "Your-City", // Default city if location access denied
  updateInterval: 300000, // How often to refresh (5 minutes)
}
```

### Timing and Dates
```javascript
timer: {
  startDate: "2024-01-01T00:00:00", // Your meaningful date
}
```

### App Title
```javascript
personalization: {
  title: "For Your Name <3", // Change the main title
}
```

## Future Development Objectives

### Phase 1: Enhanced Personalization
- [ ] User profile system with avatar upload
- [ ] Custom color themes and background options
- [ ] Personalized greeting messages based on time of day
- [ ] Integration with calendar events and reminders

### Phase 2: Advanced Weather Features
- [ ] Weather forecast (7-day outlook)
- [ ] Weather-based activity suggestions
- [ ] Multiple location monitoring
- [ ] Weather history and patterns
- [ ] Custom weather alerts and notifications

### Phase 3: Social Features
- [ ] Share letters/bottles with others (encrypted)
- [ ] Collaborative constellation drawing
- [ ] Group memory lanes for families/couples
- [ ] Anniversary and milestone tracking

### Phase 4: Mobile App
- [ ] Progressive Web App (PWA) features
- [ ] Offline functionality
- [ ] Push notifications for bottle unlocks
- [ ] Mobile-specific gestures and interactions

### Phase 5: AI Integration
- [ ] AI-powered memory suggestions
- [ ] Automatic photo categorization and tagging
- [ ] Smart weather insights and recommendations
- [ ] Natural language processing for letters

### Phase 6: Data & Analytics
- [ ] Memory statistics and insights
- [ ] Weather pattern correlations with moods
- [ ] Export/import functionality
- [ ] Data backup and sync across devices

## Technical Stack

- **Frontend**: HTML5, CSS3, Tailwind CSS, JavaScript
- **Weather API**: OpenWeatherMap
- **Animations**: Lottie/DotLottie
- **Storage**: Local Storage (browser-based)
- **Audio**: HTML5 Audio API

## Setup Instructions

1. **Get Weather API Key**:
   - Visit https://openweathermap.org/api
   - Sign up for a free account
   - Get your API key
   - Replace the key in `config.js`

2. **Add Your Content**:
   - Replace placeholder images with your photos
   - Update personal messages
   - Set your meaningful dates
   - Customize the app title

3. **Test Locally**:
   - Open `index.html` in a web browser
   - Click the weather animation to open the letter modal
   - Weather info displays automatically in the bottom status area
   - Test all modals and functionality

## File Structure

```
├── index.html          # Main HTML structure
├── script.js           # Application logic
├── styles.css          # Custom styles
├── config.js           # Configuration settings
├── README.md           # This file
└── resources/
    ├── icons/          # UI icons (SVG format)
    ├── sounds/         # Weather and ambient sounds
    ├── clouds/         # Cloud textures for animations
    └── images/         # Your personal photos (add here)
```

## Troubleshooting

### Weather Not Working
- Check if API key is valid in `config.js`
- Ensure internet connection is active
- Check browser console for error messages

### Images Not Loading
- Verify image URLs are accessible
- Check file paths for local images
- Ensure images are in correct format (jpg, png, gif)

### Sounds Not Playing
- Check if audio files exist in `resources/sounds/`
- Verify browser allows audio autoplay
- Check volume settings in `config.js`

## Browser Compatibility

- **Recommended**: Chrome 90+, Firefox 88+, Safari 14+
- **Mobile**: iOS Safari 14+, Chrome Mobile 90+
- **Required Features**: ES6, Fetch API, Geolocation API

## License

Personal use only. Customize and enjoy!

---

*Made with ❤️ for creating beautiful digital memories*
# Qur'an Companion App

A web-based Qur'an reading companion that helps Muslims build consistent reading habits through gamification and community features.

## Features

- **Gamification Engine**: Hasanat counter, daily goals, streaks
- **Reading Modes**: Normal reading and Focus Mode
- **Social Feed**: Daily Deen Feed with milestones and reflections
- **Dhikr Counter**: Track daily dhikr
- **Prayer Times**: Location-based prayer schedule
- **Progress Tracking**: Analytics and insights

## Getting Started

1. Open `index.html` in a modern web browser
2. Or serve the files using a local web server

### Using Python (if installed)
```bash
python -m http.server 8000
```
Then open http://localhost:8000

### Using Node.js (if installed)
```bash
npx http-server
```

## File Structure

```
/
├── index.html          # Main HTML file
├── css/
│   ├── global.css      # Global styles
│   ├── screens.css     # Screen-specific styles
│   └── responsive.css  # Responsive design
├── js/
│   ├── app.js          # Main application logic
│   └── api.js          # API functions and mock data
└── README.md           # This file
```

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Mock API for data

## Features Implemented

### Core Features
- Onboarding quiz
- Home dashboard with progress rings
- Quran reader with Arabic text
- Focus Mode with timer and hasanat tracking
- Daily Deen Feed
- Dhikr counter
- Prayer times display
- Progress analytics

### Technical Features
- Single-page application architecture
- Responsive design
- Local storage for state management
- Mock API with realistic data

## Future Enhancements

- Real API integration
- User authentication
- Offline reading
- Audio recitation
- Group features
- Push notifications

## Contributing

This is a basic implementation. Feel free to enhance with additional features from the PRD.
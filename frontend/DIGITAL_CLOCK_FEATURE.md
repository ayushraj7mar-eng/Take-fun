# Digital Clock with Timezone Feature

A beautiful, interactive digital clock that displays current time across multiple time zones in real-time.

## Features

✨ **Real-time Clock Display**
- Digital clocks for multiple timezones
- Updates every second
- Displays in HH:MM:SS format

🌍 **Multiple Time Zones**
- Pre-configured 12 popular timezones
- Easy checkbox selection
- Custom timezone support

🎨 **Modern UI**
- Gradient backgrounds
- Smooth animations
- Responsive design
- Dark theme with purple accents

🔧 **Interactive Controls**
- Select/deselect individual timezones
- "Select All" and "Clear All" buttons
- Real-time filtering

## Supported Time Zones

- UTC (Universal Coordinated Time)
- America/New_York (EST)
- America/Chicago (CST)
- America/Denver (MST)
- America/Los_Angeles (PST)
- Europe/London (GMT)
- Europe/Paris (CET)
- Asia/Kolkata (IST)
- Asia/Tokyo (JST)
- Australia/Sydney (AEST)
- Asia/Singapore (SGT)
- Asia/Hong_Kong (HKT)

## Usage

```jsx
import DigitalClock from './components/DigitalClock';

function App() {
  return <DigitalClock />;
}
```

## Components

### DigitalClock
Main component that displays multiple timezone clocks with selection interface.

### ClockAnalog
Analog clock component that can be integrated for visual appeal.

### TimeZoneCard
Individual timezone card showing time and date information.

## Installation

1. Navigate to frontend folder
2. Install dependencies: `npm install`
3. Run: `npm start`
4. Visit: `http://localhost:3000/clock`

## How It Works

- Uses JavaScript's `Intl.DateTimeFormat` API for accurate timezone conversion
- Updates every second using `setInterval`
- Automatically cleans up intervals on component unmount
- Handles invalid timezone gracefully

## Future Enhancements

- Add analog clock display
- Save favorite timezones
- 12/24 hour format toggle
- Timezone search functionality
- Add alarms for specific times
- Weather integration for each timezone

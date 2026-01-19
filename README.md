# Gemini API Tracker

A lightweight web-based tool to check and validate Google Gemini API models and their availability.

## Features

- **API Key Validation**: Validates the format of your Gemini API key
- **Model Discovery**: Fetches and lists all available Gemini models
- **Live Testing**: Tests each model's `generateContent` method in real-time
- **Status Indicators**: Clear visual feedback for each model's status:
  - ✅ Working
  - ⚠️ Quota exceeded
  - ❌ Error
  - ⏭ Not supported
- **Simple Interface**: Clean, single-page application with no dependencies

## Usage

1. Open `index.html` in your web browser
2. Enter your Gemini API key (format: `AIzaSy...`)
3. Click "Check Models" to test all available models
4. View the results in the output panel

## API Key Format

The tool expects a valid Gemini API key in the format:
```
AIzaSy[A-Za-z0-9_-]{20,}
```

## How It Works

1. **Validation**: Checks if the API key format is valid
2. **Discovery**: Fetches all available models from the Gemini API endpoint
3. **Testing**: For each model that supports `generateContent`, sends a test request
4. **Reporting**: Displays the results with status indicators

## Technical Details

- Pure HTML/CSS/JavaScript - no frameworks required
- Uses the Google Generative Language API v1
- Tests models with a simple "ping" message
- Handles various error states including quota limits and network errors

## Requirements

- Modern web browser with JavaScript enabled
- Valid Google Gemini API key
- Internet connection

## Getting Your API Key

To use this tool, you need a Gemini API key from Google AI Studio:
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Copy and paste it into the tool

## Privacy

This tool runs entirely in your browser. Your API key is not stored or transmitted to any third-party servers - it is only used to make direct requests to Google's Gemini API.

## License

Free to use and modify.

## Author

Created by Aniket

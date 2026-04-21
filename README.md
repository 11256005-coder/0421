# Image Picker App

A simple React Native application that allows users to select images from their device's photo library using the ImagePicker functionality.

## Features

- **Image Component**: Displays the selected image with a placeholder when no image is selected
- **Image Picker Button**: Opens the native image picker to select photos from the device
- **Image URI Management**: Automatically updates the Image component with the selected image's URI

## Project Structure

```
├── App.js                 # Main application component with Image and Button
├── index.js              # App entry point
├── app.json              # App configuration
├── babel.config.js       # Babel configuration
├── package.json          # Project dependencies
└── README.md             # Project documentation
```

## Installation

1. Install dependencies:
```bash
npm install
```

2. For iOS:
```bash
npm run ios
```

3. For Android:
```bash
npm run android
```

## Component Details

### App.js
- **useState Hook**: Manages the `imageUri` state to store the selected image's URI
- **handleSelectImage Function**: Opens the native image picker and sets the selected image URI
- **Image Component**: Displays the selected image or a placeholder
- **Select Image Button**: TouchableOpacity button that triggers the image picker

## Usage

1. Press the "Select Image" button
2. Choose an image from your device's photo library
3. The selected image will be displayed on the screen

## Dependencies

- **react-native-image-picker**: Provides native image picker functionality
  - For iOS: Requires camera roll permissions
  - For Android: Requires READ_EXTERNAL_STORAGE permission

## Permissions

### iOS
Add to `Info.plist`:
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>We need access to your photo library to select images</string>
```

### Android
Add to `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

## License

MIT

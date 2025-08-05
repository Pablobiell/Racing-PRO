# Race Bib Generator

## Overview

The Race Bib Generator is a client-side web application that allows users to create professional race bibs from participant data. The application follows a step-by-step workflow where users upload a CSV file with participant information, upload a template image, preview the generated bibs, and export them as a PDF document.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

The application is built as a pure client-side solution using vanilla JavaScript with a modular architecture. It leverages several third-party libraries for specific functionality while maintaining a clean separation of concerns through dedicated modules.

### Frontend Architecture
- **Single Page Application (SPA)**: Uses vanilla HTML, CSS, and JavaScript without frameworks
- **Modular JavaScript**: Organized into separate modules for different concerns (CSV processing, image generation, PDF export)
- **Step-based UI**: Progressive workflow with visual step indicators
- **Responsive Design**: Mobile-friendly interface using CSS Grid and Flexbox

### Client-Side Processing
- **No Backend Required**: All processing happens in the browser using File API and Canvas API
- **Real-time Preview**: Immediate feedback and preview generation
- **Local File Handling**: Secure processing without server uploads

## Key Components

### 1. Application Controller (`js/app.js`)
- **Purpose**: Orchestrates the entire application flow and manages state
- **Responsibilities**: Step navigation, event coordination, data flow management
- **Pattern**: Main controller that coordinates between specialized modules

### 2. CSV Processor (`js/csv-processor.js`)
- **Purpose**: Handles CSV file validation and parsing
- **Key Features**: 
  - Column name flexibility (supports alternative column names)
  - Data validation and error reporting
  - UTF-8 encoding support
- **Technology**: Uses Papa Parse library for robust CSV parsing

### 3. Image Generator (`js/image-generator.js`)
- **Purpose**: Creates bib images by overlaying text on template images
- **Key Features**:
  - Canvas-based image processing
  - Template analysis for optimal text placement
  - Configurable text styling
- **Technology**: HTML5 Canvas API for image manipulation

### 4. PDF Exporter (`js/pdf-exporter.js`)
- **Purpose**: Exports generated bibs to PDF format
- **Key Features**:
  - Multiple page formats (A4, Letter, Legal)
  - Configurable layout options
  - Progress tracking for large exports
- **Technology**: jsPDF library for PDF generation

## Data Flow

1. **CSV Upload**: User uploads participant data (CSV) → CSV Processor validates and parses → Data stored in app state
2. **Template Upload**: User uploads template image → Image loaded and validated → Template stored in app state
3. **Bib Generation**: For each participant → Image Generator overlays text on template → Generated bibs stored
4. **PDF Export**: Generated bibs → PDF Exporter arranges in pages → PDF downloaded to user

## External Dependencies

### Core Libraries
- **Papa Parse**: CSV parsing and validation
- **jsPDF**: PDF generation and export
- **Font Awesome**: Icon library for UI elements
- **Google Fonts (Inter)**: Typography

### Browser APIs
- **File API**: For handling uploaded files
- **Canvas API**: For image processing and text overlay
- **Blob API**: For PDF download functionality

## Deployment Strategy

### Static Hosting
- **Architecture**: Pure client-side application suitable for static hosting
- **No Server Requirements**: Can be hosted on CDN, GitHub Pages, or any static file server
- **Security**: No sensitive data handling since all processing is client-side

### File Structure
```
/
├── index.html          # Main application page
├── styles/
│   └── main.css       # Application styles
└── js/
    ├── app.js         # Main application controller
    ├── csv-processor.js    # CSV handling module
    ├── image-generator.js  # Image processing module
    └── pdf-exporter.js     # PDF export module
```

### Performance Considerations
- **Client-Side Processing**: All heavy lifting done in browser (may be limited by device capabilities)
- **Memory Management**: Large datasets or high-resolution templates may impact performance
- **Progressive Loading**: Step-based approach prevents overwhelming the browser

### Browser Compatibility
- **Modern Browser Required**: Depends on Canvas API, File API, and ES6+ features
- **No IE Support**: Uses modern JavaScript features and APIs
- **Mobile Responsive**: Touch-friendly interface for mobile devices
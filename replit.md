# Government Service Portal

## Overview

A client-side Government Service Portal built as part of the Digital India Initiative. This progressive web application provides Indian citizens with access to government schemes, complaint filing, bill payments, document management, health services, and digital ID card generation. The application is built entirely with vanilla JavaScript, HTML, and CSS, using browser localStorage for data persistence with optional Google Sheets sync for data backup. It features multilingual support for 8 Indian languages and voice assistance capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Single Page Application (SPA) Pattern**
- Pure vanilla JavaScript implementation without frameworks
- Screen-based navigation using CSS class toggling via `showScreen()` function
- Active screen controlled through `.active` class manipulation
- Mobile-first responsive design constrained to 480px maximum width
- Modular JavaScript file structure organized by feature (health-services.js, digital-id-card.js, voice.js, etc.)

**State Management**
- Global state variables: `currentUser` and `currentOfficial` for session management
- All user data persisted in browser localStorage (no backend database)
- Key-value storage pattern: `users_${phoneNumber}`, `digitalID_${phoneNumber}`, `schemeApplications`, etc.
- Optional sync to Google Sheets via Web App API for data backup

**Authentication System**
- Dual authentication flows: Citizens and Government Officials
- Phone number-based user identification (10-digit validation)
- Password-based authentication stored in localStorage
- Aadhaar number collection during registration for state detection
- State detection logic: First digit of Aadhaar maps to user's state (supports 8 states: Delhi, Maharashtra, Karnataka, Tamil Nadu, Gujarat, West Bengal, Rajasthan, Uttar Pradesh)

### Core Features & Services

**Citizen Services**
1. **Government Schemes**: Browse and apply for state-specific schemes filtered by user's state
2. **Complaints**: File and track civic complaints
3. **Children Services**: Register children and access child-related services
4. **Bill Payments**: Pay and track utility bills
5. **Document Management**: Upload and manage personal documents
6. **Digital ID Card**: Generate QR code-enabled digital identity cards
7. **Health Services**: 
   - Blood Donation Registration: Citizens can register as blood donors with blood group, availability, location
   - Organ Donation Registration: Citizens can pledge organs with consent and medical details
   - Blood Request: Submit urgent blood requests with hospital details and urgency level
   - Organ Request: Request organ transplants with patient details and medical information
   - All health data synced to Google Sheets for centralized medical records management
   - Officials can accept/reject health requests with bidirectional sync

**Government Official Dashboard**
- Multi-tab interface for managing all citizen data
- Tabs: Users, Schemes, Complaints, Children, Documents, Bills, Activity Logs, Health Data
- Real-time data updates via storage event listeners
- Cross-tab synchronization for multi-window admin access

### Accessibility Features

**Multilingual Support**
- 8 Indian languages: English, Hindi, Telugu, Tamil, Kannada, Malayalam, Bengali, Gujarati
- Translation system via `translations.js` object with language-specific keys
- Dynamic language switching persisted in localStorage
- Language-aware voice synthesis (`voiceLang` mapping per language)

**Voice Assistance System**
- Text-to-Speech (TTS) using Web Speech API (`speechSynthesis`)
- Speech-to-Text (STT) using Web Speech Recognition API
- Continuous listening mode for hands-free navigation
- Voice commands for dashboard navigation
- Language-specific voice support synchronized with UI language

### Data Architecture

**Client-Side Storage (localStorage)**
- User accounts: `users_${phoneNumber}` → User object with profile, family members
- Officials: `officials_${phone}` → Official credentials
- Scheme applications: `schemeApplications` → Array of all applications
- Complaints: `complaints` → Array of all complaints
- Bill payments: `billPayments` → Array of payment records
- Children data: `childrenData` → Array of child records
- Documents: `documents` → Array of document metadata
- Health data:
  - `bloodDonors` → Array of blood donor registrations
  - `organDonors` → Array of organ donor pledges
  - `bloodRequests` → Array of blood donation requests
  - `organRequests` → Array of organ transplant requests
- Digital IDs: `digitalID_${phoneNumber}` → ID card data with QR code
- Settings: `language`, `voiceSettings`, `googleSheetsWebAppUrl`

**Data Sync Pattern**
- Primary storage: Browser localStorage (all operations synchronous)
- Secondary backup: Google Sheets via Apps Script Web App
- No-CORS fetch requests for one-way data sync
- Async sync functions with success/failure logging
- Configuration: `GOOGLE_SHEETS_CONFIG` with enable/disable flag

## External Dependencies

### Third-Party Libraries

1. **QRCode.js** (v1.0.0 from CDN)
   - Purpose: Generate QR codes for digital ID cards
   - URL: `https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js`

2. **html2canvas** (v1.4.1 from CDN)
   - Purpose: Convert digital ID cards to downloadable images
   - URL: `https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js`

### Browser APIs

1. **localStorage API**
   - Core data persistence mechanism
   - Stores all user data, applications, and settings
   - No size limits enforced (browser-dependent, typically 5-10MB)

2. **Web Speech API**
   - `speechSynthesis` for text-to-speech
   - `SpeechRecognition` for voice input
   - Language-specific synthesis voices

3. **Storage Event API**
   - Cross-tab synchronization for official dashboard
   - Real-time updates when data changes in other tabs

### Google Apps Script Integration

**Optional Backend Sync**
- Google Sheets used as external database/backup
- Apps Script deployed as Web App with POST endpoint
- Data types synced: Users, Schemes, Complaints, Bills, Children, Documents, Blood Donors, Organ Donors, Blood Requests, Organ Requests
- Configuration stored in localStorage: `googleSheetsWebAppUrl`
- Sync pattern: Fire-and-forget with no-cors mode
- Sheet names defined in `SHEET_NAMES` constant:
  - `BloodDonors`: Blood donor registrations with availability and location
  - `OrganDonors`: Organ donor pledges with consent and medical details
  - `BloodRequests`: Blood donation requests with urgency and hospital info
  - `OrganRequests`: Organ transplant requests with patient details
- Bidirectional sync: Form submissions sync to Sheets, status updates (accept/reject) sync back
- Error handling: Falls back to localStorage-only mode if Google Sheets sync fails
- Health Services Integration (October 2025):
  - Added 6 sync functions in `sheets-sync.js`:
    - `syncBloodDonorToGoogleSheets(donorData)`: Syncs blood donor registrations
    - `syncOrganDonorToGoogleSheets(donorData)`: Syncs organ donor pledges
    - `syncBloodRequestToGoogleSheets(requestData)`: Syncs blood requests
    - `syncOrganRequestToGoogleSheets(requestData)`: Syncs organ requests
    - `updateBloodRequestStatusInGoogleSheets(requestId, newStatus)`: Updates blood request status
    - `updateOrganRequestStatusInGoogleSheets(requestId, newStatus)`: Updates organ request status
  - All health forms in `health-services.js` call sync functions after localStorage write
  - Official accept/reject actions trigger status update sync to both localStorage and Sheets

**Setup Requirements**
- Deploy provided `google-apps-script.js` code as Web App
- Set execution as "Me" and access to "Anyone"
- Copy Web App URL to frontend configuration
- Enable sync via `setGoogleSheetsUrl()` function

### Design System

**Color Coding by Service Type**
- Purple gradient: Government Schemes
- Pink: Complaints
- Blue: Children Services
- Green: Bill Payments
- Orange: Documents
- Red: Health Services
- Teal: Digital ID Card

**Responsive Design**
- Mobile-first with 480px container
- Gradient header: Linear gradient from #667eea to #764ba2
- System fonts: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto
- CSS custom properties for clamp-based responsive typography
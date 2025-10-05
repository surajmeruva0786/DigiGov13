# Health Services Module - Google Sheets Sync Setup

## Overview

The Health Services module now includes automatic synchronization with Google Sheets for centralized health records management. This feature provides a backup of all blood/organ donation registrations and requests.

## Features

### For Citizens
- **Blood Donation Registration**: Register as a blood donor with your blood group, availability, and location
- **Organ Donation Registration**: Pledge organs with medical details and consent
- **Blood Request**: Submit urgent blood donation requests with hospital and urgency information
- **Organ Request**: Request organ transplants with patient details

### For Officials
- View all health data in the Admin Dashboard under the "Health Data" tab
- Accept or reject blood/organ requests
- Track all donor registrations and requests in real-time
- All status changes automatically sync to Google Sheets

## Google Sheets Integration Setup

### Step 1: Deploy Google Apps Script

1. Open [Google Apps Script](https://script.google.com/)
2. Create a new project
3. Copy the entire contents of `google-apps-script.js` from this repository
4. Paste it into the script editor
5. Click **Deploy** → **New deployment**
6. Select type: **Web app**
7. Configure:
   - Execute as: **Me**
   - Who has access: **Anyone**
8. Click **Deploy**
9. Copy the **Web App URL** (you'll need this in the next step)

### Step 2: Configure the Application

1. Open the Government Service Portal in your browser
2. Log in as a Government Official
3. Go to the **Admin Dashboard**
4. Click the **Configure Google Sheets** button
5. Paste the Web App URL from Step 1
6. Click OK

That's it! The application will now automatically sync all health service data to Google Sheets.

## Data Synchronized

The following data types are automatically backed up to Google Sheets:

1. **BloodDonors Sheet**: All blood donor registrations
   - Donor ID, User ID, Name, Blood Group, Age, Contact, Location, Availability, Medical History, Status

2. **OrganDonors Sheet**: All organ donor pledges
   - Donor ID, User ID, Name, Organ Type, Age, Contact, Location, Medical Details, Consent, Status

3. **BloodRequests Sheet**: All blood donation requests
   - Request ID, User ID, Patient Name, Blood Group, Units Required, Urgency, Hospital, Contact, Status

4. **OrganRequests Sheet**: All organ transplant requests
   - Request ID, User ID, Patient Name, Organ Type, Patient Age, Urgency, Hospital, Contact, Status

## How Sync Works

### Data Flow
1. **User submits form** → Data saved to browser's localStorage
2. **Automatic sync** → Data sent to Google Sheets in the background
3. **Graceful fallback** → If sync fails, data remains safe in localStorage

### Bidirectional Sync
- **Form submissions**: Automatically sync from browser to Google Sheets
- **Status updates**: When officials accept/reject requests, status updates sync to both localStorage and Google Sheets

### Error Handling
- If Google Sheets is unreachable, the app continues to work using localStorage only
- No data is lost - all operations write to localStorage first
- Sync errors are logged to the browser console for debugging

## Disabling Google Sheets Sync

If you want to disable Google Sheets sync:

1. Go to the Admin Dashboard
2. Click **Configure Google Sheets**
3. Clear the URL field and click OK

The application will continue to work normally using only localStorage.

## Privacy & Security

- All data is stored locally in the browser's localStorage by default
- Google Sheets sync is optional and can be disabled at any time
- Only government officials can configure the Google Sheets integration
- The Web App URL should be kept confidential
- No sensitive data is logged or exposed in console messages

## Troubleshooting

### Sync not working?
1. Check browser console for error messages
2. Verify the Web App URL is correct
3. Make sure the Google Apps Script deployment is set to "Anyone can access"
4. Check that you have an active internet connection

### How to verify sync is working?
1. Submit a test health service request
2. Check the browser console - you should see: "Blood/Organ donor/request synced to Google Sheets"
3. Open your Google Sheets to verify the data appears

### Data not appearing in Google Sheets?
1. Wait a few seconds - sync is asynchronous
2. Refresh your Google Sheets
3. Check the console for error messages
4. Verify your Google Apps Script deployment is active

## October 2025 Update

This Google Sheets integration was added in October 2025 and includes:
- 6 new sync functions for complete health services coverage
- Bidirectional sync for status updates
- Graceful error handling with localStorage fallback
- Comprehensive logging for debugging

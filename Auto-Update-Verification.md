# Automatic Update Verification System

## Overview
This VBA project includes an integrated update verification system designed to ensure users are running the latest official version of the tool. The system operates seamlessly in the background, checking for new releases against the official repository while respecting user connectivity constraints.

## ✨ Key Features

### 1. Automated Daily Checks
- **Frequency:** The system performs an update check only **once per day** to optimize performance and network usage.
- **Persistence:** Check results and timestamps are stored into the user computer. This ensures the application remembers the last check status even after Microsoft Word is closed and reopened.
- **Logic:** The tool compares his version against the "latest" tag retrieved from the github repository.

### 2. User Interface Integration
The update status is visible in two distinct locations:

- The "About" Window
    
    When opening the **About** dialog, the system displays the current status using one of the following messages:
    - **"You are already up to date."** (Current version matches the latest release)
    - **"A new version is available : [Version Number]."** (Newer version detected)
    - **"Connection error."** (Network unreachable during check)
    - **"Data extraction error."** (Failed to parse version data from the source)
    - **"Unverified because of your preferences."** (Check disabled by user

    **Actions available in the About window:**
    - **Release informations Button:** Opens the direct link to the latest official release tag.
    - **Manual Check Button:** Forces an immediate verification, ignoring the 24-hour cooldown timer.

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/Setup/AboutForm.png" alt="Alt Text" style="width:80%; height:auto;">

- The Word Ribbon
    - A dedicated button appears on the Word ribbon **only** when a new version is detected.
    - Clicking this button immediately opens the latest official release tag, providing a quick path to update without navigating menus.
<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/Setup/ToolkitRibbon.png" alt="Alt Text" style="width:80%; height:auto;">

### 3. Offline Mode & Privacy Preferences
Recognizing that some users operate in secure or isolated environments, the system includes a **Non-Notification Mode**.
- **Purpose:** Prevents network errors and pop-up interruptions for users working outside corporate networks or without internet access.
- **Behavior:** When enabled, the system skips the update check entirely. The "About" window will display *"Unverified because of your preferences,"* and no ribbon button will appear.
- **Control:** Users can toggle this preference to suit their working environment.

## 🔧 Technical Logic Flow
1. **Startup:** On initialization, the tool reads the data into the user computer to check the timestamp of the last verification.
2. **Condition Check:**
   - If the user has disabled notifications → Skip check.
   - If the last check was < 24 hours ago → Skip check (unless "Manual Check" is triggered).
   - If > 24 hours or manual trigger → Proceed to fetch data.
3. **Verification:**
   - Fetch the "latest" release tag from the repository.
   - Compare fetched tag vs. local tool.
4. **UI Update:**
   - Update data into the user compouter with the new timestamp and result.
   - Display the appropriate message in the "About" window.
   - Show/Hide the Ribbon button based on the result.
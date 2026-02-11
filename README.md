# Diabetes Care Dashboard (DiaCare)

A single-page web app designed for people living with diabetes. It gives you a clear overview of:

- **Dashboard**: current glucose, medication adherence, activity minutes, average daily carbs, a simple glucose chart, quick reading, and quick insights.
- **Glucose log**: glucose trend over 7 days and recent readings.
- **Medication**: adherence rate (demo), upcoming doses, schedule, and a way to add medicines with time scheduling. Track which medicines are pending and mark them as taken.
- **Meals**: daily carbs, meals logged, total calories (breakfast, lunch, dinner, snacks), food spike & correction table, and a special **Cheat Day / Festival** section with safe portion sizes and correction plans for sweets and cheat foods.
- **Activity**: weekly minutes, calories burned, active days, and recent activities.
- **Goals & targets**: glucose range, weekly activity, daily carbs, weight goals, and weekly overview.
- **Reports**: generate a text report for a chosen number of days and download it via the browser’s “Save as PDF”.
- **Settings**: comprehensive profile management including personal information, health metrics, lifestyle factors, and app preferences.
- **Theme**: toggle between **light** and **dark** mode.

> All data is local, in-memory demo data only. There is no real login, cloud sync, or medical accuracy. It is **not** a medical device.

## Getting started

You only need a browser to use this project.

### Option 1 – Complete user flow (Recommended)

1. Open the folder where these files live.
2. Double‑click `landing.html` to see the beautiful landing page.
3. Click "Get Started" to proceed to the onboarding page.
4. Fill in your profile details (name, DOB, health metrics, diabetes info, etc.).
5. Click "Complete Setup" to save your profile and enter the dashboard.
6. Your profile information will be displayed in the header and can be edited anytime in Settings.

### Option 2 – Direct onboarding

1. Open the folder where these files live.
2. Double‑click `onboarding.html` to go directly to the profile setup.
3. Complete the form and enter the dashboard.

### Option 3 – Skip to dashboard

1. Open the folder where these files live.
2. Double‑click `index.html` to open the dashboard directly in your browser.
3. You can set up your profile later from the Settings section.

### Option 3 – Run a simple static server (optional)

If you have Node.js installed and want a local server:

```bash
cd path/to/project
npm start
```

This uses `npx serve .` to serve the current folder; then open the printed URL in your browser.

## Notes

- This is a **front‑end only** demo. Nothing is stored after refresh.
- The **“Download as PDF”** button opens a printable view; choose “Save as PDF” in your browser’s print dialog.
- You can change between **light** and **dark** theme from the toggle at the bottom of the sidebar; the current theme is also shown in the `Settings` section.


## New Features

### Onboarding Flow
The application now includes a complete onboarding experience:
- **Beautiful onboarding page** with gradient design and progress tracking
- **Comprehensive profile setup** with all fields from Settings page:
  - Personal Information: Full name, date of birth, email, phone number
  - Emergency Contact: Dedicated emergency contact field
  - Diabetes Information: Type, year diagnosed, primary doctor
  - Health Metrics: Height and weight
  - Lifestyle Factors: Alcohol, smoking, stress level
- **Automatic age calculation** from date of birth
- **Progress bar** showing form completion percentage
- **Profile synchronization** between onboarding and Settings pages
- **Persistent storage** using localStorage - your profile data is saved
- **Seamless flow**: Landing page → Onboarding → Dashboard
- **Edit anytime**: Update your profile from the Settings section

### Cheat Day / Festival Section
The Meals section now includes a special **Cheat Day / Festival** card that helps you enjoy special occasions safely:
- Select from 10 common sweets and cheat foods (Rasgulla, Gulab Jamun, Kaju Katli, Laddu, Ice Cream, Pizza, Burger, Samosa, Biryani, Cold drink)
- View safe portion sizes for each item
- See predicted glucose spike levels
- Get walking plans to neutralize the spike
- Learn the best time to consume each item
- Receive water intake recommendations
- Get extra tips for safer consumption

### Travel Situation Section
A new **Travel Situation** section helps you manage diabetes while traveling:
- Select from 8 common travel scenarios (long bus/train rides, flights, meal delays, car travel, time zone changes, etc.)
- View risk assessment for each situation
- Get specific action plans tailored to the travel context
- Receive water intake and movement recommendations
- Learn extra instructions for safer travel
- Handle emergency situations like high glucose during travel

### Enhanced Medication Management
The Medication section now includes:
- **Time scheduling**: Add specific times when medicines should be taken (supports multiple times per day)
- **Clock/Time picker**: Use interactive time pickers to easily select medication times instead of typing
- **Quick add buttons**: Add multiple times using up to 3 time pickers with one-click add buttons
- **Pending doses tracker**: See at a glance which medicines are yet to be taken today
- **Interactive checklist**: Mark medicines as taken with checkboxes
- **Visual feedback**: Completed doses are shown with strikethrough styling
- **Smart sorting**: Doses are automatically sorted by time for easy tracking

### Comprehensive Profile Management
The Settings section now includes a detailed profile form with:
- **Personal Information**: Full name, date of birth with automatic age calculation, email, phone number
- **Emergency Contact**: Dedicated field for emergency contact number
- **Diabetes Information**: Type of diabetes, year diagnosed, primary doctor
- **Health Metrics**: Height (cm) and weight (kg) tracking
- **Lifestyle Factors**: Alcohol consumption (Yes/No), smoking status (Yes/No), stress level (Low/Medium/High)
- **Automatic Age Calculation**: Age is automatically calculated and updated when date of birth is entered
- **Profile Updates**: Changes reflect in the top-right profile chip with initials and diabetes type

### Multi-Language Support
The app now supports 16 languages:
- **English** (Default)
- **Español** (Spanish)
- **हिन्दी** (Hindi)
- **Français** (French)
- **Deutsch** (German)
- **中文** (Chinese)
- **العربية** (Arabic)
- **Português** (Portuguese)
- **Русский** (Russian)
- **日本語** (Japanese)
- **Italiano** (Italian)
- **한국어** (Korean)
- **Türkçe** (Turkish)
- **Nederlands** (Dutch)
- **Polski** (Polish)
- **Svenska** (Swedish)

**Features:**
- Language selector with search functionality in Settings → Profile Information
- Search bar to quickly find your preferred language
- Instant translation of navigation menu and UI elements
- Language preference is saved in the profile
- Automatic updates to brand subtitle and theme labels
- Easy to extend with additional languages

**How to use:**
1. Go to Settings section
2. Type in the search box to filter languages (e.g., "Spanish", "中文", "हिन्दी")
3. Select your preferred language from the filtered list
4. The interface will immediately update to show content in the selected language

### Enhanced Activity & Meals Tracking
**Activity Logging:**
- Log activities with date, type, and duration
- Choose from 10 activity types: Brisk walking, Cycling, Swimming, Dancing, Jogging, Yoga, Gym workout, Sports, Hiking, Other
- **Automatic calorie calculation** in the background based on activity type and duration
- Calorie burn rates (automatically applied):
  - Swimming: 8 cal/min
  - Jogging: 9 cal/min
  - Cycling: 7.5 cal/min
  - Sports: 7 cal/min
  - Hiking: 6.5 cal/min
  - Gym workout: 6 cal/min
  - Dancing: 5.5 cal/min
  - Other: 5 cal/min
  - Brisk walking: 4.5 cal/min
  - Yoga: 3 cal/min
- No manual calorie entry needed - calculated automatically
- Automatic calculation of today's activity minutes
- Weekly totals: minutes, calories burned, and active days (last 7 days)
- Recent activities list showing date, activity, duration, and calories

**Meals Logging:**
- Select from 18+ predefined meals with automatic carbs and calories population
- Meal database includes: Indian foods (Roti, Rice, Idli, Dosa, Paratha), fruits, proteins, vegetables, and more
- "Custom meal" option to enter your own values
- Date-wise meal tracking for better history
- Automatic calculation of today's totals
- 7-day average carbs calculation
- Today's meal breakdown by type (breakfast, lunch, snack, dinner)
- Clean interface with smart auto-fill functionality


## Landing Page

The application includes a beautiful animated landing page (`landing.html`) featuring:
- Animated gradient background with floating circles
- Pulsing logo animation
- Smooth fade-in animations for all elements
- Feature highlights (Glucose Tracking, Medication, Meals, Activity)
- Credits to creators: **POULAMI SARKAR** and **EKARNA DAS**
- Responsive design for all screen sizes
- Direct link to enter the dashboard

## Credits

**DIBESHEILD** - A Diabetes Care Dashboard Application

Created by:
- **POULAMI SARKAR**
- **EKARNA DAS**

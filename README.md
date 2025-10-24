# SafetyShare - Community Safety App

A comprehensive React Native safety application built with Expo, Supabase, and real-time features for community safety monitoring and emergency response.

## 🚀 Features

### Core Safety Features
- **SOS Emergency System**: One-tap emergency alerts with GPS location, photo, and audio capture
- **Real-time Emergency Contacts**: Instant notification to trusted contacts via SMS/WhatsApp
- **Community Safety Feed**: Real-time incident reports and safety updates from the community
- **Safety Status Monitoring**: AI-powered risk assessment based on location and recent incidents
- **SSAI (Safety Share AI)**: Intelligent safety insights and recommendations

### Technical Features
- **Real-time Updates**: Live data synchronization across all users
- **Offline Support**: Critical features work without internet connection
- **Biometric Authentication**: Secure login with Face ID/Touch ID
- **Location Services**: GPS tracking for safety alerts and incident mapping
- **Media Capture**: Photo and audio recording during emergencies

## 📱 Tech Stack

- **Frontend**: React Native with Expo SDK 53
- **Backend**: Supabase (PostgreSQL, Auth, Storage, Realtime)
- **Navigation**: Expo Router
- **State Management**: React Context + Zustand
- **UI**: Styled Components + Custom Themed Components
- **Maps**: React Native Maps with Google Maps API
- **AI**: Google Gemini AI for safety insights
- **Notifications**: Twilio for SMS/WhatsApp alerts

## 🛠️ Setup Instructions

### Prerequisites
- Node.js 18+ 
- Expo CLI (`npm install -g @expo/cli`)
- Supabase CLI (`npm install -g supabase`)
- iOS Simulator (for iOS development) or Android Emulator

### 1. Clone and Install
```bash
git clone <repository-url>
cd safetyshare
npm install
```

### 2. Environment Configuration
Copy the example environment file and configure your API keys:
```bash
cp env.example .env
```

**Required Environment Variables:**
```env
# Supabase Configuration
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Google Maps Configuration
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# Twilio Configuration (for Edge Functions)
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number

# Supabase Service Role Key (for Edge Functions)
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# AI Configuration (for Edge Functions)
GEMINI_API_KEY=your_gemini_api_key
```

### 3. Database Setup
Deploy the database schema to your Supabase project:
```bash
# Link to your Supabase project
supabase link --project-ref your-project-ref

# Deploy database schema
supabase db push

# Deploy edge functions
supabase functions deploy
```

### 4. Run the App
```bash
# Start the development server
npx expo start

# Run on iOS
npx expo run:ios

# Run on Android
npx expo run:android
```

## 🗄️ Database Schema

The app uses the following main tables:
- `users` - User profiles and authentication
- `user_settings` - User preferences and app settings
- `emergency_contacts` - User's emergency contacts
- `sos_alerts` - Emergency alert records
- `community_posts` - Community safety posts
- `comments` - Comments on community posts
- `likes` - Like interactions
- `incident_reports` - Safety incident reports
- `crime_hotspots` - Crime hotspot data

## 🔧 Development

### Project Structure
```
├── app/                    # Expo Router screens
│   ├── (auth)/            # Authentication screens
│   ├── (main)/            # Main app screens
│   └── (onboarding)/      # Onboarding flow
├── components/            # Reusable UI components
│   ├── common/           # Shared components
│   └── main/             # Feature-specific components
├── services/             # Business logic and API calls
├── context/              # React Context providers
├── hooks/                # Custom React hooks
├── lib/                  # Utility libraries
├── types/                # TypeScript type definitions
└── supabase/             # Supabase configuration and functions
```

### Key Services
- `SOSService` - Emergency alert management
- `SSAIService` - AI-powered safety insights
- `CommunityService` - Community posts and interactions
- `SettingsService` - User settings persistence
- `EmergencyContactsService` - Contact management

### Real-time Features
The app uses Supabase Realtime for:
- Live SOS alert updates
- Community post notifications
- Emergency contact status changes
- Settings synchronization

## 🚀 Deployment

### Expo Build
```bash
# Build for production
npx expo build:ios
npx expo build:android

# Or use EAS Build
npx eas build --platform ios
npx eas build --platform android
```

### Supabase Deployment
```bash
# Deploy all changes
supabase db push
supabase functions deploy

# Deploy specific functions
supabase functions deploy ssai-advice
supabase functions deploy on-sos-triggered
```

## 🔒 Security

- **Row Level Security (RLS)**: All database tables have RLS policies
- **API Key Management**: Sensitive keys stored in environment variables
- **Authentication**: Supabase Auth with biometric support
- **Data Encryption**: All sensitive data encrypted in transit and at rest

## 🧪 Testing

```bash
# Run TypeScript checks
npm run ts:check

# Run tests (when implemented)
npm test

# Check setup
npm run check-setup
```

## 📊 Monitoring

The app includes comprehensive error handling and logging:
- Error boundaries for React components
- Supabase error logging
- Real-time connection monitoring
- Performance monitoring hooks

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Check the documentation in the `/docs` folder
- Review the Supabase setup guide
- Contact the development team

## 🔄 Updates

The app supports over-the-air updates via Expo Updates. Users will automatically receive bug fixes and minor updates without app store approval.

---

**SafetyShare** - Empowering communities through real-time safety awareness and emergency response. 
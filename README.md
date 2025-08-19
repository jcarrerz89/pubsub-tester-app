# Pub/Sub Tester App

A modern web application for testing Google Cloud Pub/Sub functionality using the Firebase Emulator Suite. This Next.js application provides an intuitive interface for creating topics, subscriptions, and publishing messages to test your Pub/Sub workflows locally.

## 🚀 Features

### Core Functionality
- **Topic & Subscription Management**: Create Pub/Sub topics and subscriptions with a simple form interface
- **Message Publishing**: Publish JSON messages to topics with real-time validation
- **Local Development**: Full integration with Firebase Pub/Sub emulator for local testing
- **Real-time Validation**: JSON syntax validation and formatting with helpful error messages

### User Interface
- **Modern Dark Theme**: Clean, professional interface with Tailwind CSS styling
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Form Validation**: Input validation with helpful error messages and user guidance
- **Success/Error Feedback**: Clear visual feedback for all operations

### Technical Features
- **TypeScript**: Full type safety and better development experience
- **Next.js 15**: Latest Next.js with App Router and Turbopack
- **React 19**: Latest React features and performance improvements
- **Tailwind CSS 4**: Modern utility-first CSS framework

## 🛠️ Prerequisites

- Node.js 18+ 
- npm, yarn, pnpm, or bun
- Firebase CLI (for emulator functionality)

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd pubsub-tester-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Install Firebase CLI globally** (if not already installed)
   ```bash
   npm install -g firebase-tools
   ```

## 🚀 Getting Started

### Development Mode
```bash
# Start the development server only
npm run dev

# Start both the app and Firebase emulator
npm run dev:full
```

The application will be available at [http://localhost:4000](http://localhost:4000)

### Production Build
```bash
# Build the application
npm run build

# Start the production server
npm start
```

## 🔧 Configuration

### Firebase Emulator
The app is configured to work with the Firebase Pub/Sub emulator running on `localhost:8085`. The emulator can be started with:

```bash
npm run emulator
```

### Project Configuration
The app is configured to use the `demo-90seconds` project by default. You can modify this in the source code if needed.

## 📱 Usage

### Creating Topics and Subscriptions

1. **Navigate to the left panel** "Create Topic & Subscription"
2. **Enter a topic name** (use hyphens or underscores, no spaces allowed)
3. **Enter a subscription name** (use hyphens or underscores, no spaces allowed)
4. **Click "Create Topic & Subscription"**

The app will:
- Create the topic in the Pub/Sub emulator
- Create a subscription linked to that topic
- Provide feedback on success or failure

### Publishing Messages

1. **Navigate to the right panel** "Publish Message"
2. **Enter the topic name** where you want to publish
3. **Enter JSON data** in the data field
4. **Use "Format JSON"** button to format your JSON (optional)
5. **Click "Publish Message"**

The app will:
- Validate JSON syntax
- Encode the data to base64 (Pub/Sub requirement)
- Send the message to the specified topic
- Provide real-time feedback

## 🏗️ Project Structure

```
pubsub-tester-app/
├── src/
│   └── app/
│       ├── components/
│       │   ├── CreateSubscriptionForm.tsx    # Topic/Subscription creation
│       │   └── PublishMessageForm.tsx       # Message publishing
│       ├── layout.tsx                        # App layout
│       ├── page.tsx                          # Main page with handlers
│       └── globals.css                       # Global styles
├── public/                                   # Static assets
├── package.json                              # Dependencies and scripts
├── next.config.ts                           # Next.js configuration
├── tailwind.config.js                       # Tailwind CSS configuration
└── tsconfig.json                            # TypeScript configuration
```

## 🔌 API Endpoints

The app communicates with the Firebase Pub/Sub emulator on the following endpoints:

- **Create Topic**: `PUT /v1/projects/demo-90seconds/topics/{topicName}`
- **Create Subscription**: `PUT /v1/projects/demo-90seconds/subscriptions/{subscriptionName}`
- **Publish Message**: `POST /v1/projects/demo-90seconds/topics/{topicName}:publish`

## 🎨 Styling

The application uses Tailwind CSS 4 with a custom dark theme:
- **Background**: Black (`bg-black`)
- **Borders**: Gray-700 (`border-gray-700`)
- **Inputs**: Gray-800 background with gray-600 borders
- **Buttons**: Green for creation, purple for publishing
- **Text**: White for headings, gray-400 for secondary text

## 🚨 Error Handling

The application provides comprehensive error handling:
- **Form Validation**: Real-time JSON validation with syntax highlighting
- **API Error Handling**: Detailed error messages from the emulator
- **User Feedback**: Clear success/error states with visual indicators
- **Graceful Degradation**: Helpful error messages when the emulator is not running

## 🧪 Testing

### Manual Testing
1. Start the emulator: `npm run emulator`
2. Start the app: `npm run dev`
3. Create a topic and subscription
4. Publish messages to test the workflow

### Development Workflow
- Use `npm run dev:full` to start both the app and emulator simultaneously
- The app runs on port 4000, emulator on port 8085
- Hot reloading is enabled for development

## 🔧 Customization

### Changing the Project ID
To use a different Firebase project, update the project ID in `src/app/page.tsx`:
```typescript
// Replace 'demo-90seconds' with your project ID
const topicResponse = await fetch(`http://localhost:8085/v1/projects/YOUR_PROJECT_ID/topics/${topicName}`, {
```

### Modifying the Emulator URL
To use a different emulator URL, update the fetch calls in both components.

## 📚 Dependencies

### Core Dependencies
- **Next.js 15.4.7**: React framework with App Router
- **React 19.1.0**: Latest React version
- **TypeScript 5**: Type safety and development experience

### Development Dependencies
- **Tailwind CSS 4**: Utility-first CSS framework
- **ESLint**: Code linting and quality
- **Concurrently**: Run multiple commands simultaneously

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Troubleshooting

### Common Issues

**Emulator not running**
- Error: "Error creating topic and subscription. Please check if the Pub/Sub emulator is running on localhost:8085"
- Solution: Start the emulator with `npm run emulator`

**Port conflicts**
- The app runs on port 4000 by default
- Change the port in `package.json` scripts if needed

**Firebase CLI not found**
- Install Firebase CLI globally: `npm install -g firebase-tools`

### Getting Help
- Check the Firebase emulator logs for detailed error information
- Ensure the emulator is running on the correct port
- Verify your project configuration matches the emulator setup

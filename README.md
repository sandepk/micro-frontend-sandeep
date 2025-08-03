# Micro-Frontend Platform

A React-based micro-frontend architecture using Webpack Module Federation.

## 🏗️ Architecture

- **Container**: Main orchestrator application (Port 3000)
- **Home Module**: Landing page micro-frontend (Port 3001)
- **Courses Module**: Course catalog micro-frontend (Port 3002)

## 🚀 Quick Start

### Option 1: Use the Startup Script (Recommended)

```bash
# Start all applications at once
./start-all.sh

# Stop all applications
./stop-all.sh
```

### Option 2: Manual Start

```bash
# Terminal 1 - Start Home Module
cd home && npm start

# Terminal 2 - Start Courses Module  
cd courses && npm start

# Terminal 3 - Start Container
cd container && npm start
```

## 📱 Access Applications

- **Container**: http://localhost:3000
- **Home Module**: http://localhost:3001
- **Courses Module**: http://localhost:3002

## 🛠️ Technology Stack

- **React**: 18.2.0
- **React Router**: 7.7.1
- **Webpack Module Federation**: 5.x
- **CRACO**: 5.9.0

## 📁 Project Structure

```
micro frontend/
├── container/          # Main container application
├── home/              # Home micro-frontend
├── courses/           # Courses micro-frontend
├── start-all.sh       # Startup script
├── stop-all.sh        # Stop script
└── README.md          # This file
```

## 🔧 Development

### Prerequisites

- Node.js 16+
- npm or yarn

### Installation

```bash
# Install dependencies for all modules
cd container && npm install
cd ../home && npm install  
cd ../courses && npm install
```

### Running in Development

```bash
# Start all applications
./start-all.sh
```

### Building for Production

```bash
# Build all applications
cd container && npm run build
cd ../home && npm run build
cd ../courses && npm run build
```

## 🎯 Features

- **Module Federation**: Dynamic loading of micro-frontends
- **Shared Dependencies**: React, React-DOM, React-Router shared across modules
- **Hot Reloading**: Development with hot module replacement
- **Responsive Design**: Modern UI with mobile support

## 🐛 Troubleshooting

### Port Already in Use
If you get "port already in use" errors:
```bash
# Stop all applications
./stop-all.sh

# Then start again
./start-all.sh
```

### Module Federation Issues
If you see shared module errors:
1. Ensure all modules have the same React version (18.2.0)
2. Check that all dependencies are installed
3. Restart all applications

### Version Mismatches
```bash
# Update all modules to same React version
cd container && npm install react@18.2.0 react-dom@18.2.0 --save-exact
cd ../home && npm install react@18.2.0 react-dom@18.2.0 --save-exact
cd ../courses && npm install react@18.2.0 react-dom@18.2.0 --save-exact
```

## 📝 Scripts

### start-all.sh
- Stops any existing processes
- Starts all three applications in parallel
- Checks if all applications are running
- Provides status feedback

### stop-all.sh  
- Stops all craco processes
- Kills processes on specific ports
- Verifies all applications are stopped

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with `./start-all.sh`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License. # micro-frontend-sandeep

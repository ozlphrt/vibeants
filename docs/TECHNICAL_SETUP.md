# Technical Setup Guide

## Environment Requirements

### System Requirements
- **OS:** Windows 10/11, macOS 10.15+, or Linux (Ubuntu 18.04+)
- **Node.js:** Version 18.0.0 or higher
- **npm:** Version 8.0.0 or higher
- **Git:** Version 2.30.0 or higher
- **Browser:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+

### Hardware Requirements
- **RAM:** Minimum 8GB, Recommended 16GB
- **CPU:** Modern multi-core processor (Intel i5/AMD Ryzen 5 or better)
- **GPU:** Integrated graphics sufficient, dedicated GPU recommended for WebGL
- **Storage:** 1GB free space for development environment

## Development Environment Setup

### 1. Clone Repository
```bash
git clone https://github.com/ozlphrt/vibeants.git
cd vibeants
```

### 2. Install Dependencies
```bash
# Install Node.js dependencies
npm install

# Install development dependencies
npm install --save-dev webpack webpack-cli webpack-dev-server
npm install --save-dev jest @babel/core @babel/preset-env
npm install --save-dev eslint prettier husky lint-staged
```

### 3. Project Structure
```
vibeants/
├── docs/                    # Documentation
│   ├── PROJECT_OVERVIEW.md
│   ├── TASK_LIST.md
│   ├── TECHNICAL_SETUP.md
│   └── COMPLETION_REPORTS.md
├── src/                     # Source code
│   ├── core/
│   ├── entities/
│   ├── systems/
│   ├── math/
│   ├── rendering/
│   ├── input/
│   ├── ui/
│   └── utils/
├── tests/                   # Test files
│   ├── unit/
│   ├── integration/
│   └── performance/
├── dist/                    # Built files
├── public/                  # Static assets
├── package.json
├── webpack.config.js
├── jest.config.js
└── README.md
```

## Dependencies

### Production Dependencies
```json
{
  "dependencies": {
    "lodash": "^4.17.21",
    "stats.js": "^0.17.0"
  }
}
```

### Development Dependencies
```json
{
  "devDependencies": {
    "webpack": "^5.88.0",
    "webpack-cli": "^5.1.4",
    "webpack-dev-server": "^4.15.1",
    "jest": "^29.6.0",
    "@babel/core": "^7.22.0",
    "@babel/preset-env": "^7.22.0",
    "babel-jest": "^29.6.0",
    "eslint": "^8.45.0",
    "prettier": "^3.0.0",
    "husky": "^8.0.3",
    "lint-staged": "^13.2.0"
  }
}
```

## Build Configuration

### Webpack Configuration
```javascript
// webpack.config.js
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
    clean: true
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-env']
          }
        }
      }
    ]
  },
  devServer: {
    static: './dist',
    port: 3000,
    hot: true
  },
  optimization: {
    minimize: true,
    splitChunks: {
      chunks: 'all'
    }
  }
};
```

### Jest Configuration
```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/tests/setup.js'],
  testMatch: [
    '<rootDir>/tests/**/*.test.js'
  ],
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/index.js'
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

## Development Workflow

### 1. Start Development Server
```bash
npm run dev
```
This will start the webpack dev server on http://localhost:3000

### 2. Run Tests
```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

### 3. Build for Production
```bash
npm run build
```
This will create optimized files in the `dist/` directory.

### 4. Lint and Format Code
```bash
# Run ESLint
npm run lint

# Fix ESLint issues
npm run lint:fix

# Format code with Prettier
npm run format
```

## Git Workflow

### Branching Strategy
- `main`: Production-ready code
- `develop`: Integration branch for features
- `feature/*`: Feature development branches
- `hotfix/*`: Critical bug fixes

### Commit Convention
```
type(scope): description

feat: add new feature
fix: fix bug
docs: update documentation
style: formatting changes
refactor: code refactoring
test: add or update tests
chore: maintenance tasks
```

### Pre-commit Hooks
```json
// package.json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged"
    }
  },
  "lint-staged": {
    "*.js": [
      "eslint --fix",
      "prettier --write",
      "git add"
    ]
  }
}
```

## Performance Monitoring

### FPS Monitoring
```javascript
// src/utils/PerformanceMonitor.js
class PerformanceMonitor {
  constructor() {
    this.fps = 0;
    this.frameTime = 0;
    this.memoryUsage = 0;
    this.targetFPS = 60;
  }
  
  update() {
    // Calculate FPS
    // Monitor memory usage
    // Auto-adjust quality settings
  }
}
```

### Memory Management
```javascript
// src/utils/ObjectPool.js
class ObjectPool {
  constructor(createFn, resetFn, initialSize = 100) {
    this.createFn = createFn;
    this.resetFn = resetFn;
    this.pool = [];
    this.initialize(initialSize);
  }
  
  get() {
    return this.pool.pop() || this.createFn();
  }
  
  release(obj) {
    this.resetFn(obj);
    this.pool.push(obj);
  }
}
```

## Browser Compatibility

### Supported Browsers
- **Chrome:** 90+ (Full support)
- **Firefox:** 88+ (Full support)
- **Safari:** 14+ (Full support)
- **Edge:** 90+ (Full support)

### Feature Detection
```javascript
// Check for WebGL support
function hasWebGL() {
  try {
    const canvas = document.createElement('canvas');
    return !!(canvas.getContext('webgl') || canvas.getContext('experimental-webgl'));
  } catch (e) {
    return false;
  }
}

// Check for backdrop-filter support
function hasBackdropFilter() {
  return CSS.supports('backdrop-filter', 'blur(10px)');
}
```

## Deployment

### GitHub Pages Setup
1. Enable GitHub Pages in repository settings
2. Set source to `gh-pages` branch
3. Configure automated deployment

### Build Scripts
```json
// package.json
{
  "scripts": {
    "dev": "webpack serve --mode development",
    "build": "webpack --mode production",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix",
    "format": "prettier --write src/",
    "deploy": "npm run build && gh-pages -d dist"
  }
}
```

## Troubleshooting

### Common Issues

#### 1. Performance Issues
- **Problem:** Low FPS with many ants
- **Solution:** Enable object pooling, reduce quality settings
- **Check:** Memory usage, CPU usage

#### 2. WebGL Not Working
- **Problem:** Glass panel effects not rendering
- **Solution:** Fallback to CSS filters, check browser support
- **Check:** GPU drivers, browser version

#### 3. Build Failures
- **Problem:** Webpack build errors
- **Solution:** Check Node.js version, clear node_modules
- **Check:** Dependencies, configuration files

#### 4. Test Failures
- **Problem:** Jest tests failing
- **Solution:** Check test environment, update dependencies
- **Check:** Test configuration, mock setup

### Debug Tools
- **Chrome DevTools:** Performance profiling, memory analysis
- **Firefox DevTools:** Network monitoring, performance analysis
- **Safari Web Inspector:** Memory debugging, performance profiling

## Environment Variables

### Development
```bash
# .env.development
NODE_ENV=development
DEBUG=true
API_URL=http://localhost:3000
```

### Production
```bash
# .env.production
NODE_ENV=production
DEBUG=false
API_URL=https://ozlphrt.github.io/vibeants
```

## Security Considerations

### Content Security Policy
```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self' 'unsafe-inline'; 
               style-src 'self' 'unsafe-inline';">
```

### Input Validation
- Validate all user inputs
- Sanitize data before processing
- Use parameterized queries for any database operations

## Performance Optimization

### Code Splitting
```javascript
// Dynamic imports for large modules
const PheromoneSystem = await import('./systems/PheromoneSystem.js');
```

### Lazy Loading
```javascript
// Load components only when needed
const LazyComponent = React.lazy(() => import('./LazyComponent'));
```

### Caching Strategy
- Use browser caching for static assets
- Implement service worker for offline functionality
- Cache API responses when appropriate

## Monitoring and Analytics

### Performance Metrics
- FPS monitoring
- Memory usage tracking
- Load time measurement
- User interaction tracking

### Error Reporting
```javascript
// Global error handler
window.addEventListener('error', (event) => {
  console.error('Global error:', event.error);
  // Send to error reporting service
});
```

## Resources

- **Webpack Documentation:** https://webpack.js.org/
- **Jest Documentation:** https://jestjs.io/
- **ESLint Documentation:** https://eslint.org/
- **Prettier Documentation:** https://prettier.io/
- **GitHub Pages:** https://pages.github.com/
- **WebGL Tutorials:** https://webglfundamentals.org/

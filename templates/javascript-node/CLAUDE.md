# Claude Code Configuration - JavaScript/Node.js Project Template

## Project Overview
**Language**: JavaScript/TypeScript  
**Runtime**: Node.js  
**Package Manager**: npm/yarn/pnpm  
**Architecture**: [Express/Fastify/Next.js/React/Vue/etc.]

## Role: Primary Development Agent
Handles package management, build processes, testing, deployment, and all code modifications for JavaScript/TypeScript projects.

## Auto-Approved Operations
- **Package Management**: `npm install`, `yarn add`, `pnpm install`
- **Build Commands**: `npm run build`, `yarn build`, `npm run dev`
- **Testing**: `npm test`, `jest`, `mocha`, `cypress`
- **Code Quality**: `eslint`, `prettier`, `npm run lint`
- **Development**: `npm run dev`, `npm start`, `nodemon`
- **Bundling**: `webpack`, `rollup`, `parcel`, `vite`
- **Source Control**: `git status`, `git diff`, `git log`
- **File Operations**: Reading any file, editing project source files
- **Docker**: `docker build`, `docker-compose up`
- **Gemini Integration**: All `gemini` command executions

## Collaboration Protocol with Gemini

### Analysis Phase (Delegate to Gemini)
- Large React/Vue components (>200 lines)
- Complex async/await patterns and Promise chains
- Performance optimization for frontend/backend
- Security review for API endpoints and authentication
- Architecture decisions for scalable applications
- Bundle size optimization and code splitting strategies

### Request Patterns
```bash
# React component optimization
gemini "Context: React application performance
Scope: $(cat src/components/LargeComponent.jsx)
Focus: performance optimization
Task: Identify re-rendering issues, memory leaks, and optimization opportunities"

# API security review
gemini "Context: Node.js REST API
Scope: $(cat src/routes/auth.js)
Focus: security
Task: Review for injection vulnerabilities, authentication flaws, and best practices"

# Architecture review
gemini "Context: Node.js application architecture
Scope: $(find src/ -name '*.js' | head -5 | xargs cat)
Focus: architecture
Task: Review code organization, design patterns, and scalability"
```

## Development Workflow Standards

### Package Management
```bash
# Install dependencies
npm install  # or yarn install, pnpm install

# Add new dependency
npm install package-name
npm install --save-dev dev-package

# Update dependencies  
npm update
npm audit fix

# Clean install
rm -rf node_modules package-lock.json && npm install
```

### Development Server
```bash
# Start development server
npm run dev

# Production build
npm run build

# Start production server
npm start

# Process management
pm2 start app.js
pm2 status
pm2 logs
```

### Testing
```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage

# End-to-end tests
npm run test:e2e
```

## Code Quality Standards

### JavaScript/TypeScript Guidelines
- **ES6+ Features**: Use modern JavaScript syntax
- **Type Safety**: Use TypeScript for large projects
- **Async/Await**: Prefer over Promise chains
- **Error Handling**: Proper try-catch and error middleware
- **Code Style**: ESLint + Prettier configuration

### React/Frontend Specific
- **Component Structure**: Functional components with hooks
- **State Management**: Context API, Redux, or Zustand
- **Performance**: Memo, useMemo, useCallback optimization
- **Accessibility**: ARIA labels, semantic HTML

### Node.js/Backend Specific  
- **Express Middleware**: Proper middleware ordering
- **Database**: Connection pooling, transaction handling
- **Authentication**: JWT, OAuth2, session management
- **Logging**: Structured logging with Winston/Pino

## Build and Bundle Optimization

### Webpack Configuration
```javascript
// webpack.config.js optimization
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
    },
  },
};
```

### Vite Configuration
```javascript
// vite.config.js
export default {
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
        },
      },
    },
  },
};
```

## Testing Strategies

### Unit Testing (Jest)
```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'node', // or 'jsdom' for React
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.js'],
};
```

### Integration Testing
```bash
# API testing with supertest
npm install --save-dev supertest

# Database testing with test database
NODE_ENV=test npm test
```

### End-to-End Testing
```bash
# Cypress
npm install --save-dev cypress
npx cypress open

# Playwright
npm install --save-dev playwright
npx playwright test
```

## Performance Optimization

### Frontend Performance
```bash
# Bundle analysis
npm install --save-dev webpack-bundle-analyzer
npm run build:analyze

# Performance auditing
npm install -g lighthouse
lighthouse http://localhost:3000

# Core Web Vitals monitoring
npm install web-vitals
```

### Backend Performance
```bash
# Performance monitoring
npm install clinic
clinic doctor -- node app.js

# Memory leak detection
npm install --save-dev node-memwatch
```

## Security Best Practices

### Dependency Security
```bash
# Security audit
npm audit
npm audit fix

# Check for vulnerabilities
npm install -g snyk
snyk test
snyk monitor
```

### Environment Configuration
```bash
# Environment variables
cp .env.example .env

# Never commit secrets
echo "*.env" >> .gitignore
echo "config/secrets.json" >> .gitignore
```

## Docker Integration

### Dockerfile Best Practices
```dockerfile
# Multi-stage build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### Docker Compose
```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - db
  db:
    image: postgres:14
    environment:
      - POSTGRES_DB=myapp
```

## MCP Integration

### Recommended MCP Servers for Node.js Projects
- **GitHub**: Repository management, issue tracking, PR automation
- **NPM**: Package management, vulnerability scanning, dependency analysis
- **Sentry**: Error tracking, performance monitoring, release management
- **Linear**: Project management and sprint planning
- **Slack**: Team notifications and deployment alerts
- **Puppeteer**: E2E testing and web scraping automation

### MCP Setup Commands
```bash
# Install essential MCP servers for Node.js
claude mcp add github --scope project
claude mcp add npm --scope project
claude mcp add sentry --scope project

# Optional: Team collaboration tools
claude mcp add linear --scope user
claude mcp add slack --scope user

# Authenticate with services
claude mcp auth github
claude mcp auth npm
claude mcp auth sentry

# Verify installation
claude mcp status
claude mcp tools
```

### MCP-Enhanced Development Workflows
```bash
# NPM security and dependency management
claude "scan package.json for vulnerabilities and suggest secure alternatives"

# GitHub PR automation
claude "create pull request with current changes and request review from team"

# Error monitoring integration
claude "check recent Sentry errors, analyze patterns, and create GitHub issues"

# Performance monitoring
claude "analyze Sentry performance data and suggest optimization priorities"

# Team communication
claude "notify #dev-team in Slack about deployment status and any issues"
```

## Integration Patterns

### MCP-Enhanced API Development Workflow
```bash
# Design and track in Linear
claude "create Linear issue for API endpoint development with requirements"

# Design API endpoints with GitHub context
claude "analyze existing GitHub issues, design RESTful API for user management"

# Implement with security focus
claude "implement API routes with Sentry error tracking and security middleware"

# Automated testing with Puppeteer
claude "create E2E tests using Puppeteer MCP for API endpoints"

# Monitor and notify
claude "deploy to production, monitor Sentry for errors, notify team via Slack"
```

### Traditional API Development Workflow
```bash
# Design API endpoints
gemini "design RESTful API for user management with authentication"

# Implement routes
claude "implement the API routes designed by Gemini"

# Security review
gemini "security review: $(cat src/routes/*.js)"

# Testing
claude "write integration tests for API endpoints"
```

### Frontend Development Workflow
```bash
# Component architecture planning
gemini "design React component hierarchy for dashboard application"

# Component implementation
claude "implement React components based on Gemini's architecture"

# Performance optimization
gemini "performance analysis: $(cat src/components/Dashboard.jsx)"

# Accessibility review
claude "implement accessibility improvements suggested by Gemini"
```

## Troubleshooting Common Issues

### Dependency Issues
```bash
# Clear npm cache
npm cache clean --force

# Remove and reinstall node_modules
rm -rf node_modules package-lock.json
npm install

# Check for conflicting versions
npm ls
npm outdated
```

### Build Issues
```bash
# Check Node.js version compatibility
node --version
npm --version

# Verbose build output
npm run build --verbose

# Check for TypeScript errors
npx tsc --noEmit
```

### Runtime Issues
```bash
# Debug mode
NODE_OPTIONS="--inspect" npm start

# Memory usage monitoring
NODE_OPTIONS="--max-old-space-size=4096" npm start

# Environment debugging
NODE_ENV=development DEBUG=* npm start
```

## Performance Monitoring

### Development Metrics
```bash
# Build time measurement
time npm run build

# Bundle size analysis
npm run build:analyze

# Test execution time
time npm test
```

### Production Monitoring
```bash
# Application monitoring
npm install express-prometheus-middleware
npm install prom-client

# Error tracking
npm install @sentry/node
npm install @sentry/integrations
```

## Token Optimization for JavaScript

### Efficient Code Analysis
```bash
# Component-specific analysis
gemini "analyze React component: $(sed -n '/^function ComponentName/,/^}/p' src/Component.jsx)"

# API route analysis
gemini "analyze Express route security: $(sed -n '/router\.post/,/});/p' src/routes/auth.js)"

# Configuration review
gemini "review build configuration: $(cat webpack.config.js package.json)"
```

### Batch Analysis
```bash
gemini "JavaScript project analysis:
Part 1 - Performance: $(cat src/utils/performance-critical.js)
Part 2 - Security: $(cat src/middleware/auth.js)
Part 3 - Architecture: $(find src/components -name '*.jsx' | head -3 | xargs wc -l)
Provide structured response for each part"
```

---

**Quick Commands**:
```bash
# Full development cycle
npm install && npm run lint && npm run test && npm run build

# Development with hot reload
npm run dev

# Production deployment preparation
npm ci --production && npm run build && npm start

# Code quality check
npm run lint && npm run type-check && npm test -- --coverage
```

**See also**: `GEMINI.md` for JavaScript/TypeScript specific analysis protocols and optimization guidelines.
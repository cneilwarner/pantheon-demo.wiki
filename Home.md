# The Pantheon Demo's Tech Stack

This project presented an opportunity to build something **full-stack** from scratch. Inspired by [this post](https://www.bedjango.com/blog/how-to-build-web-app-react-redux-and-flask/) I used:

### Application

- [Flask]() - for a "restish" API that talks JSON with the client-side app
- [React]() - componentization of frontend elements
- [Redux]() - client-side state management
- [npm]() - to manage JavaScript dependencies
- [ES6]() - modern javascript
- [HTML5]() - modern HTML
- [Babel]() - to transpile ES6 for broader compatibility
- [webpack]() - minification

### Deployment & Routing

- [nginx]() - a reverse http proxy for the Flask microservices, static files, and webpack bundles
- [docker]() - to deploy different pieces
- [docker-compose]() - for development
- [puppet]() - for production

### Test Automation

- [Karma]() - to run tests
- [Mocha]() - a browser in which to run tests
- [enzyme]() - a testing framework for React
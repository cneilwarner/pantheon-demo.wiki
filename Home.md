# The Pantheon Demo's Tech Stack

This project presented an opportunity to build something **full-stack** from scratch. Inspired by [this post](https://www.bedjango.com/blog/how-to-build-web-app-react-redux-and-flask/) I used:

### Application

- [Flask](/carawarner/pantheon-demo/wiki/Flask) - for a "restish" API that talks JSON with the client-side app
- [React](/carawarner/pantheon-demo/wiki/React) - componentization of frontend elements
- [Redux](/carawarner/pantheon-demo/wiki/Redux) - client-side state management
- [npm](/carawarner/pantheon-demo/wiki/npm) - to manage JavaScript dependencies
- [ES6](/carawarner/pantheon-demo/wiki/ES6) - modern javascript
- [HTML5](/carawarner/pantheon-demo/wiki/HTML5) - modern HTML
- [Babel](/carawarner/pantheon-demo/wiki/babel) - to transpile ES6 for broader compatibility
- [webpack](/carawarner/pantheon-demo/wiki/webpack) - minification

### Deployment & Routing

- [nginx](/carawarner/pantheon-demo/wiki/nginx) - a reverse http proxy for the Flask microservices, static files, and webpack bundles
- [docker](/carawarner/pantheon-demo/wiki/docker) - to deploy different pieces
- [docker-compose](/carawarner/pantheon-demo/wiki/docker-compose) - for development
- [puppet](/carawarner/pantheon-demo/wiki/puppet) - for production

### Test Automation

- [Karma](/carawarner/pantheon-demo/wiki/Karma) - to run tests
- [Mocha](/carawarner/pantheon-demo/wiki/Mocha) - a browser in which to run tests
- [enzyme](/carawarner/pantheon-demo/wiki/enzyme) - a testing framework for React
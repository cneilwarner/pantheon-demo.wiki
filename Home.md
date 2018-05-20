# The Pantheon Demo's Tech Stack

This project presented an opportunity to build something **full-stack** from scratch. Note: the Pantheon Demo doesn't need a database, and it isn't complex enough to warrant using Flux. Its scope is limited.

## Application

- [ReactJS](/carawarner/pantheon-demo/wiki/React) - componentization of frontend elements
- [ES6](/carawarner/pantheon-demo/wiki/ES6) - modern javascript
- [HTML5](/carawarner/pantheon-demo/wiki/HTML5) - modern HTML
- [npm](/carawarner/pantheon-demo/wiki/npm) - to manage JavaScript dependencies
- [Babel](/carawarner/pantheon-demo/wiki/babel) - to transpile ES6 for broader compatibility
- [webpack](/carawarner/pantheon-demo/wiki/webpack) - minification
- [Python + Flask](/carawarner/pantheon-demo/wiki/Flask) - for a "restish" API that talks JSON with the client-side app

## Delivery

- [apache](/carawarner/pantheon-demo/wiki/apache) - the web server
- [WSGI](/carawarner/pantheon-demo/wiki/wsgi) - interface between Flask and Apache
- [docker](/carawarner/pantheon-demo/wiki/docker) - containerization
- [Amazon Lightsail](/carawarner/pantheon-demo/wiki/aws-lightsail) - virtual private server

## Continuous Integration

- [Enzyme](/carawarner/pantheon-demo/wiki/enzyme) - test framework for react
- [Jest](/carawarner/pantheon-demo/wiki/jest) - test runner
- [TravisCI](/carawarner/pantheon-demo/wiki/travisci) - CI service
- [ESLint](/carawarner/pantheon-demo/wiki/eslint) - linter with react-specific plugins
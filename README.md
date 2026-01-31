# meteorTest

A starter Meteor.js application demonstrating the fundamentals of reactive web development with templates, helpers, and events.

## Description

This project is a simple Meteor.js test application that showcases core Meteor concepts including Blaze templating, reactive data with `ReactiveVar`, and event handling. It features a classic click counter example that demonstrates Meteor's real-time reactivity.

## Features

- **Reactive Counter**: A button that tracks and displays click count in real-time
- **Blaze Templates**: Demonstrates Meteor's templating system with `{{> template}}` syntax
- **ReactiveVar**: Shows how to create and use reactive data sources
- **Event Handling**: Template-based event listeners for user interactions
- **Resource Links**: Helpful links to Meteor documentation and tutorials

## Demo

The application displays:
- A "Welcome to Meteor!" header
- A clickable button with a reactive counter showing how many times it has been pressed
- A "Learn Meteor!" section with links to official resources

## Tech Stack

- **Framework**: [Meteor.js](https://www.meteor.com/) - Full-stack JavaScript platform
- **Templating**: Blaze (Meteor's reactive templating library)
- **Reactivity**: ReactiveVar for reactive data binding
- **Build**: Meteor build system with hot code reload
- **Runtime**: Node.js with meteor-node-stubs

## Project Structure

```
meteorTest/
├── .gitignore              # Git ignore rules
├── .meteor/                # Meteor configuration and packages
│   ├── packages            # Installed Meteor packages
│   ├── platforms           # Target platforms
│   ├── release             # Meteor version
│   └── versions            # Package version lock file
├── client/                 # Client-side code (runs in browser)
│   ├── main.css            # Application styles
│   ├── main.html           # HTML templates
│   └── main.js             # Client JavaScript with template logic
├── server/                 # Server-side code (runs on Node.js)
│   └── main.js             # Server startup code
├── package.json            # npm dependencies
└── README.md
```

## Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher recommended)
- [Meteor](https://www.meteor.com/install)

## Installation

1. Install Meteor (if not already installed):
   ```bash
   # On macOS/Linux
   curl https://install.meteor.com/ | sh

   # On Windows
   # Download installer from https://www.meteor.com/install
   ```

2. Clone the repository:
   ```bash
   git clone https://github.com/frigginglorious/meteorTest.git
   cd meteorTest
   ```

3. Install dependencies:
   ```bash
   meteor npm install
   ```

4. Run the application:
   ```bash
   meteor run
   # or simply
   npm start
   ```

5. Open your browser and navigate to `http://localhost:3000`

## Usage

1. Launch the application using `meteor run`
2. Click the "Click Me" button to increment the counter
3. Watch the counter update reactively without page refresh
4. Explore the linked Meteor resources to learn more

## Code Overview

### Template Definition (client/main.html)
```html
<template name="hello">
  <button>Click Me</button>
  <p>You've pressed the button {{counter}} times.</p>
</template>
```

### Reactive Logic (client/main.js)
```javascript
Template.hello.onCreated(function() {
  this.counter = new ReactiveVar(0);
});

Template.hello.helpers({
  counter() {
    return Template.instance().counter.get();
  }
});

Template.hello.events({
  'click button'(event, instance) {
    instance.counter.set(instance.counter.get() + 1);
  }
});
```

## Learn More

- [Meteor Tutorial](https://www.meteor.com/try)
- [Meteor Guide](http://guide.meteor.com)
- [Meteor Docs](https://docs.meteor.com)
- [Meteor Forums](https://forums.meteor.com)

## License

This project is open source and available for learning and experimentation.

## Author

Created by [@frigginglorious](https://github.com/frigginglorious)

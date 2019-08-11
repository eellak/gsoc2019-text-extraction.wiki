The application is developed using the following tools:
 - [Electron](https://github.com/electron/electron)
 - [ReactJS](https://github.com/facebook/react)
 - [Material-UI](https://github.com/mui-org/material-ui/)

# Electron
Electron, which is used in ```electron-starter.js``` file, is the base component of the GUI, as it hosts and renders the application's HTML pages in desktop windows.

Additionally, it serves as the application's backend, an intermediate layer between front-end and the database, as it connects to the database and executes some kind of request handling by providing the IPC (Inter-Process Communication).
With this tool, there are created some communication channels for get,post and put requests execution.

Below is an example of fetching the whole custom scripts collection from the database:
 * Front-end sends request
```
this.state.ipc.send('get-script');
```

 * Back-end handles the request by fetching the necessary data from the database and sending it back the application
```
ipcMain.on('get-script', event => {
  Script.find({}, (error, result) => {
    event.sender.send('receive-script', result.map(obj => obj._doc));
  });
});
```

 * Front-end receives and stores the data for later use
```
this.state.ipc.on('receive-results', (event, arg) => {
  this.setDistantState({ resultList: arg });
});
```

# ReactJS
ReactJS is a Javascript library for building UIs. Its components make up the biggest part of this application, because everything that the user sees and interacts with, as well as various calculation and actions that may not be visible to the user, is done in them.

# Material-UI
Material-UI is just a collection of react components for front-end development and styling. It allows for faster and uniform development. Also, its components are well designed and documented, making it easier for someone to contribute to the project.
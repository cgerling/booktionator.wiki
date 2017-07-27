The source code depends directly on `angular-cli` and `firebase-tools`. If you do not have these installed, execute the following command: `npm -g install @angular/cli firebase-tools`(or, if you are using yarn, `yarn global add @angular/cli firebase-tools`). To see what you can do with these two, see their respective documentations ([Angular CLI](https://github.com/angular/angular-cli/wiki)/[Firebase Tools](https://github.com/firebase/firebase-tools#commands)).

## Initial Setup
Follow these steps to get up and running:
1. Clone the repository `git clone https://github.com/calvingerling/booktionator.git`;
2. Enter the repository directory `cd booktionator/`;
3. Install the dependencies `npm install`/(or `yarn install`);
4. Enter the Cloud Functions directory `cd functions/`;
5. Install the dependencies `npm install`(or `yarn install`).

If you followed correctly all the steps you can run the project locally with `npm start`(or `yarn start`).


## Running
Given commands to interact with the project. You can run all default commands below with `npm`, `yarn` or `angular-cli`. The custom ones only work with `npm` and `yarn`. i.e. `npm start`, `yarn start` or `ng start`.
### Default
`start` - start a development server on localhost

`build` - build the project

`test` - run unit tests

`lint` - run linter

### Custom

`start-on-local` - start a development server accessible on local network

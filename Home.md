# Introduction

This mobile application is part of the digital GRM platform, which is made of 2 components a Management and Monitoring Web Dashboard and a Mobile application for local focal points.

# Tech stack

<img width="574" alt="Screenshot 2023-05-24 at 2 14 36 PM" src="https://github.com/e3tools/grm-mobile-app/assets/2716356/19fddb4a-d225-4c09-bf75-5d053b643629">

### Installation
1. Install packages using `yarn`
1. Run the porject as `expo start`

### Configuration URL

URLs for CouchDB Database
`src/utils/databaseManager.js`

URL for Web App
`src/services/API.js`

### Development 
`expo start`
### Build the App
Build the app for android
`eas build -p android --profile preview `

`eas build:run -p android --latest`


# Green.Go

A hackathon prototype that encourages eco-friendly habits with daily challenges and coupon rewards. Built with Angular 14, Angular Material and Firebase.

This is a front-end prototype: some flows work only in the browser session, and others depend on a backend that is not in this repository.

## What it does

| Feature | Current state | Code |
| --- | --- | --- |
| Register, log in, log out | Firebase Authentication with email and password | [login.service.ts](src/app/services/login.service.ts) |
| Home feed | Static challenge of the day, tip and three environmental articles | [home](src/app/home/) |
| Rewards | "Buy" coupons with points and list them under My Coupons; held in memory | [rewards](src/app/rewards/), [cupon.service.ts](src/app/services/cupon.service.ts) |
| Camera | Capture a webcam photo, preview it and type a comment; upload is not connected | [camera](src/app/camera/), [nav](src/app/nav/) |
| Voice input | Continuous speech recognition experiment with start and stop | [recognition.service.ts](src/app/services/recognition.service.ts) |
| Peer validation | UI to approve or reject submitted challenges; needs the missing backend | [validation](src/app/validation/) |

## Implementation notes

- Child routes share a navigation shell with animated page transitions ([routing](src/app/app-routing.module.ts), [animations](src/app/nav/route-animations.ts)).
- The side navigation adapts to handset screens using Angular CDK `BreakpointObserver` ([nav.component.ts](src/app/nav/nav.component.ts)).
- The camera component wraps `ngx-webcam` and supports switching between devices ([camera.component.ts](src/app/camera/camera.component.ts)).
- Firebase Hosting is configured with single-page-app rewrites ([firebase.json](firebase.json)).

## Run locally

Requires a Node.js version supported by Angular 14 (for example Node 16) and npm.

```bash
npm ci
npm start
```

Open `http://localhost:4200/login` and register an account.

- Authentication uses the Firebase project configured in [src/environments](src/environments/). Its availability is not guaranteed; to use your own, replace the configuration and enable Email/Password sign-in.
- Camera and microphone need browser permission. Voice recognition relies on `webkitSpeechRecognition`, available mainly in Chromium-based browsers and Safari.

Other scripts: `npm run build` and `npm test` (Angular CLI with Karma).

## Limitations

- The validation and purchase API points to a private network address, and the server is not included.
- The peer validation page does not work as committed: it reads a current user ID that is never assigned.
- Points and coupons reset on reload, the toolbar balance does not update after a purchase, and balances can go negative.
- Recognized speech is not shown in the UI.
- Routes have no authentication guard.
- The login screen includes a hard-coded test-user shortcut, which is unsuitable for production.
- The [GitHub Actions workflows](.github/workflows/) deploy without an install or build step.
- Test files are present, but no passing test run is claimed.

## Credits

Scaffolded with [Angular CLI](https://github.com/angular/angular-cli) 14.1.1. Article text and images, and coupon brand logos, belong to their respective owners; the coupons are prototype data, not real offers.

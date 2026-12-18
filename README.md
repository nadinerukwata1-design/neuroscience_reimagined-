# Neuroscience Reimagined I

A student research prototype exploring whether Bayesian inference can improve the reliability of camera-based hand-movement interpretation in a digital mirror therapy interface.

## Prototype features
- React, TypeScript and Vite browser application.
- Camera-based hand landmark tracking with MediaPipe Tasks Vision.
- 2D index-finger joint-angle proxy from hand landmarks 5, 6 and 8.
- Scalar Gaussian Bayesian update with a process-variance prediction step.
- Session history and CSV export.
- Illustrative digital mirror concept.

## Research limitations
This prototype evaluates technical movement-estimation behaviour. It is not a medical device, does not diagnose or prescribe treatment, and does not establish clinical effectiveness or neurological recovery. Camera-derived angles are 2D geometric proxies affected by perspective, occlusion, hand orientation and tracking errors. The demonstration settings Q=2 and R=16 are not calibrated values. Compare outputs against independent reference measurements before making accuracy claims.

## Run locally
```bash
npm install
npm run dev
```

## GitHub Pages
The included workflow deploys from the `main` branch. In repository Settings → Pages, choose **GitHub Actions** as the deployment source.

Expected URL: https://nadinerukwata1-design.github.io/neuroscience_reimagined-/

## Privacy and safeguarding
Camera permission is requested only when Start camera is selected. Video processing occurs in the browser; this prototype does not upload video. Session records remain in page memory unless exported. Do not use identifiable patient data or involve stroke survivors in testing without appropriate adult/clinical supervision, informed consent and ethics approval.

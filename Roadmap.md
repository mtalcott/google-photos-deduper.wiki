# Roadmap

## Features

New features & enhancements

- Basic filtering & sorting (https://github.com/mtalcott/google-photos-deduper/issues/7)
- Improve duplicate detection model accuracy (https://github.com/mtalcott/google-photos-deduper/issues/27)
- Handle all potential media item types
  - Burst photos (https://github.com/mtalcott/google-photos-deduper/issues/20)
  - Videos
- Improve UX & error handling
  - Save library size, provide better progress
  - More accurately reflect work to be done
    - Items already downloaded
    - Items that don't need to be refreshed
  - Better messaging after failures (e.g. "resume" not "start over")

## Testing

Automated testing improvements

- E2E
- Integration/API
- Unit
  - React
  - Python

## Hosted App

Creating a publicly accessible, hosted version of the application

- Cloud hosting
  - Filesystem storage -> AWS S3 / GCP's Google Storage
  - Security & privacy
    - Permissions / AuthZ
    - Logically separate user data (thumbnail images)
- Google app
  - Obtain increased quota limits
    - [Oauth verification review](https://support.google.com/cloud/answer/7454865#verification): Complete [verification requirements](https://support.google.com/cloud/answer/13464321)
      - Homepage Requirements
      - Privacy Policy
      - Verify Domain Ownership
      - Restricted Scope? -> Security Assessment
    - Google Photos APIs integration review (details supplied upon acceptance into the [Google Photos partner program](https://developers.google.com/photos/partner-program/overview)
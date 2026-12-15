# CHANGELOG

The changelog for [KommunicateCore-iOS-SDK](https://github.com/Kommunicate-io/KommunicateCore-iOS-SDK). Also see the [releases](https://github.com/Kommunicate-io/KommunicateCore-iOS-SDK/releases) on Github.
## [1.3.4] 2026-12-11
- Removed user ID prefix from attachment file names

## [1.3.3] 2026-11-05
- Voice mode STT and TTS APIs
- Internal notes included in message history when `MessageListRequest.includeHiddenMessages` is `YES`
- Fixed MQTT authentication and retry handling
- Performance improvements (avoid main thread waits)

## [1.3.2] 2026-04-21
- Xcode 26.4 Support
- Settings for Images
## [1.3.1] 2025-09-16
- Real Time Status Fetch API Migration.
- Bug Fixes.
## [1.3.0] 2025-04-25
- Migration of Applozic to Kommunicate.
## [1.2.6] 2025-03-18
- Internal code refactor.
## [1.2.5] 2024-12-24
- SSL Pinning Enable Disable Configuration Added.
## [1.2.4] 2024-12-02
- API call optimisation.
## [1.2.3] 2024-09-20
- Resolved the issue related to App Store publishing with the latest Xcode update.
## [1.2.2] 2024-09-11
- Offline Online Message update issue.
- Delete Message Sync
- SSL Pining
## [1.2.1] 2024-05-27
- Optimized Sync API Call
## [1.2.0] 2024-04-23
- Added Support for EU region.
## [1.1.9] 2024-04-10
- Added support for conversation deletion sync.
## [1.1.8] 2024-02-12
- Zendesk (Zopim) integration optimisations
- Sync Api optimization
## [1.1.7] 2024-01-05
- Updated the User Update Api
## [1.1.6] 2023-12-23
- Changed UI for typing indicator in iOS SDK
- Added feature to trigger intents using quick reply
## [1.1.5] 2023-10-27
- Upgraded appsetttings api & optimised the create conversation flow
## [1.1.4] 2023-10-18
- Fixed all messages are not loading in conversation screen.
## [1.1.3] 2023-09-26
- Added elastic update for email updation in IOS SDK
- Added Support For Auto Suggestions Rich Message
## [1.1.2] 2023-09-07
- Passed kmUserLocale in groupMetadata and messageMetaData.
- Added platoformSource in db.
- Upgraded minimum SDK version to 13.
- Fixed Agent App attachment sent issue  
## [1.1.1] 2023-08-08
- Added platform property and default value for platform to be iOS.
## [1.1.0] 2023-05-25
- Added cloud support for attachments
- Added support to restrict upload attachment size
## [1.0.9] 2023-04-19
- Updated delete conversation API endpoint
- Added new message type for top static message
## [1.0.8] 2023-03-17
- Added Support for Multiple Languages on Speech To Text
## [1.0.7] 2023-01-25
- Added Zendesk Integration Support
## [1.0.6] 2022-10-27 
- [CM-1124] Fixed un opened conversation added to conversation list screen
- [CM-1064] updated channel sync call api to v5
## [1.0.5] 2022-09-09
- [CM-787] Fixed the issue of user can login with wrong password
## [1.0.4] 2022-06-22
- [CM-961] Updated Create Channel Api endpoint
- [CM-962] Fixed In App Notification Tile issue for lengthy messages 
## [1.0.3] 2022-06-14
- [CM-917] Fix for encoded header being sent
## [1.0.2] 2022-05-05
- [CM-891] Added feature to stop the publishing offline status when (agent app moves to background(only for agent app)
## [1.0.1] 2022-03-22
- [CM-842] Added support for S3 service to upload/download attachments
## [1.0.0] - 2022-03-08
- Added Support for realtime update of user's away online status
- Added Support for SPM(Swift Package Manager)
## [0.0.2] - 2022-01-10
New Repo For Kommunicate iOS Core 
- Fixed Lexical or Preprocessor Issue


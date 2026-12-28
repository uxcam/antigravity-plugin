# UXCam for Antigravity

UXCam is a product analytics and session replay platform for mobile and web apps. This plugin
connects Antigravity to your own UXCam data, so you can ask what users experience in your app
while you work on its code.

## What you can do

- **Investigate crashes and freezes.** List the top issues, then read the stack, the affected
  versions and devices, and example sessions next to your source code.
- **Set up the SDK.** Follow the guides for iOS, Android, Flutter, React Native, Unity and web, and check
  that sessions, screens and events arrive.
- **Ask the numbers.** Sessions, users, crash rate, screen visits and events, by platform,
  country, date or app version.
- **Measure funnels and retention.** See where users drop off and how many come back.
- **Find out why.** Search sessions and screens in plain language, and open gesture heatmaps.

## Before you start

You need a UXCam account with access to at least one app. No API key is needed.

1. Install the plugin.
2. Sign in with your UXCam account when the browser window opens.
3. Ask: "Which UXCam apps do I have access to?"

## Example prompts

- "Show my app's top crashes from the last 7 days and find the likely cause in this codebase."
- "Add the UXCam SDK to this app, then check that sessions and screens are arriving."
- "Compare sessions, users and crash rate for my app this week with last week."
- "Show me five sessions that ended in a crash, and what happened before each crash."

## Access and data

- You only see the apps you can already open in UXCam. Every request is checked against your
  UXCam permissions.
- The plugin cannot delete data, change settings or invite people. Three tools save their own
  results in UXCam: the integration check, a saved report that is run again, and the status of
  report runs that have stopped. Some features add more.
- The UXCam data you ask for is sent to the AI model you use in Antigravity.
- The plugin contains no hooks, scripts or background processes. It only connects to
  `https://connect.uxcam.com/mcp/`.

## Help

- Documentation: https://help.uxcam.com/en/collections/19763985-uxcam-mcp
- Security and privacy: https://help.uxcam.com/en/articles/17217144-security-and-privacy
- Privacy policy: https://uxcam.com/privacy-policy/
- Terms: https://help.uxcam.com/en/articles/10222767-terms-and-conditions
- Support: support@uxcam.com

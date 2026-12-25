# OBSOFTWARE Device Intelligence & Recovery (ODIR)
**Target:** INTE Universal Hub · OBSOFTWARE@COPYRIGHT.ITC  
**Status:** Sandbox starter / proposed integration patch

This package adds a device-management feature area for an Expo / React Native mobile client. It is not a firmware update and does not reboot a phone by itself.

## Included
- Device overview screen (model, OS, battery, network)
- Diagnostics service boundary
- Recovery request workflow with explicit confirmation
- Security and privacy notes
- Integration instructions

## Safety and platform limits
Ordinary Android apps cannot silently reboot a device. A production reboot action requires a supported privileged/system integration or an Android Enterprise Device Owner / DevicePolicyManager deployment. This starter intentionally does not invoke shell commands, ADB, root, or hidden APIs. Until a compliant native bridge is implemented and authorized, the UI reports reboot as unavailable and offers normal Android restart guidance.

## Add to the existing Expo app
1. Copy `src/device/` into `apps/mobile/src/device/`.
2. Install dependencies in the mobile workspace:
   `npx expo install expo-device expo-battery expo-network`
3. Add a route or navigation entry named **Device Intelligence** pointing to `DeviceDashboard`.
4. Keep environment `sandbox`, AI actions approval-controlled, wallet read-only, and mainnet deployment locked.
5. Test on a physical Android device before release.

## Future production work
- Android Enterprise enrollment and Device Owner policy
- Signed update manifest and staged OTA update flow
- Verified package/signature checks
- User-visible recovery audit log
- Accessibility, localization, and offline diagnostics

# Mobile offline milestone — implementation status

The mobile folder is a Capacitor scaffold, not a distributable APK or IPA yet.
Install root dependencies first (npm install), then cd mobile && npm install.
Run npm test in mobile to exercise the transport-independent protocol. Generate native projects with npx cap add android / ios and run npm run sync. iOS requires macOS/Xcode.

Architecture decision: retain the web administration UI, use native BLE GATT for teacher peripheral and student central, no Wi-Fi or Internet during check-in. The chosen community BLE client plugin does not implement the teacher peripheral/server role; custom native implementations using Android BluetoothGattServer and iOS CBPeripheralManager are required. Native camera permissions, geolocation permission descriptions, BLE permissions, enrollment, persistent key storage, signed receipt, packet framing/fragmentation, acknowledgement/retry, and durable local record transactions must be implemented and device-tested before release. The copied web UI still depends on HTTP for login/sync and is not wired to the mobile protocol. Do not use real student data in this scaffold.

Security: trusted teacher/student public key enrollment is mandatory; demo key generation is extractable and not a secure device-binding implementation. GPS is supporting evidence, not proof; spoofed location and relay attacks remain possible. Teacher reception time constrains challenge lifetime. Duplicate protection must be made atomic and persistent before use. Unknown or uncertain location requires review; outside is rejected by the protocol helper. No background location tracking is intended.

Acceptance: Android-to-Android, iPhone-to-Android, Android-to-iPhone and iPhone-to-iPhone with Wi-Fi/mobile data off, Bluetooth on; expired/replayed/modified packets rejected; permission-denied and poor GPS states; 20/50/100 student throughput measured; restart durability; Excel export verified. No native build or device tests executed in this delivery. No paid service or deployment authorized.

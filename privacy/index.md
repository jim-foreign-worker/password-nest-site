---
layout: default
title: Privacy Policy · 개인정보 처리방침
---

[한국어](#한국어-개인정보-처리방침) · [English](#english-privacy-policy)

## 한국어: 개인정보 처리방침

시행일: 2026년 12월 20일

Password Nest(이하 "앱")는 사용자의 개인정보를 수집하지 않습니다.

### 1. 수집하는 정보

없습니다. 앱은 회원가입이 없고 개발자가 운영하는 서버도 없습니다. 광고·분석·오류 보고 도구도 넣지 않았습니다. 인터넷은 두 가지 경우에만 씁니다. 사용자가 동기화를 켜면 사용자 본인의 iCloud 또는 Google Drive와 통신합니다(아래 3항). 그리고 "웹사이트 아이콘 받기"(기본 켜짐, 설정에서 끌 수 있음)가 켜져 있으면, 앱에 내장된 목록에 없는 사이트를 저장했을 때 그 사이트에서 아이콘 파일(favicon)만 직접 받아옵니다. 이때 그 사이트는 일반적인 웹 접속처럼 기기의 IP 주소를 알 수 있고, 사용 중인 네트워크(통신사·DNS)는 접속하는 사이트 이름을 알 수 있습니다. 다만 아이디·비밀번호 등 보관함 내용은 보내지 않고 개발자나 다른 서비스를 거치지 않습니다. 받은 아이콘은 기기에만 저장되며, 설정을 끄면 지워집니다.

### 2. 기기에 저장되는 정보

사용자가 입력한 로그인 정보(사이트 주소, 아이디, 비밀번호, 소셜 로그인에 쓰는 계정, OTP 키, 메모, 태그)는 사용자의 기기 안에만 저장됩니다.

- 모든 항목은 마스터 암호로 만든 키로 암호화됩니다(Argon2id, XChaCha20-Poly1305).
- 마스터 암호는 저장하지 않습니다. 개발자를 포함해 누구도 마스터 암호 없이 보관함을 열 수 없고, 잊어버린 마스터 암호를 되찾아 드릴 수 없습니다.
- 앱 데이터는 iCloud·Google 클라우드 자동 백업에서 제외됩니다.

### 3. 동기화 (선택)

사용자가 설정에서 동기화를 켠 경우에만 동작합니다.

- 보관함의 암호화된 복사본을 사용자 본인의 iCloud(Apple 기기) 또는 Google Drive(앱 전용 숨김 폴더)에 저장하고, 같은 사용자의 다른 기기와 맞춥니다.
- 파일은 기기에서 마스터 암호로 암호화된 뒤 올라가므로 Apple, Google, 개발자 누구도 내용을 읽을 수 없습니다. 사이트 주소·아이디·비밀번호·메모는 모두 암호문 안에 있고, 파일에 평문으로 남는 것은 항목 식별자·수정 시각·삭제 여부뿐입니다.
- Google Drive를 쓰면 앱은 Drive의 앱 전용 폴더(drive.appdata)에만 접근하며, 사용자의 다른 Drive 파일은 볼 수 없습니다. 연결은 설정에서 언제든 끌 수 있고, Google 계정 설정에서 권한을 취소할 수 있습니다.
- 클라우드 저장은 Apple·Google의 약관과 개인정보 처리방침을 따릅니다. 개발자는 그 파일에 접근하지 않습니다.

### 4. 생체인증 (Face ID, Touch ID, 지문, Windows Hello)

생체 정보는 운영체제가 처리하며 앱은 얼굴·지문 데이터를 받지 않습니다. 앱은 운영체제로부터 "인증 성공/실패" 결과만 받아, 기기의 보안 저장소(Keychain, Android Keystore, Windows Hello)에 보관된 잠금 해제 키를 사용합니다.

### 5. 백업과 내보내기 파일

사용자가 직접 "백업 파일 저장"이나 "CSV·엑셀로 내보내기"를 선택할 때만 파일이 만들어지고, 사용자가 고른 위치에 저장됩니다.

- 백업 파일은 암호화되어 있으며 마스터 암호로만 열립니다.
- CSV·엑셀 파일은 암호화되지 않습니다. 앱은 저장 전에 이를 경고합니다. 파일의 보관과 삭제는 사용자의 책임입니다.

### 6. 클립보드

복사한 비밀번호는 60초 후 클립보드에서 지웁니다. 운영체제가 지원하는 경우 다른 기기와의 클립보드 공유, 클립보드 기록에 남지 않도록 표시합니다.

### 7. 제3자 제공 및 위탁

없습니다. 동기화를 켠 경우 암호화된 파일이 사용자 본인의 iCloud 또는 Google Drive에 저장될 뿐, 개발자가 정보를 제공하거나 처리를 맡기지 않습니다.

### 8. 아동의 개인정보

앱은 어떤 개인정보도 수집하지 않으므로 아동의 개인정보도 수집하지 않습니다.

### 9. 변경

이 방침이 바뀌면 앱 업데이트 안내와 이 페이지에 알립니다. 나중에 개발자가 운영하는 서버(예: 회사 계정 공유)를 추가하게 되면, 그 기능을 켜기 전에 바뀐 방침을 먼저 알리고 동의를 받습니다.

### 10. 문의

{{ site.contact_email }}

---

## English: Privacy Policy

Effective: December 20, 2026

Password Nest ("the app") does not collect personal information.

1. **What we collect:** nothing. There is no account, no server run by the developer, and no advertising, analytics or crash-reporting SDK. The app uses the network in two cases only: when you turn on sync, to reach your own iCloud or Google Drive; and, while "Download website icons" is on (on by default; you can turn it off in Settings), to fetch the icon file (favicon) of a saved site that is not on the app's built-in list, directly from that site. Like any web visit, that site can see your device's IP address, and your network (ISP, DNS) can see which site names are contacted; no usernames, passwords or other vault contents are sent, and no developer or third-party service is involved. Fetched icons stay on your device and are deleted when you turn the setting off.
2. **What stays on your device:** the logins you enter (site addresses, usernames, passwords, the account you use for social logins, OTP secrets, notes, tags) are stored only on your device, encrypted with a key derived from your master password (Argon2id, XChaCha20-Poly1305). The master password is never stored; nobody, including the developer, can open your vault or recover a forgotten master password. App data is excluded from iCloud and Google cloud backups.
3. **Sync (optional):** when you turn it on, an encrypted copy of your vault is stored in your own iCloud (Apple devices) or in the app's hidden folder of your Google Drive (drive.appdata scope only) and matched with your other devices. It is encrypted on your device with your master password, so Apple, Google and the developer cannot read it; only item ids, modification times and deletion flags are in plain form. You can turn sync off at any time and revoke Google access in your Google account settings.
4. **Biometrics:** Face ID, Touch ID, fingerprint and Windows Hello are handled by the operating system. The app never receives face or fingerprint data, only whether authentication succeeded.
5. **Backup and export files:** created only when you choose to, at a location you pick. Backups are encrypted. CSV and Excel exports are not encrypted; the app warns you before saving them.
6. **Clipboard:** copied passwords are cleared after 60 seconds and, where the OS allows, kept out of clipboard history and cross-device clipboard sharing.
7. **Sharing with third parties:** none. With sync on, encrypted files are kept in your own iCloud or Google Drive; the developer neither shares nor processes your data.
8. **Children:** no personal information is collected from anyone, including children.
9. **Changes:** announced in an app update and on this page. If a developer-run server (e.g. company sharing) is added later, you will be told and asked for consent before it is turned on.
10. **Contact:** {{ site.contact_email }}

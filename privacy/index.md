---
layout: default
title: Privacy Policy · 개인정보 처리방침
---

[한국어](#한국어-개인정보-처리방침) · [English](#english-privacy-policy)

## 한국어: 개인정보 처리방침

시행일: 2026년 12월 25일

공유 그룹을 쓰지 않으면 Password Nest(이하 "앱")는 개인정보를 수집하지 않습니다. 공유 그룹을 켜면 그룹을 운영하는 데 필요한 최소한의 정보가 개발자가 운영하는 서버에 저장됩니다(아래 4항). 공유 그룹은 버전 1.1.0부터 있습니다.

### 1. 수집하는 정보

공유 그룹을 켜지 않으면 없습니다. 회원가입이 없고, 광고·분석·오류 보고 도구도 넣지 않았습니다. 개발자가 운영하는 서버는 공유 그룹에만 쓰이며, 공유를 켜지 않으면 연결하지 않습니다. 인터넷은 세 가지 경우에만 씁니다. 공유 그룹에 동의하면 공유 서버와 통신합니다(아래 4항). 사용자가 동기화를 켜면 사용자 본인의 iCloud 또는 Google Drive와 통신합니다(아래 3항). 그리고 "웹사이트 아이콘 받기"(기본 켜짐, 설정에서 끌 수 있음)가 켜져 있으면, 앱에 내장된 목록에 없는 사이트를 저장했을 때 그 사이트에서 아이콘 파일(favicon)만 직접 받아옵니다. 이때 그 사이트는 일반적인 웹 접속처럼 기기의 IP 주소를 알 수 있고, 사용 중인 네트워크(통신사·DNS)는 접속하는 사이트 이름을 알 수 있습니다. 다만 아이디·비밀번호 등 보관함 내용은 보내지 않고 개발자나 다른 서비스를 거치지 않습니다. 받은 아이콘은 기기에만 저장되며, 설정을 끄면 지워집니다.

### 2. 기기에 저장되는 정보

사용자가 입력한 로그인 정보(사이트 주소, 아이디, 비밀번호, 소셜 로그인에 쓰는 계정, OTP 키, 메모, 태그)는 사용자의 기기 안에만 저장됩니다. 사용자가 동기화를 켜거나 공유 그룹에 넣은 것은 아래 3항과 4항을 따릅니다.

- 모든 항목은 마스터 암호로 만든 키로 암호화됩니다(Argon2id, XChaCha20-Poly1305).
- 마스터 암호는 저장하지 않습니다. 개발자를 포함해 누구도 마스터 암호 없이 보관함을 열 수 없고, 잊어버린 마스터 암호를 되찾아 드릴 수 없습니다.
- 앱 데이터는 iCloud·Google 클라우드 자동 백업에서 제외됩니다.

### 3. 동기화 (선택)

사용자가 설정에서 동기화를 켠 경우에만 동작합니다.

- 보관함의 암호화된 복사본을 사용자 본인의 iCloud(Apple 기기) 또는 Google Drive(앱 전용 숨김 폴더)에 저장하고, 같은 사용자의 다른 기기와 맞춥니다.
- 파일은 기기에서 마스터 암호로 암호화된 뒤 올라가므로 Apple, Google, 개발자 누구도 내용을 읽을 수 없습니다. 사이트 주소·아이디·비밀번호·메모는 모두 암호문 안에 있고, 파일에 평문으로 남는 것은 항목 식별자·수정 시각·삭제 여부뿐입니다.
- Google Drive를 쓰면 앱은 Drive의 앱 전용 폴더(drive.appdata)에만 접근하며, 사용자의 다른 Drive 파일은 볼 수 없습니다. 연결은 설정에서 언제든 끌 수 있고, Google 계정 설정에서 권한을 취소할 수 있습니다.
- 클라우드 저장은 Apple·Google의 약관과 개인정보 처리방침을 따릅니다. 개발자는 그 파일에 접근하지 않습니다.

### 4. 공유 그룹 (선택)

설정의 "공유 그룹"에서 안내를 읽고 동의한 경우에만 동작합니다.

- **읽을 수 없게 저장하는 것:** 그룹 이름, 멤버가 정한 이름, 그룹에 넣은 로그인 정보는 기기에서 암호화한 뒤 서버에 저장합니다. 열쇠는 멤버의 기기에만 있어 개발자와 서버 업체는 내용을 읽을 수 없습니다.
- **서버가 알 수 있는 것:** 무작위로 만든 계정 번호와 공개 열쇠, 속한 그룹과 권한, 로그인의 개수와 크기, 바뀐 시각. 접속할 때 IP 주소가 전달됩니다. 이름, 이메일, 전화번호는 받지 않습니다.
- **쓰는 목적:** 그룹 공유 기능을 제공하고 과도한 요청을 막는 데만 씁니다. 광고나 분석에 쓰지 않습니다.
- **보관 기간:** 그룹에서 나가면 멤버 정보를 90일 뒤 지웁니다. 그룹이 삭제되면 로그인 정보는 바로, 나머지 기록은 90일 뒤 지웁니다. 쓰지 않은 초대는 만료되고 7일 뒤 지웁니다.
- **삭제:** 모든 그룹에서 나온 뒤 앱의 "내 공유 정보 삭제"로 계정 번호에 연결된 멤버 기록을 바로 지울 수 있습니다. 남이 관리하는 그룹에는 그 그룹이 삭제될 때까지 참여 기록(계정 번호와 암호화된 이름)과 넣었던 로그인이 남습니다. 앱을 쓸 수 없으면 아래 11항의 이메일로 요청해 주세요.
- **다른 멤버:** 그룹에 넣은 로그인은 그 그룹의 멤버가 볼 수 있습니다. 멤버를 내보내도 이미 본 내용은 되돌릴 수 없습니다.
- **카메라:** 초대 QR 코드를 찍을 때만 쓰며 영상을 저장하거나 보내지 않습니다.

### 5. 생체인증 (Face ID, Touch ID, 지문, Windows Hello)

생체 정보는 운영체제가 처리하며 앱은 얼굴·지문 데이터를 받지 않습니다. 앱은 운영체제로부터 "인증 성공/실패" 결과만 받아, 기기의 보안 저장소(Keychain, Android Keystore, Windows Hello)에 보관된 잠금 해제 키를 사용합니다.

### 6. 백업과 내보내기 파일

사용자가 직접 "백업 파일 저장"이나 "CSV·엑셀로 내보내기"를 선택할 때만 파일이 만들어지고, 사용자가 고른 위치에 저장됩니다.

- 백업 파일은 암호화되어 있으며 마스터 암호로만 열립니다.
- CSV·엑셀 파일은 암호화되지 않습니다. 앱은 저장 전에 이를 경고합니다. 파일의 보관과 삭제는 사용자의 책임입니다.

### 7. 클립보드

복사한 비밀번호는 60초 후 클립보드에서 지웁니다. 운영체제가 지원하는 경우 다른 기기와의 클립보드 공유, 클립보드 기록에 남지 않도록 표시합니다.

### 8. 제3자 제공 및 위탁

제3자에게 제공하지 않습니다. 동기화를 켜면 암호화된 파일이 사용자 본인의 iCloud 또는 Google Drive에 저장됩니다. 공유 그룹의 데이터는 Cloudflare, Inc.(미국)의 서버에 보관을 맡깁니다. 서버는 한국 밖에 있을 수 있고, 로그인 정보는 암호화된 상태로만 보관됩니다.

### 9. 아동의 개인정보

앱은 아동을 대상으로 하지 않으며 나이를 묻지 않습니다. 공유 그룹을 쓰지 않으면 누구의 개인정보도 수집하지 않습니다.

### 10. 변경

이 방침이 바뀌면 앱 업데이트 안내와 이 페이지에 알립니다. 새로 수집하는 정보가 생기면 그 기능을 켜기 전에 먼저 알리고 동의를 받습니다.

### 11. 문의

{{ site.contact_email }}

---

## English: Privacy Policy

Effective: December 25, 2026

Unless you use sharing groups, Password Nest ("the app") does not collect personal information. If you turn sharing groups on, the minimum needed to run them is kept on a server run by the developer (see 4). Sharing groups are available from version 1.1.0.

1. **What we collect:** nothing, unless you turn on sharing groups. There is no sign-up and no advertising, analytics or crash-reporting SDK. The developer's server is used only for sharing groups and is not contacted otherwise. The app uses the network in three cases only: once you agree to sharing groups, to reach the sharing server (see 4); when you turn on sync, to reach your own iCloud or Google Drive; and, while "Download website icons" is on (on by default; you can turn it off in Settings), to fetch the icon file (favicon) of a saved site that is not on the app's built-in list, directly from that site. Like any web visit, that site can see your device's IP address, and your network (ISP, DNS) can see which site names are contacted; no usernames, passwords or other vault contents are sent to it, and no developer or third-party service is involved. Fetched icons stay on your device and are deleted when you turn the setting off.
2. **What stays on your device:** the logins you enter (site addresses, usernames, passwords, the account you use for social logins, OTP secrets, notes, tags) are stored only on your device (except what you sync or put in a sharing group, see 3 and 4), encrypted with a key derived from your master password (Argon2id, XChaCha20-Poly1305). The master password is never stored; nobody, including the developer, can open your vault or recover a forgotten master password. App data is excluded from iCloud and Google cloud backups.
3. **Sync (optional):** when you turn it on, an encrypted copy of your vault is stored in your own iCloud (Apple devices) or in the app's hidden folder of your Google Drive (drive.appdata scope only) and matched with your other devices. It is encrypted on your device with your master password, so Apple, Google and the developer cannot read it; only item ids, modification times and deletion flags are in plain form. You can turn sync off at any time and revoke Google access in your Google account settings.
4. **Sharing groups (optional):** off until you read the notice and agree. Group names, member names and the logins you put in a group are encrypted on your device; only members hold the keys, so neither the developer nor the hosting company can read them. The server keeps a random account number and public keys, your groups and roles, the number and size of logins and when they changed, and receives your IP address when you connect. We do not ask for your name, email or phone number. This is used only to run sharing and prevent abuse, never for ads or analytics. Your membership record is erased 90 days after you leave a group; when a group is deleted, its logins are erased at once and the rest after 90 days; unused invites are erased 7 days after they expire. After leaving all groups you can erase your membership records with "Delete my sharing data" in the app, or write to us (see 11) if you no longer have the app; in groups run by others, your past entries (account number, encrypted name) and the logins you added stay until that group is deleted. Members can see what you put in a group, and removing a member cannot take back what they already saw. The camera is used only to scan invite QR codes; no images are stored or sent.
5. **Biometrics:** Face ID, Touch ID, fingerprint and Windows Hello are handled by the operating system. The app never receives face or fingerprint data, only whether authentication succeeded.
6. **Backup and export files:** created only when you choose to, at a location you pick. Backups are encrypted. CSV and Excel exports are not encrypted; the app warns you before saving them.
7. **Clipboard:** copied passwords are cleared after 60 seconds and, where the OS allows, kept out of clipboard history and cross-device clipboard sharing.
8. **Third parties:** we do not give your data to anyone. With sync on, encrypted files are kept in your own iCloud or Google Drive. Sharing group data is hosted for us by Cloudflare, Inc. (USA) and may be stored outside your country; logins are only ever stored encrypted.
9. **Children:** the app is not directed at children and does not ask for age. Unless sharing groups are used, no personal information is collected from anyone.
10. **Changes:** announced in an app update and on this page. If we ever need new information, you will be told and asked for consent before that feature is turned on.
11. **Contact:** {{ site.contact_email }}

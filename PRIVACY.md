# Desktop Planner 개인정보처리방침 / Privacy Policy

최종 수정일 / Last updated: 2026-12-01

## 한국어

Desktop Planner(이하 "앱")는 Windows 바탕화면에서 쓰는 개인용 플래너입니다. 앱은 개발자가 운영하는 서버가 없으며, 사용자의 정보를 개발자나 제3자에게 보내지 않습니다.

**저장하는 정보**
- 할 일, 고정 루틴, 체크 기록, 설정은 사용자 컴퓨터의 `%APPDATA%\desktop-planner\planner-data.json`에만 저장됩니다.

**Google 캘린더 연동 (선택)**
- 사용자가 "Google로 로그인"을 누른 경우에만, Google 캘린더 권한(`calendar.readonly`: 캘린더 목록·일정 보기, `calendar.events`: 일정 등록·삭제)과 이메일 주소를 요청합니다.
- 받은 일정은 앱 화면에 표시하는 용도로만 쓰며, 사용자 컴퓨터에만 임시 저장(캐시)됩니다.
- 일정은 **사용자가 앱의 달력 화면에서 직접 등록·수정하거나 삭제를 눌렀을 때만** 사용자의 Google 캘린더에 만들거나 고치거나 지웁니다. 그 밖의 일정은 수정·삭제하지 않습니다.
- 로그인 토큰은 Windows 암호화(DPAPI)로 사용자 컴퓨터에만 저장됩니다.

**데이터 보호 방식**
- **전송 구간 암호화:** Google과의 모든 통신(로그인, 일정 읽기·쓰기, 권한 취소)은 HTTPS(TLS)로만 이루어집니다. 개발자 서버가 없어서 데이터가 거쳐 가는 중간 지점도 없습니다.
- **안전한 로그인:** OAuth 2.0 표준 방식에 PKCE(S256)와 state 값 확인을 함께 써서, 로그인 응답을 가로채거나 위조할 수 없게 합니다. 로그인 결과는 사용자 컴퓨터 안(127.0.0.1)으로만 돌아오며, 앱은 Google 비밀번호를 보거나 저장하지 않습니다.
- **토큰 암호화:** 다시 로그인하지 않아도 되게 하는 갱신 토큰은 Windows DPAPI로 암호화해 저장하므로, 같은 PC의 같은 Windows 사용자 계정에서만 풀 수 있습니다. 짧게 쓰이는 접근 토큰은 파일에 저장하지 않고 앱이 실행되는 동안 메모리에만 둡니다.
- **최소 데이터:** Google에서 일정을 받을 때 화면에 필요한 항목(제목, 시작·종료 시간, 상태, 내가 주최자인지 여부)만 요청합니다. 참석자, 설명, 장소 같은 다른 정보는 받지 않습니다.
- **저장 위치 보호:** 받은 일정과 토큰은 Windows 사용자 프로필 폴더(%APPDATA%)에만 저장되어, 기본 설정에서는 같은 PC의 다른 Windows 사용자가 열 수 없습니다.
- **투명성:** 앱의 소스 코드는 전부 공개되어 있어 위 보호 방식이 실제로 그렇게 동작하는지 누구나 확인할 수 있습니다. 보안 문제를 발견하면 아래 문의처로 알려 주세요.
- 일정을 개발자나 제3자에게 전송하지 않습니다.
- 설정의 "연결 해제"를 누르면 토큰이 삭제되고 Google 쪽 권한도 취소됩니다. [Google 계정 권한 페이지](https://myaccount.google.com/permissions)에서도 언제든 취소할 수 있습니다.

**iCal 주소 연동 (선택)**
- 사용자가 입력한 iCal 주소에서 일정을 내려받아 표시하며, 주소는 사용자 컴퓨터에만 저장됩니다.

**Google API 서비스 사용자 데이터 정책 준수**
Desktop Planner가 Google API로부터 받은 정보를 사용하고 다른 앱으로 전송하는 방식은 제한적 사용(Limited Use) 요구사항을 포함한 [Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy)을 준수합니다.

**문의**: [GitHub Issues](https://github.com/bylhn/desktop-planner/issues)

## English

Desktop Planner ("the app") is a personal planner for the Windows desktop. The app has no developer-run servers and does not send your information to the developer or any third party.

**Data stored**
- To-dos, routines, completion history and settings are stored only on your computer in `%APPDATA%\desktop-planner\planner-data.json`.

**Google Calendar (optional)**
- Only when you click "Sign in with Google", the app requests Google Calendar access (`calendar.readonly`: view calendars and events; `calendar.events`: add, edit and delete events) and your email address.
- Events are used only to display them in the app and are cached only on your computer.
- The app creates, changes or deletes an event in your Google Calendar **only when you add it, edit it or click delete in the app's Month view**. It never changes any other events.
- Sign-in tokens are stored only on your computer, encrypted with Windows DPAPI.

**How your data is protected**
- **Encryption in transit:** All communication with Google (sign-in, reading and writing events, revoking access) happens only over HTTPS (TLS). There is no developer server, so there is no intermediate point the data passes through.
- **Secure sign-in:** Sign-in uses standard OAuth 2.0 with PKCE (S256) and a verified state value, so the sign-in response cannot be intercepted or forged. The result returns only to your own computer (127.0.0.1), and the app never sees or stores your Google password.
- **Token encryption:** The refresh token is stored encrypted with Windows DPAPI, so it can only be decrypted by the same Windows user account on the same PC. Short-lived access tokens are never written to disk; they are kept in memory only while the app runs.
- **Data minimization:** When fetching events, the app requests only the fields it displays (title, start and end time, status, and whether you are the organizer). Attendees, descriptions, locations and other details are not requested.
- **Protected storage location:** Cached events and tokens are stored only in your Windows user profile folder (%APPDATA%), which other Windows users on the same PC cannot open under default settings.
- **Transparency:** The app is fully open source, so anyone can check that these protections work as described. If you find a security issue, please report it via the contact below.
- Your events are never sent to the developer or any third party.
- "Disconnect" in Settings deletes the token and revokes access. You can also revoke it any time at [Google Account permissions](https://myaccount.google.com/permissions).

**iCal links (optional)**
- Events are downloaded from the iCal links you enter; the links are stored only on your computer.

**Google API Services User Data Policy**
Desktop Planner's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

**Contact**: [GitHub Issues](https://github.com/bylhn/desktop-planner/issues)

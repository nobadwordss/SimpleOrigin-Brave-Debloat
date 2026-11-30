# Simple Origin — Brave Debloat

**일반 Brave를 클릭 한 번으로 깔끔하고 조용하게. 바이너리 패치 없이 공식 정책만 사용합니다.**

[English](./README.md) | [한국어](./README.ko.md)

![License](https://img.shields.io/badge/license-MIT-97CA00?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4?style=flat-square)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=flat-square)
![Latest Release](https://img.shields.io/github/v/release/nobadwordss/SimpleOrigin-Brave-Debloat?display_name=tag&style=flat-square)
![Repo Stars](https://img.shields.io/github/stars/nobadwordss/SimpleOrigin-Brave-Debloat?style=flat-square)

![Simple Origin 스크린샷](./simpleorigin.png)

- **프리셋 고르고, 적용 누르고, Brave 재시작.** 지갑, 리워드, VPN, Leo AI, 뉴스 같은 부가 기능을 몇 초 만에 끌 수 있습니다.
- **Brave/Chromium 공식 관리 정책만 사용합니다.** Brave 파일을 건드리지 않으니 브라우저 업데이트도 그대로 됩니다.
- **언제든 되돌릴 수 있습니다.** 버튼 하나로 이 도구가 쓴 정책을 전부 지웁니다.

## 빠른 시작

**PowerShell을 관리자 권한으로** 열고 실행하세요.

```powershell
irm https://raw.githubusercontent.com/nobadwordss/SimpleOrigin-Brave-Debloat/main/SimpleOrigin.ps1 | iex
```

프리셋을 고르고 **Apply**를 누른 뒤 Brave를 재시작하면 끝입니다.

### 스크립트를 먼저 읽어보고 싶다면 (신중한 분께 추천)

관리자 권한으로 원격 코드를 실행하는 건 한 번 더 확인할 가치가 있습니다. 내려받고, 읽어보고, 실행하세요.

```powershell
# 1. 내려받기
irm https://raw.githubusercontent.com/nobadwordss/SimpleOrigin-Brave-Debloat/main/SimpleOrigin.ps1 -OutFile SimpleOrigin.ps1

# 2. 읽어보기
notepad .\SimpleOrigin.ps1

# 3. 실행 (같은 폴더의 관리자 PowerShell에서)
powershell -ExecutionPolicy Bypass -File .\SimpleOrigin.ps1
```

**특정 버전**을 쓰려면 1단계의 `main`을 `0.6.0` 같은 릴리스 태그로 바꾸세요. [릴리스](https://github.com/nobadwordss/SimpleOrigin-Brave-Debloat/releases)와 [변경 기록](./CHANGELOG.md)을 참고하세요.

> 한 줄 실행은 항상 최신 `main` 빌드를 실행합니다. 메모리에서 바로 실행되면 `%TEMP%\SimpleOrigin-Brave-Debloat\`에 사본을 저장하고 그 파일로 다시 실행해서, 일부 Windows 환경의 인코딩 문제를 피합니다.

## 프리셋

| 프리셋 | 이런 분께 |
|---|---|
| **Origin — Recommended** | 대부분의 사용자. 관리 정책으로 가능한 범위에서 Brave Origin에 가장 가까운 정리. |
| **Origin + Hardening** | 정리에 실용적인 개인정보 보호 강화까지. |
| **Hardening** | 부가 기능은 그대로 두고 텔레메트리·네트워크 개인정보 보호만 강화. |
| **Custom** | 항목을 하나하나 직접 선택. |

DNS-over-HTTPS 프리셋(Cloudflare, Cloudflare Security/Family, Quad9, Google, NextDNS 공용 또는 내 프로필), 설정 가져오기/내보내기, 아무것도 쓰지 않고 체크만 모두 해제하는 **Clear Checks** 버튼도 있습니다.

## 전부 되돌리기

**Reset Managed Policies**를 누르면 이 도구가 건드린 Brave 정책 값을 HKCU와 HKLM 양쪽에서 모두 지웁니다. 그다음 Brave를 재시작하세요.

지금 적용된 정책은 `brave://policy`에서 확인할 수 있습니다.

## 작동 방식

이 도구는 Windows 레지스트리에 Brave 정책 값을 씁니다.

- `HKCU\SOFTWARE\Policies\BraveSoftware\Brave`: **사용자 범위, 개인 PC에 권장**
- `HKLM\SOFTWARE\Policies\BraveSoftware\Brave`: 컴퓨터 범위, 이 PC의 모든 사용자에게 적용

**Apply**를 누르면 선택한 범위가 기준이 됩니다. 선택한 값을 그 범위에 쓰고, 다른 범위에 있는 같은 키는 지워서 HKCU/HKLM 값이 섞여 화면과 다르게 동작하는 일을 막습니다.

Brave 파일은 **수정하지 않으며**, 별도로 나온 공식 Brave Origin 빌드도 **아닙니다**. 문서화된 정책 범위 안에서 일반 Brave를 그 경험에 최대한 가깝게 만드는 도구입니다.

## 자주 묻는 질문

**왜 관리자 권한이 필요한가요?**
Brave 정책 키는 HKCU 아래에서도 제한된 레지스트리 권한을 물려받을 수 있습니다. 확실하게 쓰려면 관리자 권한이 필요합니다. UAC 창에서 거부하면 아무것도 바꾸지 않고 종료합니다.

**Brave에 "조직에서 관리" 표시가 떠요. 정상인가요?**
네. 정책이 하나라도 설정되면 Brave가 이렇게 표시합니다. **Reset Managed Policies**를 누르면 사라집니다.

**왜 "Shields 끄기" 스위치는 없나요?**
Brave의 Shields 정책은 사이트별 목록으로만 동작하고, 전체를 켜고 끄는 정책은 없습니다. 이 프로젝트는 실제로 동작하지 않는 스위치를 넣지 않습니다. 사이트별 Shields 목록 편집기는 로드맵에 있습니다.

**왜 일부 항목은 추천 프리셋에 없나요?**
세이프 브라우징, 비밀번호 관리자, 자동 완성, 로그인/동기화, 시크릿 모드, 인쇄, 개발자 도구를 끄는 정책은 평소 사용을 망가뜨릴 수 있습니다. **Custom**에서는 쓸 수 있지만 프리셋에서는 뺐습니다.

**macOS나 Linux에서도 되나요?**
아직은 Windows 10/11 전용입니다.

## 문제 해결

- **설정이 적용되지 않아요.** Brave를 완전히 종료했다가 다시 켠 뒤 `brave://policy`를 확인하세요. 정책 지원 여부는 Brave 버전에 따라 다릅니다. 지원하지 않는 키는 무시되고, 일부 Brave 전용 정책은 최신 버전이 필요합니다.
- **"이 시스템에서 스크립트를 실행할 수 없으므로…" 오류가 나요.** 위의 한 줄 실행이나, 먼저 읽어보기 방법의 `-ExecutionPolicy Bypass -File` 명령을 쓰세요.
- **글자가 깨지거나 구문 오류가 나요.** 스크립트가 파일에서 실행되도록 먼저 읽어보기 방법을 쓰세요.

## 기여하기

이슈와 풀 리퀘스트를 환영합니다.

소스는 `src/`에 있고 `SimpleOrigin.ps1`은 여기서 생성됩니다. `src/`를 고친 뒤 `.\Compile.ps1`을 실행하고 두 파일을 함께 커밋하세요. CI가 둘이 일치하는지 확인합니다.

## 로드맵

- HKCU와 HKLM 값이 다를 때 더 명확하게 알려주기
- 사이트별 Brave Shields 목록 편집기
- 정책별 최소 Brave 버전 안내
- 관리 정책이 없는 Brave 설정을 위한 선택형 **실험** 기능

## 라이선스

[MIT](./LICENSE)

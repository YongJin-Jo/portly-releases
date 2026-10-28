# Portly 배포 저장소

[Portly](https://github.com/YongJin-Jo/portly-releases/releases/latest) 의 설치 파일과 자동 업데이트 목록만 호스팅하는 저장소입니다. 소스 코드는 포함되어 있지 않습니다.

## 설치

[Releases](https://github.com/YongJin-Jo/portly-releases/releases/latest) 에서 최신 `Portly-x.y.z.dmg` 를 내려받아 엽니다. Portly 를 Applications 폴더로 드래그하면 설치가 끝납니다.

설치 후에는 앱이 하루 한 번 업데이트를 자동으로 확인합니다. Portly 메뉴의 **업데이트 확인…** 으로 직접 확인할 수도 있습니다.

### 준비물

Portly 는 MTP 통신에 `libmtp` 를 사용합니다.

```sh
brew install libmtp
```

### 처음 실행할 때 경고가 뜨는 경우

현재 빌드는 Apple Developer ID 서명과 공증을 거치지 않았습니다. 처음 실행할 때 "확인되지 않은 개발자" 경고가 나오면 **시스템 설정 → 개인정보 보호 및 보안** 으로 이동해 하단의 **그래도 열기** 를 누르세요. 한 번 실행한 뒤에는 경고 없이 열리며, 이후 업데이트도 경고 없이 설치됩니다.

## 각 릴리스에 포함되는 파일

| 파일 | 설명 |
|------|------|
| `Portly-x.y.z.dmg` | 설치용 디스크 이미지 |
| `appcast.xml` | Sparkle 자동 업데이트 목록 (EdDSA 서명 포함) |

앱은 항상 `releases/latest/download/appcast.xml` 을 읽으므로 두 파일이 모든 릴리스에 함께 올라갑니다.

## 시스템 요구 사항

- macOS 14.0 이상
- Apple Silicon (arm64)

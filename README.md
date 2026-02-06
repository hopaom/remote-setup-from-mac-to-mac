# Jump Desktop Mac-to-Mac 원격 세팅 완벽 가이드

Mac에서 Mac을 원격으로 제어하기 위한 Jump Desktop 설정 가이드입니다. 로컬 MacBook에서 원격 Mac Mini(또는 다른 Mac)를 마치 바로 앞에 있는 것처럼 사용할 수 있도록 설정합니다.

---

## 목차

1. [Jump Desktop 설치](#1-jump-desktop-설치)
2. [기본 연결 설정](#2-기본-연결-설정)
3. [해상도 및 디스플레이 설정](#3-해상도-및-디스플레이-설정)
4. [재부팅 후 원격 접속 설정](#4-재부팅-후-원격-접속-설정)
5. [BetterTouchTool 제스처 설정](#5-bettertouchtool-제스처-설정)
6. [한/영 전환 동기화 설정](#6-한영-전환-동기화-설정)

---

## 1. Jump Desktop 설치

### 1-1. 로컬 MacBook (제어하는 Mac)

App Store에서 **Jump Desktop** 설치:
- https://apps.apple.com/app/jump-desktop-rdp-vnc-fluid/id524141863

또는 공식 사이트에서 다운로드:
- https://jumpdesktop.com/

### 1-2. 원격 Mac (제어받는 Mac)

**Jump Desktop Connect** 설치:
- https://jumpdesktop.com/connect/

설치 후:
1. Jump Desktop Connect 실행
2. **Jump Desktop 계정으로 로그인** (로컬과 동일한 계정)
3. 컴퓨터 이름 설정 (예: "Mac-Mini-Home")

### 1-3. 권한 설정 (원격 Mac)

원격 Mac에서 Jump Desktop Connect가 제대로 작동하려면 권한이 필요합니다.

**시스템 설정 → 개인정보 보호 및 보안 → 손쉬운 사용**:
- `Jump Desktop Connect` ✓

**시스템 설정 → 개인정보 보호 및 보안 → 화면 및 시스템 오디오 녹음**:
- `Jump Desktop Connect` ✓

---

## 2. 기본 연결 설정

### 2-1. 연결 프로토콜 선택

로컬 MacBook에서 Jump Desktop 실행 후:

1. 좌측에 원격 Mac이 표시됨 (같은 계정으로 로그인했다면 자동으로 나타남)
2. 원격 Mac을 **우클릭 → Edit**
3. **Protocol** 설정:

| 프로토콜 | 특징 | 권장 상황 |
|---------|------|----------|
| **Fluid Remote Desktop** | 가장 빠름, Mac 전용, 고품질 | Mac-to-Mac 연결 시 **권장** |
| VNC | 범용, 약간 느림 | 다양한 기기에서 접속 시 |
| RDP | Windows 전용 | Windows 원격 시 |

**Fluid Remote Desktop**을 선택하세요.

### 2-2. 네트워크 설정

같은 네트워크 내에서는 자동 연결됩니다.

**외부 네트워크에서 접속하려면:**
- Jump Desktop 계정을 통한 연결이 자동으로 릴레이됨 (추가 설정 불필요)
- 또는 공유기에서 포트포워딩 설정 (고급)

---

## 3. 해상도 및 디스플레이 설정

원격 Mac의 화면을 로컬 MacBook의 해상도에 맞추면 1:1 픽셀 매칭으로 선명하게 보입니다.

### 3-1. 연결 설정에서 해상도 설정

로컬 MacBook의 Jump Desktop에서:

1. 원격 Mac **우클릭 → Edit**
2. **Display** 탭 클릭
3. 다음과 같이 설정:

| 설정 | 권장값 | 설명 |
|------|-------|------|
| **Quality** | Best | 최고 품질 |
| **Use Retina resolution** | ✓ ON | Retina 디스플레이 지원 |
| **Match display to** | This Mac's display | 로컬 Mac 해상도에 맞춤 |

### 3-2. 해상도 일치 옵션 상세

**Match display to** 옵션:

- **This Mac's display**: 로컬 MacBook의 해상도와 동일하게 설정 (권장)
- **Remote computer's display**: 원격 Mac의 기존 해상도 유지
- **Custom**: 수동으로 해상도 지정

**"This Mac's display"**를 선택하면:
- 로컬 MacBook이 14인치 M3 (3024×1964)라면 원격 Mac도 동일한 해상도로 표시
- 1:1 픽셀 매칭으로 텍스트가 선명함
- 스크롤, 확대/축소 없이 전체 화면 사용 가능

### 3-3. Retina 설정 확인

**Use Retina resolution**이 켜져 있으면:
- 고해상도 렌더링 (선명한 텍스트와 UI)
- 네트워크 대역폭을 더 사용하지만 품질이 훨씬 좋음
- 같은 네트워크 내에서는 반드시 켜는 것을 권장

### 3-4. 전체 화면 모드

연결 후 **View → Enter Full Screen** (또는 `Cmd + Ctrl + F`)으로 전체 화면 모드 진입.

전체 화면에서 나가려면: 마우스를 화면 상단으로 이동 → 툴바 나타남 → 전체 화면 버튼 클릭

---

## 4. 재부팅 후 원격 접속 설정

원격 Mac을 재부팅한 후에도 바로 접속할 수 있도록 설정합니다.

### 4-1. FileVault 상태 확인 (중요!)

**FileVault**가 켜져 있으면 재부팅 후 디스크 암호화 해제를 위해 **물리적으로 비밀번호를 입력**해야 합니다. 원격 접속이 불가능합니다.

원격 Mac에서 확인:
```bash
fdesetup status
```

- `FileVault is Off`: 아래 설정만 하면 됨
- `FileVault is On`: 아래 옵션 중 선택 필요

### 4-2. FileVault가 꺼져 있는 경우

#### Jump Desktop Connect 자동 시작 설정

원격 Mac에서 **시스템 설정 → 일반 → 로그인 항목**:

**"로그인 시 열기"** 섹션:
- `Jump Desktop Connect` 추가

**"백그라운드에서 허용"** 섹션:
- `PhaseFive Systems` (Jump Desktop 개발사) ✓

#### 자동 로그인 설정 (선택사항)

재부팅 후 비밀번호 입력 없이 바로 데스크톱으로 진입하려면:

**시스템 설정 → 사용자 및 그룹**:
- 하단의 **"다음으로 자동 로그인"** → 사용자 선택

> ⚠️ 자동 로그인을 켜면 Touch ID와 Apple Pay가 비활성화됩니다.

### 4-3. FileVault가 켜져 있는 경우

#### 옵션 A: Authenticated Restart 사용 (보안 유지, 매번 실행 필요)

재부팅하기 전에 원격 Mac의 터미널에서:

```bash
sudo fdesetup authrestart
```

비밀번호 입력 후 재부팅되면 FileVault 잠금 화면 없이 바로 OS가 로드됩니다.

**단점**: 매 재부팅마다 이 명령을 실행해야 함

#### 옵션 B: FileVault 끄기 (편리함, 보안 감소)

원격 Mac에서 **시스템 설정 → 개인정보 보호 및 보안 → FileVault**:
- **"끄기"** 클릭
- 복호화에 시간이 걸릴 수 있음 (디스크 크기에 따라 수 시간)

복호화 완료 후 4-2의 설정 진행.

### 4-4. 재접속 가능 여부 요약

| FileVault | 자동 로그인 | 재부팅 후 원격 접속 |
|-----------|-----------|-------------------|
| OFF | ON | ✓ 즉시 가능 |
| OFF | OFF | ✓ 가능 (로그인 화면에서 원격으로 비밀번호 입력) |
| ON | - | ✗ 불가능 (`fdesetup authrestart` 사용 시에만 가능) |

---

## 5. BetterTouchTool 제스처 설정

### 5-1. 문제

macOS의 트랙패드 제스처(3-finger swipe로 데스크톱 전환 등)는 **시스템 레벨에서 가로채기** 때문에 원격으로 전달되지 않습니다. Jump Desktop뿐 아니라 모든 원격 데스크톱 앱의 공통 제한입니다.

### 5-2. 해결

**BetterTouchTool(BTT)**을 사용하여 Jump Desktop 앱에서만 3-finger swipe를 `Control + 방향키`로 변환합니다. 키보드 단축키는 원격으로 정상 전달됩니다.

### 5-3. BetterTouchTool 설치

```bash
brew install --cask bettertouchtool
```

또는 공식 사이트: https://folivora.ai/

### 5-4. BTT 권한 설정

**시스템 설정 → 개인정보 보호 및 보안 → 손쉬운 사용**:
- `BetterTouchTool` ✓

### 5-5. Jump Desktop 전용 프로필 생성

1. **BetterTouchTool** 실행
2. 좌측 상단 앱 선택 드롭다운 클릭
3. **"Select Application"** 클릭
4. 앱 목록에서 **Jump Desktop** 선택 (없으면 하단의 "Other Application"에서 선택)

이제 Jump Desktop 전용 설정을 추가할 수 있습니다.

### 5-6. 3-Finger Swipe 제스처 추가

Jump Desktop이 선택된 상태에서:

1. 좌측 **Trackpads** 섹션 클릭
2. 하단 **+ Add New Gesture** 클릭
3. **Touchpad Gesture** 선택

#### 데스크톱 왼쪽 전환 (3-Finger Swipe Left → Control + ←)

| 설정 | 값 |
|------|-----|
| **Gesture** | 3 Finger Swipe Left |
| **Action** | Send Keyboard Shortcut |
| **Shortcut** | `Control + ←` |

#### 데스크톱 오른쪽 전환 (3-Finger Swipe Right → Control + →)

| 설정 | 값 |
|------|-----|
| **Gesture** | 3 Finger Swipe Right |
| **Action** | Send Keyboard Shortcut |
| **Shortcut** | `Control + →` |

#### Mission Control (3-Finger Swipe Up → Control + ↑)

| 설정 | 값 |
|------|-----|
| **Gesture** | 3 Finger Swipe Up |
| **Action** | Send Keyboard Shortcut |
| **Shortcut** | `Control + ↑` |

#### App Exposé (3-Finger Swipe Down → Control + ↓)

| 설정 | 값 |
|------|-----|
| **Gesture** | 3 Finger Swipe Down |
| **Action** | Send Keyboard Shortcut |
| **Shortcut** | `Control + ↓` |

### 5-7. 설정 확인

설정 후 BTT의 Jump Desktop 프로필에 4개의 제스처가 등록되어 있어야 합니다:

```
Jump Desktop:
├── 3 Finger Swipe Left  → ⌃←
├── 3 Finger Swipe Right → ⌃→
├── 3 Finger Swipe Up    → ⌃↑
└── 3 Finger Swipe Down  → ⌃↓
```

### 5-8. 원격 Mac에서 단축키 확인

원격 Mac의 **시스템 설정 → 키보드 → 키보드 단축키 → Mission Control**에서 다음이 설정되어 있어야 합니다:

| 기능 | 단축키 |
|------|-------|
| Mission Control | `⌃↑` (Control + ↑) |
| 응용 프로그램 윈도우 | `⌃↓` (Control + ↓) |
| 왼쪽 Space로 이동 | `⌃←` (Control + ←) |
| 오른쪽 Space로 이동 | `⌃→` (Control + →) |

이 설정은 macOS 기본값이지만, 변경되어 있다면 위와 같이 설정하세요.

---

## 6. 한/영 전환 동기화 설정

### 6-1. 문제

Jump Desktop은 **로컬 Mac의 입력소스 상태**를 기준으로 문자를 원격에 전송합니다.

- 로컬이 영어 → 원격에 영어만 입력됨
- 로컬이 한글 → 원격에 한글만 입력됨

따라서 Caps Lock을 눌러 원격에서만 한/영 전환이 되면, 로컬과 원격의 입력소스 상태가 어긋나서 입력이 꼬입니다.

### 6-2. 해결 원리

Karabiner-Elements를 사용하여 Jump Desktop에서 Caps Lock을 누르면:

1. **로컬**: Swift 프로그램(`input-toggle`)이 직접 입력소스 변경
2. **원격**: F13 키가 Jump Desktop을 통해 전달되어 입력소스 변경

키 입력이 아닌 API 직접 호출로 로컬을 변경하므로 Jump Desktop이 가로챌 수 없습니다.

### 6-3. input-toggle 프로그램 생성 (로컬 MacBook)

#### Swift 소스 파일 생성

```bash
mkdir -p ~/bin
cat > ~/bin/InputToggle.swift << 'EOF'
import Carbon
import Foundation

func getCurrentInputSource() -> String? {
    guard let source = TISCopyCurrentKeyboardInputSource()?.takeRetainedValue(),
          let ptr = TISGetInputSourceProperty(source, kTISPropertyInputSourceID),
          let id = Unmanaged<CFString>.fromOpaque(ptr).takeUnretainedValue() as String? else {
        return nil
    }
    return id
}

func setInputSource(_ targetID: String) {
    guard let sourceList = TISCreateInputSourceList(nil, false)?.takeRetainedValue() as? [TISInputSource] else { return }
    
    for source in sourceList {
        guard let ptr = TISGetInputSourceProperty(source, kTISPropertyInputSourceID),
              let sourceID = Unmanaged<CFString>.fromOpaque(ptr).takeUnretainedValue() as String? else { continue }
        
        if sourceID == targetID {
            TISSelectInputSource(source)
            return
        }
    }
}

let current = getCurrentInputSource() ?? ""
let isEnglish = current.contains("ABC") || current.contains("US") || current.contains(".English")

if isEnglish {
    setInputSource("com.apple.inputmethod.Korean.2SetKorean")
} else {
    setInputSource("com.apple.keylayout.ABC")
}
EOF
```

#### 컴파일

```bash
swiftc ~/bin/InputToggle.swift -o ~/bin/input-toggle
```

#### 테스트

```bash
~/bin/input-toggle
```

실행할 때마다 메뉴바의 입력소스가 한/영 토글되면 성공입니다.

### 6-4. Karabiner-Elements 설치 (로컬 MacBook)

#### 설치

```bash
brew install --cask karabiner-elements
```

#### 권한 허용

**시스템 설정 → 개인정보 보호 및 보안 → 입력 모니터링**:
- `karabiner_grabber` ✓
- `karabiner_observer` ✓

### 6-5. Karabiner Complex Modification 설정

#### JSON 파일 생성

```bash
cat > ~/.config/karabiner/assets/complex_modifications/jump-desktop-sync.json << 'EOF'
{
  "title": "Jump Desktop 한/영 동기화",
  "rules": [
    {
      "description": "Jump Desktop: CapsLock → 로컬 + 원격 동시 전환",
      "manipulators": [
        {
          "type": "basic",
          "from": {
            "key_code": "caps_lock",
            "modifiers": {
              "optional": ["any"]
            }
          },
          "to": [
            {
              "shell_command": "~/bin/input-toggle"
            },
            {
              "key_code": "f13"
            }
          ],
          "conditions": [
            {
              "type": "frontmost_application_if",
              "bundle_identifiers": [
                "^com\\.p5sys\\.jump\\.mac\\.viewer$",
                "^com\\.p5sys\\.jump\\.mac\\.viewer\\.web$"
              ]
            }
          ]
        }
      ]
    },
    {
      "description": "그 외 앱: CapsLock → F18 (로컬 전환)",
      "manipulators": [
        {
          "type": "basic",
          "from": {
            "key_code": "caps_lock",
            "modifiers": {
              "optional": ["any"]
            }
          },
          "to": [
            {
              "key_code": "f18"
            }
          ],
          "conditions": [
            {
              "type": "frontmost_application_unless",
              "bundle_identifiers": [
                "^com\\.p5sys\\.jump\\.mac\\.viewer$",
                "^com\\.p5sys\\.jump\\.mac\\.viewer\\.web$"
              ]
            }
          ]
        }
      ]
    }
  ]
}
EOF
```

#### Karabiner에서 규칙 활성화

1. **Karabiner-Elements** 앱 실행
2. **Complex Modifications** 탭 클릭
3. **Add predefined rule** 클릭
4. **"Jump Desktop 한/영 동기화"** 찾기
5. 두 규칙 모두 **Enable** 클릭

### 6-6. macOS 설정 (로컬 MacBook)

#### Caps Lock ABC 전환 끄기

**시스템 설정 → 키보드 → 텍스트 입력 → 편집**:
- "Caps Lock 키로 ABC 입력 소스 전환" → **체크 해제**

#### 보조키 설정

**시스템 설정 → 키보드 → 키보드 단축키 → 보조키**:
- **Karabiner DriverKit VirtualHIDKeyboard** 선택
- Caps Lock → **작업 없음**

#### 입력소스 단축키 설정

**시스템 설정 → 키보드 → 키보드 단축키 → 입력 소스**:
- "입력 메뉴에서 다음 소스 선택" **체크** ✓
- 단축키 영역 더블클릭 → **Caps Lock** 누르기 → **F18**로 표시되면 성공

### 6-7. 원격 Mac 설정

#### 입력소스 단축키를 F13으로 설정

**시스템 설정 → 키보드 → 키보드 단축키 → 입력 소스**:
- "입력 메뉴에서 다음 소스 선택" **체크** ✓
- 단축키를 **F13**으로 설정

#### 터미널로 F13 설정 (물리 키보드에 F13이 없는 경우)

```bash
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 61 '{
    enabled = 1;
    value = {
        parameters = (65535, 105, 0);
        type = standard;
    };
}'
```

설정 후 **로그아웃 → 로그인** 필요.

### 6-8. 최종 동작 확인

| 상황 | Caps Lock 누르면 | 로컬 | 원격 |
|------|-----------------|------|------|
| Jump Desktop 활성 | input-toggle + F13 | 전환 ✓ | 전환 ✓ |
| 다른 앱 사용 중 | F18 | 전환 ✓ | - |

### 6-9. 트러블슈팅

#### Caps Lock이 아예 안 먹힘
- 시스템 설정 → 키보드 → 보조키 → "Karabiner DriverKit VirtualHIDKeyboard"에서 Caps Lock이 **"작업 없음"**인지 확인

#### 로컬에서만 전환되고 원격은 안 됨
- 원격 Mac의 입력소스 단축키가 **F13**으로 설정되어 있는지 확인

#### 원격에서만 전환되고 로컬은 안 됨
- `~/bin/input-toggle` 파일이 존재하고 실행 가능한지 확인:
  ```bash
  ls -la ~/bin/input-toggle
  ~/bin/input-toggle  # 직접 실행 테스트
  ```

#### Jump Desktop bundle identifier 확인 방법
1. **Karabiner-EventViewer** 앱 실행
2. **Frontmost Application** 탭 클릭
3. Jump Desktop 창 클릭
4. 표시되는 `bundle_identifier`가 JSON과 일치하는지 확인

일반적으로:
- App Store 버전: `com.p5sys.jump.mac.viewer`
- 직접 다운로드 버전: `com.p5sys.jump.mac.viewer.web`

---

## 부록: 유용한 단축키

### Jump Desktop 단축키

| 단축키 | 기능 |
|-------|------|
| `Cmd + Ctrl + F` | 전체 화면 전환 |
| `Cmd + Tab` (로컬) | 로컬 앱 전환 |
| `Cmd + Tab` (원격) | 원격 앱 전환 |

### 원격 Mac 제어 단축키

| 단축키 | 기능 |
|-------|------|
| `Control + ↑` | Mission Control |
| `Control + ↓` | App Exposé |
| `Control + ←` | 왼쪽 Space |
| `Control + →` | 오른쪽 Space |
| `Control + 1~9` | 해당 번호 Space로 이동 |

---

## 체크리스트

### 로컬 MacBook
- [ ] Jump Desktop 설치
- [ ] Jump Desktop 계정 로그인
- [ ] BetterTouchTool 설치 및 권한 설정
- [ ] BTT에 Jump Desktop 제스처 4개 등록
- [ ] Karabiner-Elements 설치 및 권한 설정
- [ ] `~/bin/input-toggle` 컴파일 및 테스트
- [ ] Karabiner JSON 생성 및 규칙 활성화
- [ ] Caps Lock ABC 전환 끄기
- [ ] 보조키에서 VirtualHIDKeyboard Caps Lock → 작업 없음
- [ ] 입력소스 단축키 F18 설정

### 원격 Mac
- [ ] Jump Desktop Connect 설치
- [ ] 동일한 Jump Desktop 계정 로그인
- [ ] 손쉬운 사용 권한 허용
- [ ] 화면 녹음 권한 허용
- [ ] FileVault 상태 확인 및 처리
- [ ] 로그인 항목에 Jump Desktop Connect 추가
- [ ] (선택) 자동 로그인 설정
- [ ] 입력소스 단축키 F13 설정

---

## 파일 위치 요약

| 파일 | 경로 | 설명 |
|------|------|------|
| input-toggle | `~/bin/input-toggle` | 로컬 입력소스 토글 프로그램 |
| InputToggle.swift | `~/bin/InputToggle.swift` | Swift 소스 (컴파일 후 삭제 가능) |
| Karabiner JSON | `~/.config/karabiner/assets/complex_modifications/jump-desktop-sync.json` | 한/영 동기화 규칙 |

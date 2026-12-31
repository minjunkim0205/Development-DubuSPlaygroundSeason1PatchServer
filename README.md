# DubuSPlayground 배포 관리

이 프로젝트는 Helios Launcher용 `distribution.json`을 생성하는 Dubu 작업 폴더입니다. 오픈소스 [dscalzi/Nebula](https://github.com/dscalzi/Nebula)(MIT)를 기반으로 합니다.

현재 서버 설정은 다음 기준으로 맞춰져 있습니다.

| 항목 | 값 |
| --- | --- |
| 서버 ID | `DubuSPlayground-26.2` |
| 표시 이름 | `Dubu's Playground` |
| Minecraft 버전 | `26.2` |
| 로더 | Fabric |
| Fabric Loader | `0.19.3` |
| 서버 접속 주소 | `{server_ip}:25565` |
| 파일 다운로드 주소 | `http://{server_ip}:9090/` |
| Dubu 루트 | `DubuRoot` |

## 처음 설치

새 PC에서 저장소를 받은 뒤 한 번만 진행합니다.

1. Node.js 22를 설치합니다. (`.nvmrc` 기준)
2. 프로젝트 루트에서 패키지를 설치하고 `.env`를 만듭니다.

```powershell
npm.cmd ci
Copy-Item .env.example .env
```

3. `.env`의 `ROOT`가 `DubuRoot`인지, `BASE_URL`이 실제 파일 다운로드 주소인지 확인합니다.

## 가장 자주 쓰는 명령

작업은 이 폴더에서 실행합니다.

```powershell
cd "C:\Users Files\mjk\Game\Minecraft\Java\Server\DubuSPlaygroundSeason1Project\Development-DubuSPlaygroundSeason1PatchServer"
```

모드, 설정 파일, 아이콘을 바꾼 뒤 배포 파일을 다시 만들 때:

```powershell
npm.cmd run start -- generate distro
```

TypeScript 컴파일만 확인할 때:

```powershell
npm.cmd run tsc
```

PowerShell에서 `npm`이 실행 정책 때문에 막히면 `npm.cmd`를 사용합니다.

## 중요한 파일과 폴더

```text
.
├─ .env
├─ .env.example
├─ Caddyfile
├─ run-caddy.bat
├─ caddy_windows_amd64.exe
├─ package.json
├─ src/
├─ DubuRoot/
│  ├─ distribution.json
│  ├─ meta/
│  │  └─ distrometa.json
│  ├─ repo/
│  ├─ schemas/
│  └─ servers/
│     └─ DubuSPlayground-26.2/
│        ├─ servermeta.json
│        ├─ fabricmods/
│        │  ├─ required/
│        │  ├─ optionalon/
│        │  └─ optionaloff/
│        ├─ files/
│        └─ libraries/
```

`.env`는 Dubu 실행 설정입니다. 이 파일은 `.gitignore`에 들어가 있으므로 보통 Git에 올라가지 않습니다.
만드는 방법은 [처음 설치](#처음-설치)를 참고합니다.

`src/`는 `distribution.json`을 생성하는 도구의 TypeScript 소스입니다.

`DubuRoot/distribution.json`은 Helios Launcher가 읽는 최종 배포 파일입니다.

`DubuRoot/repo/`는 Fabric Loader와 라이브러리처럼 런처가 다운로드해야 하는 파일들이 저장되는 캐시/배포 폴더입니다.

## 모드 추가 방법

Fabric 모드 `.jar` 파일은 아래 폴더 중 하나에 넣습니다.

```text
DubuRoot/servers/DubuSPlayground-26.2/fabricmods/required/
DubuRoot/servers/DubuSPlayground-26.2/fabricmods/optionalon/
DubuRoot/servers/DubuSPlayground-26.2/fabricmods/optionaloff/
```

대부분의 서버 필수 모드는 `required`에 넣으면 됩니다.

`required`는 모든 플레이어가 반드시 받는 모드입니다.

`optionalon`은 선택 모드지만 기본으로 켜져 있는 모드입니다.

`optionaloff`는 선택 모드지만 기본으로 꺼져 있는 모드입니다.

모드를 넣은 뒤 반드시 다시 생성합니다.

```powershell
npm.cmd run start -- generate distro
```

## 설정 파일 추가 방법

클라이언트에 같이 배포해야 하는 설정 파일은 `files` 폴더 안에 실제 마인크래프트 폴더 구조대로 넣습니다.

예를 들어 클라이언트의 `config/example.toml`로 들어가야 하는 파일이면:

```text
DubuRoot/servers/DubuSPlayground-26.2/files/config/example.toml
```

리소스팩을 같이 배포해야 하면:

```text
DubuRoot/servers/DubuSPlayground-26.2/files/resourcepacks/팩파일.zip
```

파일을 넣은 뒤 다시 생성합니다.

```powershell
npm.cmd run start -- generate distro
```

### `options.txt`를 최초 1회용 기본값처럼 배포하기

현재는 `options.txt`와 `config/`의 모드 설정을 기본값으로 배포합니다. `options.txt`에는 서버용으로 정한 키 설정도 들어 있습니다.
`options.txt`를 새로 가져올 때는 개인용 키 설정(`key_`로 시작하는 줄)이 섞이지 않았는지 확인합니다.

마인크래프트의 `options.txt`는 키바인딩, 그래픽 설정, 언어, 사운드 같은 개인 설정을 포함합니다.
그냥 `files/options.txt`로 배포하면 유저가 키바인딩을 바꾼 뒤에도 런처가 MD5 불일치로 다시 덮어쓸 수 있습니다.

유저가 처음 받을 기본 설정만 배포하고, 이후 유저가 바꾼 설정은 유지하려면 `options.txt`를 `untrackedFiles`로 등록합니다.

배포할 파일 위치:

```text
DubuRoot/servers/DubuSPlayground-26.2/files/options.txt
```

`DubuRoot/servers/DubuSPlayground-26.2/servermeta.json`의 최상위에 아래처럼 설정합니다.

```json
"untrackedFiles": [
  {
    "appliesTo": [
      "files"
    ],
    "patterns": [
      "options.txt",
      "config/**"
    ]
  }
]
```

이 설정을 쓰면 `options.txt`와 `config/` 안의 파일은 배포 파일 목록에는 들어가지만 MD5 추적 대상에서 제외됩니다.
즉, 최초 다운로드용 기본값으로 사용할 수 있고 유저가 이후 키바인딩을 바꿔도 다음 실행 때 강제로 원복되지 않게 할 수 있습니다.

파일 추가나 설정 변경 후에는 항상 다시 생성합니다.

```powershell
npm.cmd run start -- generate distro
```

## 서버 아이콘 추가 방법

서버 아이콘은 아래 폴더에 `.png` 또는 `.jpg`로 넣습니다.

```text
DubuRoot/servers/DubuSPlayground-26.2/server-icon.png
```

파일 이름은 꼭 `server-icon.png`일 필요는 없지만, 관리하기 쉽게 이 이름을 추천합니다.

아이콘을 넣은 뒤 다시 생성합니다.

```powershell
npm.cmd run start -- generate distro
```

정상 생성되면 `distribution.json`의 `icon` 값이 다음처럼 바뀝니다.

```text
http://{server_ip}:9090/servers/DubuSPlayground-26.2/server-icon.png
```

## 서버 메타 수정

서버 이름, 설명, 접속 주소, 자동 접속 여부는 이 파일에서 수정합니다.

```text
DubuRoot/servers/DubuSPlayground-26.2/servermeta.json
```

현재 핵심 값:

```json
{
  "meta": {
    "name": "Dubu's Playground",
    "description": "DubuSPlayground Minecraft 26.2 Fabric server",
    "address": "{server_ip}:25565",
    "mainServer": true,
    "autoconnect": true
  },
  "fabric": {
    "version": "0.19.3"
  }
}
```

수정한 뒤 다시 생성합니다.

```powershell
npm.cmd run start -- generate distro
```

## RSS와 공지

RSS는 런처에 뉴스/공지 목록을 띄우는 용도입니다.

현재는 사용하지 않도록 비워져 있습니다.

```text
DubuRoot/meta/distrometa.json
```

공지 사이트나 RSS 피드가 생기면 `rss`에 주소를 넣으면 됩니다.

```json
{
  "meta": {
    "rss": "https://example.com/rss.xml"
  }
}
```

## 웹서버에 올려야 하는 것

`BASE_URL`이 `http://{server_ip}:9090/`이므로, 웹서버의 루트 경로가 `DubuRoot` 내용을 그대로 제공해야 합니다.

즉 브라우저에서 아래 주소들이 접근 가능해야 합니다.

```text
http://{server_ip}:9090/distribution.json
http://{server_ip}:9090/repo/...
http://{server_ip}:9090/servers/DubuSPlayground-26.2/...
```

이 PC에서 Caddy를 실행하면 `DubuRoot`를 바로 제공하므로 따로 업로드할 필요가 없습니다.

다른 PC의 웹서버로 운영할 때만 `DubuRoot` 폴더 안의 아래 내용을 올립니다.

```text
DubuRoot/distribution.json
DubuRoot/repo/
DubuRoot/servers/
```

`schemas`와 `meta`는 런처 다운로드에는 보통 필요하지 않지만, 서버 관리용으로 같이 백업해두면 좋습니다.

### Caddy로 웹서버 실행

이 프로젝트는 Python 웹서버를 쓰지 않고 Caddy로 `DubuRoot`를 그대로 제공합니다.

저장소 루트의 `Caddyfile`은 아래처럼 `DubuRoot`를 웹 루트로 잡습니다.

```caddyfile
:9090 {
	root * ./DubuRoot
	file_server
}
```

프로젝트 루트에서 실행합니다.

```powershell
.\run-caddy.bat
```

저장소에 있는 `caddy_windows_amd64.exe`를 사용하므로 Caddy를 따로 설치하지 않아도 됩니다.

실행한 뒤 같은 PC의 브라우저에서 아래 주소로 확인합니다.

```text
http://localhost:9090/distribution.json
```

## 새 배포 반영 순서

1. 모드나 설정 파일을 원하는 폴더에 넣습니다.
2. 아래 명령으로 `distribution.json`을 다시 생성합니다.

```powershell
npm.cmd run start -- generate distro
```

3. 이 PC에서 Caddy로 운영하면 실행 중인지만 확인합니다. 다른 PC의 웹서버로 운영하면 `DubuRoot` 안의 변경된 파일을 업로드합니다.
4. 브라우저에서 `http://{server_ip}:9090/distribution.json`이 열리는지 확인합니다.
5. Helios Launcher에서 서버 목록과 다운로드가 정상인지 확인합니다.

## 자주 나는 문제

### `icon`이 `null`로 나옴

서버 폴더에 `.png` 또는 `.jpg` 아이콘이 없다는 뜻입니다.

```text
DubuRoot/servers/DubuSPlayground-26.2/server-icon.png
```

위치에 아이콘을 넣고 다시 생성합니다.

### 모드를 넣었는데 런처가 안 받음

`generate distro`를 다시 실행했는지 확인합니다.

모드 파일이 `fabricmods/required`, `fabricmods/optionalon`, `fabricmods/optionaloff` 중 하나에 들어갔는지 확인합니다.

다른 PC의 웹서버로 운영한다면 변경된 `distribution.json`과 모드 파일이 같이 올라갔는지 확인합니다.

### 다운로드가 실패함

`distribution.json` 안의 URL이 실제로 열리는지 브라우저에서 확인합니다.

예:

```text
http://{server_ip}:9090/repo/lib/net/fabricmc/fabric-loader/0.19.3/fabric-loader-0.19.3.jar
```

안 열리면 Caddy가 실행 중인지, 웹서버 루트가 `DubuRoot`인지 확인합니다. 다른 PC의 웹서버로 운영한다면 파일 업로드가 빠졌는지도 확인합니다.

### `npm`이 PowerShell에서 막힘

이 프로젝트에서는 `npm.cmd`를 사용합니다.

```powershell
npm.cmd run start -- generate distro
```

### Fabric 버전을 바꾸고 싶음

`servermeta.json`의 Fabric 버전을 바꿉니다.

```json
"fabric": {
  "version": "0.19.3"
}
```

그 다음 다시 생성하면 새 버전 파일을 자동으로 받습니다.

```powershell
npm.cmd run start -- generate distro
```

같은 버전의 파일을 새로 받고 싶으면 `DubuRoot/repo/`에서 해당 버전 파일을 지운 뒤 다시 생성합니다.
`--invalidateCache` 옵션은 Forge에만 적용되며 Fabric에는 효과가 없습니다.

## 모드 업데이트 방법

1. 모드 폴더에서 이전 버전 `.jar`를 지웁니다. 남겨 두면 이전 버전과 새 버전이 함께 배포됩니다.
2. 새 버전 `.jar`를 같은 폴더에 넣습니다.
3. `distribution.json`을 다시 생성합니다.

```powershell
npm.cmd run start -- generate distro
```

모드 파일만 교체하고 끝내면 안 됩니다. Dubu가 파일 크기와 MD5를 기록하기 때문에, JSON이 오래되면 런처 다운로드 검증이 실패할 수 있습니다.

# knitknit-app-ads

AdMob **app-ads.txt** 검증용 정적 사이트입니다.  
GitHub Pages로 배포하면 아래 형태의 URL에서 `app-ads.txt`를 제공할 수 있습니다.

- 예: `https://<GitHub사용자명>.github.io/knitknit-app-ads/app-ads.txt`

## GitHub 저장소와 Pages

- **무료(Free) 개인 계정**에서는 GitHub Pages를 **퍼블릭(public) 저장소**와 함께 쓰는 것이 일반적입니다. 저장소를 비공개로 두면 Pages 정책·요금제에 따라 배포가 제한되거나 비활성화될 수 있으니, 호스팅만 필요하면 이 저장소는 **public**으로 두는 것을 권장합니다.
- 비공개 저장소에서 Pages를 쓰려면 **GitHub Pro·Team·Enterprise** 등 조건을 확인하세요. ([GitHub Pages 문서](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits))

## 배포 방법

1. GitHub에 **public** 저장소 `knitknit-app-ads`(또는 원하는 이름)를 만듭니다.
2. 이 폴더를 원격에 푸시합니다.
3. 저장소 **Settings → Pages → Build and deployment**에서 **Source**를 **GitHub Actions**로 선택합니다.
4. `main`에 푸시하면 `.github/workflows/pages.yml`이 사이트를 배포합니다.

## app-ads.txt 내용

`app-ads.txt`의 `pub-…` 부분을 **본인 AdMob 계정의 퍼블리셔 ID**로 바꾼 뒤 커밋·푸시하세요.  
지금 저장소에는 자리 표시용 한 줄이 들어 있습니다.

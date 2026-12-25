# tomie26

보안 공부 기록 블로그. Hugo + PaperMod, GitHub Pages 배포.

- 주소: https://mole-lab.github.io/
- 레포: mole-lab/mole-lab.github.io
- 표기: tomie26
- 테마: PaperMod 커밋 `2ede2cdb` 고정 (v8.0 태그는 Hugo 0.173과 호환되지 않음). 레포에 포함하지 않고 배포 워크플로가 `themes/PaperMod`로 받아온다. 로컬 미리보기 전에도 같은 커밋을 그 위치에 받아야 한다.
- Hugo: 0.173.1 extended 고정 (`.github/workflows/hugo.yaml`)

## 글 쓰기

```bash
hugo new content posts/<english-slug>.md
hugo server -D   # 초안 포함 미리보기
```

- 글 주소는 `/posts/<english-slug>/`로 고정한다. 나중에 velog·dev.to 복사본에 canonical을 걸 때 주소가 바뀌지 않아야 한다.
- `draft: true`인 글은 배포되지 않는다. 본인이 읽고 나서 `false`로 바꾼다.
- 카테고리는 쓰지 않고 태그만 쓴다.

## 배포

`main`에 push하면 GitHub Actions가 빌드해 GitHub Pages로 배포한다.
레포 Settings → Pages → Source는 "GitHub Actions"로 설정돼 있다.

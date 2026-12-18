# sanbal-studio-site

Astro 기반 Sanbal Studio 사이트 프로젝트입니다.

## Environment

- Node.js: v24 (`fnm use`)
- Package manager: pnpm

## Commands

| Command | Action |
| :-- | :-- |
| `pnpm install` | Install dependencies |
| `pnpm dev` | Start local dev server at `localhost:4321` |
| `pnpm build` | Build production site to `./dist/` |
| `pnpm preview` | Preview the production build locally |
| `pnpm astro ...` | Run Astro CLI commands |

## App listing API

공개 중인 Sanbal Studio 앱 목록은 아래 정적 JSON API로 조회할 수 있습니다. `comingSoon` 상태의 앱은 포함하지 않습니다.

```sh
curl https://sanbal.me/api/apps.json
```

```json
{
  "apps": [
    {
      "name": "Picmory",
      "iconUrl": "https://sanbal.me/assets/apps/picmory/icon.png",
      "appstoreUrl": "https://apps.apple.com/kr/app/picmory/id6476240673",
      "playstoreUrl": ""
    }
  ]
}
```

## Deployment

운영 사이트는 Cloudflare Worker `sanbal-studio`에서 https://sanbal.me 로 제공합니다.
로컬에서는 Cloudflare 로그인 후 `pnpm build && npx --yes cf@1.1.0 deploy ./dist`로 배포합니다.

`main`에 push하면 `.github/workflows/pages.yml`이 사이트를 빌드합니다.
Worker 자동 배포에는 Actions secret `CLOUDFLARE_API_TOKEN`과 variable `CLOUDFLARE_ACCOUNT_ID`가 필요합니다.
토큰이 없으면 Worker 배포를 건너뛰고 경고를 표시합니다.

GitHub Pages는 기존 앱을 위해 JSON API와 정적 파일을 유지하고 HTML 페이지는 새 도메인의 같은 경로로 연결합니다.

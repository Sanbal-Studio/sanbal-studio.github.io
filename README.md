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

운영 사이트 https://sanbal.me 는 Cloudflare Workers Builds에서 GitHub 저장소의 `main` 브랜치를 연결해 배포합니다.
기존 Worker `sanbal-studio`의 Settings → Builds에서 다음과 같이 설정합니다.

- Production branch: `main`
- Root directory: `/`
- Build command: `pnpm run build`
- Deploy command: `npx --yes cf@1.1.0 deploy ./dist`

GitHub Actions의 `.github/workflows/pages.yml`은 기존 앱을 위해 GitHub Pages에 JSON API와 정적 파일을 유지하고 HTML 페이지를 새 도메인의 같은 경로로 연결합니다.
Cloudflare 배포용 인증 정보는 GitHub에 저장할 필요가 없습니다.

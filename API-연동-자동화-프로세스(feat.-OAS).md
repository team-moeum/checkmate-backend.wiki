## Backend to Frontend
참고파일: https://github.com/team-moeum/checkmate-backend/blob/develop/.github/workflows/oas.yml

### Target Repository 설정
```yaml
env:
  PERSONAL_ACCESS_TOKEN: 
  TARGET_REPO: team-moeum/checkmate-frontend                             # 프론트엔드 레포지토리
  TARGET_BRANCH: main                                                    # 대상 브랜치
  SOURCE_BRANCH: oas-${{ github.run_number }}-${{ github.run_attempt }}  # 생성될 브랜치
  API_DOCS_URL: ${{ secrets.API_DOCS_URL }}                              # API DOCS URL(http://localhost:3000/v3/api-docs)
  PERSONAL_ACCESS_TOKEN: ${{ secrets.PERSONAL_ACCESS_TOKEN }}            # repo, workflow 권한 TOKEN
```

### Pull Request 생성
```yaml
steps:
  - name: Create Pull Request
    run: |
      cd target-repo
      
      # Git 설정
      git config --local user.email "moeum[bot]@users.noreply.github.com"
      git config --local user.name "moeum[bot]"

      # 브랜치 생성 및 문서 복사
      git checkout -b $SOURCE_BRANCH
      cp ../swagger.json ./docs/api-doc.json
      
      # 커밋 및 푸시
      git add docs/api-doc.json
      git commit -m "Update API documentation"
      git push origin $SOURCE_BRANCH

      # PR 생성
      curl -X POST \
        -H "Authorization: token $PERSONAL_ACCESS_TOKEN" \
        -H "Accept: application/vnd.github.v3+json" \
        https://api.github.com/repos/$TARGET_REPO/pulls \
        -d '{
          "title": "Update API Documentation",
          "body": "Automatically generated API documentation update",
          "head": "'$SOURCE_BRANCH'",
          "base": "'$TARGET_BRANCH'"
        }'
```

<br />

## Create Frontend API
참고파일: https://github.com/team-moeum/checkmate-frontend/blob/main/.github/workflows/oas.yml

### workflow
```yaml
on:
  pull_request:
    types: [opened, synchronize]
    paths:
      - "docs/api-doc.json" # API 문서가 업데이트될 때만 실행
    branches:
      - main

jobs:
  generate-api:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      ...
      - name: Generate documentation
        run: pnpm run generate
      ...
```

### API 클라이언트 생성 스크립트
```json
{
  "scripts": {
    "generate": "openapi-generator-cli generate -g typescript-axios -i ./docs/api-doc.json -o ./src.shared/apis -c ./openapi.json",
  }
}
```

## Workflow
- Backend: API 문서 변경사항을 Frontend 레포지토리에 PR로 전달
- Frontend: API 클라이언트 코드 생성하는 PR 테스트 후 머지
![mermaid-diagram-2024-12-29-203948](https://github.com/user-attachments/assets/6803a6a0-4699-4722-b93a-084e35a80574)

## References
예시 PR: https://github.com/team-moeum/checkmate-frontend/pull/7

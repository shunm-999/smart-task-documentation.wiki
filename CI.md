## CIで自動化していること
 - Swagger UI を GithubPageにアップロード
 - TypeSpecから、OpenAPIのyamlファイル生成
   - OpenAPIのyamlファイルから、rustコードを生成し、crate.ioにpublish

### Swagger UI を GithubPageにアップロード

GithubActionsで、swagger-uiの静的ファイルをGithub Pageにアップロードしている。

```yaml
      - name: Checkout
        uses: actions/checkout@v3
        with:
          path: main
      - name: Checkout swagger-ui
        uses: actions/checkout@v3
        with:
          repository: swagger-api/swagger-ui
          ref: 'v4.15.5'
          path: swagger-ui
      - name: Create Swagger UI Pages
        run: |
          chmod +x main/.github/workflows/script/create-swagger-ui-pages.sh
          ./main/.github/workflows/script/create-swagger-ui-pages.sh
```

[smart-task-documentation](https://github.com/shunm-999/smart-task-documentation)のmainフォルダ配下に、<br>
[swagger-api/swagger-ui](https://github.com/swagger-api/swagger-ui)を、swagger-uiフォルダ配下にチェックアウトする。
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


#### create-swagger-ui-pages.sh

openapi仕様書のバージョンごとに、swagger-uiのページを生成。

 - Latest : swagger-ui/
 - [version] : swagger-ui/[version]

create-swagger-ui-pages.shの中身の解説。

##### extract_versions
tsp-outputフォルダ以下になる、openapi.*.yamlから、versionの配列を取得。

##### extract_highest_version
引数に渡ってきたversionの配列から、一番新しいversionを取得

##### create_index_html
引数に渡された出力先に対して、swagger-uiのhtmlを出力

##### create_swagger_ui_page
versionごとに、swagger-uiのpageを生成。

swagger-api/swagger-uiのdistフォルダ配下のファイルをコピーしたのち、<br>
openapi.*.yamlと、index.htmlを配置している。



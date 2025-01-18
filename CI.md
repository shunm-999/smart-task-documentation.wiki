## CIで自動化していること
 - Swagger UI を GithubPageにアップロード
 - TypeSpecから、OpenAPIのyamlファイル生成
   - OpenAPIのyamlファイルから、rustコードを生成し、crates.ioにpublish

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

[smart-task-documentation](https://github.com/shunm-999/smart-task-documentation)をmainフォルダ配下に、<br>
[swagger-api/swagger-ui](https://github.com/swagger-api/swagger-ui)を、swagger-uiフォルダ配下にチェックアウトする。


#### create-swagger-ui-pages.sh

openapi仕様書のバージョンごとに、swagger-uiのページを生成。

 - Latest : swagger-ui/
 - [version] : swagger-ui/[version]

create-swagger-ui-pages.shの中身の解説。

##### extract_versions
tsp-outputフォルダ配下の、openapi.*.yamlから、versionの配列を取得。

##### extract_highest_version
引数に渡ってきたversionの配列から、一番新しいversionを取得

##### create_index_html
引数に渡された出力先に対して、swagger-uiのhtmlを出力

##### create_swagger_ui_page
versionごとに、swagger-uiのpageを生成。

swagger-api/swagger-uiのdistフォルダ配下のファイルをコピーしたのち、<br>
openapi.*.yamlと、index.htmlを配置している。

## OpenAPI仕様書から、rustコード生成/publish

```yaml
      - name: Publish Rust Crate
        run: |
          cargo login ${{ secrets.CARGO_REGISTRY_TOKEN }}
          chmod +x main/.github/workflows/script/publish-openapi-rust-axum.sh
          ./main/.github/workflows/script/publish-openapi-rust-axum.sh ${{ inputs.openapi_version }} ${{ inputs.rust_crate_version }}
```

### publish-openapi-rust-axum.sh

1. TypeSpecから、openapi yamlを生成
2. openapi-generatorで、rustコードを生成
3. 生成されたCargo.tomlには、licenseの記載がないため追記する。
4. crates.ioにpublish


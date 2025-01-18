API定義は、Typespecで記述されている。

## main.tsp

### 共通エラー定義

```typespec
    enum ErrorCode {
      BadRequest: 1,
      Unauthorized: 2,
      Forbidden: 3,
      NotFound: 4,
      InternalServerError: 5,
      TooManyRequests: 6,
      NotDeletableResource: 7,
      ServiseMaintenance: 8,
    }
```

```typespec
    enum ErrorType {
      BadRequest: "BadRequest",
      Unauthorized: "Unauthorized",
      Forbidden: "Forbidden",
      NotFound: "NotFound",
      InternalServerError: "InternalServerError",
      TooManyRequests: "TooManyRequests",
      NotDeletableResource: "NotDeletableResource",
      ServiseMaintenance: "ServiseMaintenance",
    }

```

| code | type                | statusCode |
| ---- | ------------------- | ---------- |
| 1    | BadRequest          | 400        |
| 2    | Unauthorized        | 401        |
| 3    | Forbidden           | 403        |
| 4    | NotFound            | 404        |
| 5    | InternalServerError | 500        |
| 6    | TooManyRequests     | 429        |
| 7    | NotDeletableResource| 400        |
| 8    | ServiseMaintenance  | 503        |


### コード規約

#### バージョン管理

```typespec
enum Versions {
  v1: "1.0.0",
}
```

バージョン管理は、Versionsで管理している。
定義書に変更を加えるときは、変更箇所にversionを指定する

```typespec
@added(Versions.v2)
op addedInV2(): void;

@added(Versions.v2)
model AlsoAddedInV2 {}

model Foo {
  name: string;

  @added(Versions.v3)
  addedInV3: string;
}
```
詳しくはリンク先を参照。
[TypeSpec.Versioning](https://typespec.io/docs/libraries/versioning/reference/decorators/#_top)

#### namespaceの分け方

|name|description|
|----|----|
|EndPoints|APIのendpoint|
|Models|Request/Responseに含まれるEntity|
|Requests|Request|
|Response|共通のResponse定義|
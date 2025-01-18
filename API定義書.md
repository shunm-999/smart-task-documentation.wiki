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

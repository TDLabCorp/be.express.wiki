## Base Protocol
### Response
```
interface Response {
  success: boolean;
  command: string;
  body?: any;
}
```

### ErrorResponse
```
interface ErrorResponse {
  code: ErrorCode;
  format: string;
}
```

### ErrorCode
```
type ErrorCode = 'NotMatchPassword' | 'SignInFailure' | 'RuntimeException' | 'DatabaseIsGone' | 'NotAllowPermit' ;
```

### SignInResponse
```
interface SignInResponse extends Response {
  body: {
    id: UniqueId;
    user_id: string;
    name: string;
  }
}
```



## Base Protocol
### Response
```
interface Response {
  success: boolean;
  command: string; 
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
type ErrorCode = 'NotMatchPassword' | 'SignInFailure' | 'RuntimeException' 'DatabaseIsGone';
```

### SignInResponse
```
interface SignInResponse extends Response {
  id: UniqueId;
  user_id: string;
  name: string;
}
```



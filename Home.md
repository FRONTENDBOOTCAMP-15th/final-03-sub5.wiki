Welcome to the final-03-sub5 wiki!

## 로그인 함수 
```
  //TODO 로그인 체크 함수
  const [accessToken, setAccessToken] = useState("");
  const [user, setUser] = useState<User | null>(null); // ✅ 추가

  // 로그인 → 토큰 확보
  useEffect(() => {
    (async () => {
      const res = await login("whangyj@sub5.com", "12345678", "6");
      if (res.ok === 1 && res.item.token) {
        setAccessToken(res.item.token.accessToken);
      }
    })();
  }, []);
  */
  // if (accessToken){}
```

## 타입 정의
```

export interface FileUploadRes {
  ok: 1;
  item: {
    name: string;
    path: string;
  }[];
}


// ===== 타입 =====
export interface User {
  _id: number;
  email: string;
  name: string;
  phone: string;
  image?: string;
  token?: {
    accessToken: string;
    refreshToken: string;
  };
}

export interface UserInfoRes {
  ok: 1;
  item: User;
}

export interface ErrorRes {
  ok: 0;
  message: string;
}

```
Welcome to the final-03-sub5 wiki!

## 로그인 함수 
```
// ===== 로그인 =====
export async function login(
  email: string,
  password: string,
  _id: string,
): Promise<UserInfoRes | ErrorRes> {
  try {
    const res = await fetch(`${API_URL}/users/login`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Client-Id": CLIENT_ID,
      },
      body: JSON.stringify({
        email: email,
        password: password,
      }),
    });

    return await res.json();
  } catch {
    return { ok: 0, message: "일시적인 네트워크 문제가 발생했습니다." };
  }
}
  //TODO 로그인 체크 함수
  const [accessToken, setAccessToken] = useState("");
  const [user, setUser] = useState<User | null>(null); 

  // 로그인 → 토큰 확보
  useEffect(() => {
    (async () => {
      const res = await login("", "", "");
      if (res.ok === 1 && res.item.token) {
        setAccessToken(res.item.token.accessToken);
      }
    })();
  }, []);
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
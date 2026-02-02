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
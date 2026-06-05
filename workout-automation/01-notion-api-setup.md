# Step 1: Notion API 토큰 발급

## 1-1. Notion Integration 만들기

1. 브라우저에서 https://www.notion.so/my-integrations 접속
2. **"+ 새 통합"** 클릭
3. 설정:
   - **이름**: `워치 운동 기록` (아무거나 가능)
   - **연결된 워크스페이스**: 운동 DB가 있는 워크스페이스 선택
   - **유형**: 내부 통합
4. **저장** 후 표시되는 **"내부 통합 시크릿"** 복사해서 안전한 곳에 보관

```
ntn_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> 이 토큰은 단 한 번만 표시됩니다. 꼭 복사해 두세요.

---

## 1-2. 운동 기록 DB에 Integration 연결

1. 노션에서 **📊 운동 기록 데이터베이스** 열기
2. 우측 상단 **`···`** (점 세 개) 클릭
3. **"연결"** → 방금 만든 `워치 운동 기록` 선택
4. **"접근 허용"** 확인

---

## 1-3. Database ID 확인

노션 DB URL에서 ID 추출:

```
https://app.notion.com/p/8e6f3584ee3245c9a510b72a77fc58a3
                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                              이 부분이 Database ID
```

**현재 운동 기록 DB ID:**
```
8e6f3584-ee32-45c9-a510-b72a77fc58a3
```

> 하이픈 있는 형식과 없는 형식 모두 API에서 동작합니다.

---

## 다음 단계

→ [02-shortcuts-guide.md](./02-shortcuts-guide.md) 로 이동

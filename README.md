# UBT Cloud — ҰБТ оқу көмекшісі

Қазақстандық ҰБТ-ға дайындалуға арналған React компоненті: **Алгоритмдеу және бағдарламалау негіздері** және **Математика** пәндері, теория, тесттер және жасанды интеллектпен сұрақ-жауап.

## Файлдар

| Файл | Сипаттамасы |
|------|-------------|
| `ubt_tutor.jsx` | Негізгі `UBTTutor` React компоненті |

## Жобада қолдану

```jsx
import UBTTutor from "./ubt_tutor.jsx";

export default function App() {
  return <UBTTutor />;
}
```

React 18+ нұсқасы және `useState`, `useEffect`, `useRef` қажет.

## Жасанды интеллект чаты

Чат Anthropic API арқылы жұмыс істейді. API кілтін **құпия сақтаңыз** — `.env` файлында сақтаңыз, GitHub-қа жарияламаңыз.

## GitHub-ға жариялау

### 1-ші әдіс: Git (терминал)

```powershell
cd C:\Users\nures\Desktop\ubtcloud

# GitHub-та жаңа бос репозиторий құрыңыз (README қоспаңыз)
# Содан кейін:

git add .
git commit -m "UBT Cloud: ҰБТ оқу көмекшісі"
git branch -M main
git remote add origin https://github.com/SIZDIŃ_LOGIN/ubtcloud.git
git push -u origin main
```

`SIZDIŃ_LOGIN` орнына өз GitHub логиніңізді жазыңыз.

### 2-ші әдіс: GitHub сайты арқылы

1. [github.com](https://github.com) сайтына кіріңіз
2. **New repository** (жаңа репозиторий) батырмасын басыңыз
3. Атауын жазыңыз: `ubtcloud` (немесе өз атауыңыз)
4. **Upload files** (файлдарды жүктеу) бөліміне барлық файлдарды сүйреп апарыңыз
5. **Commit changes** (өзгерістерді сақтау) батырмасын басыңыз

### Git бағдарламасын орнату (Windows)

Егер терминалда `git` табылмайтын болса:

1. [git-scm.com/download/win](https://git-scm.com/download/win) сілтемесінен жүктеп алыңыз
2. Орнатыңыз
3. Терминалды жабып, қайта ашыңыз

Немесе толық жолмен:

```powershell
& "C:\Program Files\Git\bin\git.exe" add .
& "C:\Program Files\Git\bin\git.exe" commit -m "UBT Cloud: ҰБТ оқу көмекшісі"
```

### GitHub-қа кіру

Push кезінде пароль сұраса, **Personal Access Token** қолданыңыз:
[github.com/settings/tokens](https://github.com/settings/tokens) — **Generate new token** → `repo` құқығын қосыңыз.

## Лицензия

Жеке және оқу мақсатында еркін қолдануға болады.

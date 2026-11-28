<!-- Шапка. Текст в URL закодирован: «Привет, я Ибрагим» / «Software Engineering @ KBTU · Алматы» -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3D4F,50:146C80,100:1E90A8&height=210&section=header&text=%D0%9F%D1%80%D0%B8%D0%B2%D0%B5%D1%82%2C%20%D1%8F%20%D0%98%D0%B1%D1%80%D0%B0%D0%B3%D0%B8%D0%BC&fontSize=48&fontColor=FFFFFF&fontAlignY=34&desc=Software%20Engineering%20%40%20KBTU%20%C2%B7%20%D0%90%D0%BB%D0%BC%D0%B0%D1%82%D1%8B&descSize=18&descAlignY=56&animation=fadeIn" alt="Привет, я Ибрагим" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&duration=3000&pause=1200&color=1E90A8&center=true&vCenter=true&width=560&lines=Backend+Developer;Go+%C2%B7+Python+%C2%B7+PostgreSQL;gRPC+service+load-tested+at+3000+RPS;PostgreSQL+tuning:+156+%E2%86%92+4263+TPS+(%C3%9727);Open+to+internship+%26+junior+roles" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ibragim-gatiyatullin"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:gatiatullinibragim28@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Open_to_work-Internship_%7C_Junior-1E90A8?style=for-the-badge" alt="Open to work" />
  <img src="https://komarev.com/ghpvc/?username=gatiyatullin-ibragim&label=Profile%20views&color=0B3D4F&style=for-the-badge" alt="Profile views" />
</p>

<br />

## 👨‍💻 Обо мне

```go
type Engineer struct {
    Name, Location, Education string
    Focus, Hackathons, OpenTo []string
}

var ibragim = Engineer{
    Name:       "Ibragim Gatiyatullin",
    Location:   "Almaty, Kazakhstan",
    Education:  "Software Engineering @ KBTU (class of 2028)",
    Focus:      []string{"backend", "highload", "databases", "agentic AI coding"},
    Hackathons: []string{"Decentraton 6.0"},
    OpenTo:     []string{"internship", "junior backend developer"},
}
```

Пишу бэкенд на **Go** и **Python**. Каждое решение проверяю цифрами: нагрузочными тестами, `EXPLAIN ANALYZE` и перцентилями p95/p99.

<br />

## 🚀 Проекты

<table>
  <tr>
    <td colspan="2" valign="top">

### 📬 [Notification Service](https://github.com/gatiyatullin-ibragim/backend_for_highload/tree/main/sis2/notification%20service)

gRPC-сервис уведомлений и тюнинг PostgreSQL под высокую нагрузку · [📈 отчёт с замерами](https://github.com/gatiyatullin-ibragim/backend_for_highload/blob/main/sis2/notification%20service/db/REPORT.md)

- Межсервисный протокол на **gRPC + Protobuf (HTTP/2)**, нагрузочный тест на **3 000 RPS**
- **×27 к пропускной способности БД:** 156 → **4 263 TPS** (составные и покрывающие индексы, недельные партиции)
- p99 ключевого запроса: **270 мс → 1 мс** (×240) · удаление старых данных через `DROP PARTITION`: **6,2 с → 0,1 с**
- **PgBouncer** (×18 TPS при новом соединении на транзакцию) и **read-реплика** (p99 записи 1 007 → 37 мс)

<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" /> <img src="https://img.shields.io/badge/gRPC-244C5A?style=flat-square" alt="gRPC" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/PgBouncer-336791?style=flat-square" alt="PgBouncer" /> <img src="https://img.shields.io/badge/pgbench-0B3D4F?style=flat-square" alt="pgbench" />

<sub>В том же репозитории: кластер Spring Boot за балансировщиком Nginx под нагрузкой k6 (500 RPS) и HTTP/2 + TLS через Caddy.</sub>

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### 🤖 [Auto-Recruiter](https://github.com/gatiyatullin-ibragim/auto-recruiter)

AI-native сервис на Go: собирает вакансии и обрабатывает их с помощью LLM. 🚧 *в разработке*

- Чистая архитектура: `domain` · `service` · `repository` · `transport`
- LLM и эмбеддинги спрятаны за интерфейсами, так что провайдер меняется без правок бизнес-логики
- PostgreSQL + **pgvector**, REST API, фоновые воркеры
- Docker Compose, CI на GitHub Actions

<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/pgvector-0B3D4F?style=flat-square" alt="pgvector" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />

</td>
    <td width="50%" valign="top">

### 🎓 [KBTU App](https://github.com/SOWcd/KBTUapp)

Telegram Mini App + бот для студентов KBTU: события, клубы, новости, расписание, карта кампуса.

- Командный проект KBTU University Development Team
- Один FastAPI-процесс держит API, бота и фоновые задачи
- Фронтенд на Svelte 5 + TypeScript
- SQLite в режиме WAL, деплой одним Docker-образом

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white" alt="Svelte" /> <img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" />

</td>
  </tr>
</table>

<br />

## 🛠 Стек

<div align="center">
<table>
  <tr>
    <td align="center"><b>Языки</b></td>
    <td><img src="https://skillicons.dev/icons?i=go,py,java,js" alt="Go, Python, Java, JavaScript" /></td>
  </tr>
  <tr>
    <td align="center"><b>Backend</b></td>
    <td><img src="https://skillicons.dev/icons?i=django,fastapi,spring" alt="Django, FastAPI, Spring" /></td>
  </tr>
  <tr>
    <td align="center"><b>Данные</b></td>
    <td><img src="https://skillicons.dev/icons?i=postgres,redis,sqlite" alt="PostgreSQL, Redis, SQLite" /></td>
  </tr>
  <tr>
    <td align="center"><b>Инфра и инструменты</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,nginx,linux,bash,githubactions,git" alt="Docker, Nginx, Linux, Bash, GitHub Actions, Git" /></td>
  </tr>
  <tr>
    <td align="center"><b>AI</b></td>
    <td><img src="https://img.shields.io/badge/Claude_Code-agentic_coding-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code" /></td>
  </tr>
</table>
</div>

<br />

## 📊 Статистика

<!-- Карточки генерирует .github/workflows/profile-cards.yml раз в день -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gatiyatullin-ibragim/gatiyatullin-ibragim/main/profile/stats-dark.svg" />
    <img height="170" src="https://raw.githubusercontent.com/gatiyatullin-ibragim/gatiyatullin-ibragim/main/profile/stats-light.svg" alt="GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gatiyatullin-ibragim/gatiyatullin-ibragim/main/profile/top-langs-dark.svg" />
    <img height="170" src="https://raw.githubusercontent.com/gatiyatullin-ibragim/gatiyatullin-ibragim/main/profile/top-langs-light.svg" alt="Top languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gatiyatullin-ibragim/gatiyatullin-ibragim/main/profile/snake-dark.svg" />
    <img width="100%" src="https://raw.githubusercontent.com/gatiyatullin-ibragim/gatiyatullin-ibragim/main/profile/snake-light.svg" alt="Змейка ест контрибуции" />
  </picture>
</p>

<br />

<p align="center">
  <i>Ищу стажировку или junior-позицию в backend. Пишите в <a href="https://www.linkedin.com/in/ibragim-gatiyatullin">LinkedIn</a> или на <a href="mailto:gatiatullinibragim28@gmail.com">почту</a> 📬</i>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E90A8,50:146C80,100:0B3D4F&height=120&section=footer" width="100%" alt="" />

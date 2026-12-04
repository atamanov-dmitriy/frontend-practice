### Создание проекта на React
- [Vite](https://vite.dev/guide/)
- [CRA](https://create-react-app.dev/docs/getting-started/)

### Команда для запуска бэкенда и демо-фронтенда

```bash
docker compose -f docker-compose.yml up -d
```

Учебник по [Docker](https://yandex.cloud/ru/training/docker?from=training-pro)

> [!NOTE]
> Перед запуском убедитесь, что порты `8080` и `8000` свободны<br>
> Если система Window или MacOS, то нужно открыть Docker Desktop

### После запуска проекта документация для бэкенда доступна по адресу
`http://localhost:8000/docs/`

### Конфигурация fetcher для useSWR
```javascript
const BASE_URL = 'http://localhost:8000/api/v1/';
const AUTHORIZATION = 'Basic 789';

const fetcher = async (pathname: string) => {
  const response = await fetch(`${BASE_URL}${pathname}`, {
    headers: {
      'Content-Type': 'application/json',
      Authorization: AUTHORIZATION,
    },
  });

  if (!response.ok) {
    throw new Error('Ошибка при загрузке данных', {
      cause: { status: response.status },
    });
  }

  return response.json();
};

async function sendRequest(url, { arg }) {
  return fetch(`${BASE_URL}/${url}`, {
    method: 'PATCH',
    headers: {
      'Content-Type': 'application/json',
      Authorization: AUTHORIZATION,
    },
    body: JSON.stringify(arg),
  }).then((res) => res.json());
}

export { fetcher, sendRequest };
```

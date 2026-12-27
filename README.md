# DriveLead - Bo Docker Compose + workflow n8n san sang

DriveLead tu dong tim tin tuyen sinh moi nhat (Tavily), sinh caption bang LLM cuc bo (Ollama) va dang len Facebook Page + TikTok qua Buffer. mac dinh chay o **che do ban nhap (draft)**: noi dung duoc luu vao `n8n-data/drivelead-drafts/`, duyet xong chi can doi `AUTO_POST=true` de tu dong dang.

## Yeu cau truoc khi chay

1. Docker (Windows: Docker Desktop; Linux: Docker Engine).
2. Facebook Page va tai khoan TikTok tuyen sinh.
3. Tai khoan Buffer Free (https://buffer.com/) da ket noi hai kenh tren.
4. API key mien phi tu Tavily (https://tavily.com/).

Khong can VPS hay API AI: n8n, Ollama va FFmpeg chay truc tiep tren may ban.

## Cau hinh

```bash
cp .env.example .env
# dien cac gia tri: TAVILY_API_KEY, BUFFER_ACCESS_TOKEN,
# FB_PAGE_BUFFER_PROFILE_ID, TIKTOK_BUFFER_PROFILE_ID, OLLAMA_MODEL, N8N_PASSWORD...
```

Lay Buffer profile ID: Buffer -> Connect a channel -> xem URL hoac API docs (`/v1/profiles.json`).

## Chay he thong

```bash
docker compose up -d
```

- n8n: http://localhost:5678 (dang nhap bang `N8N_USER` / `N8N_PASSWORD`)
- Ollama: http://localhost:11434 (service `ollama-pull` tu dong tai model lan dau)

## Nhap workflow vao n8n

1. Mo n8n -> **Workflows** -> **Import from File** -> chon `n8n/workflows/drivelead.json`.
2. Workflow mac dinh `active = false` va `AUTO_POST=false` trong `.env`.
3. Bam **Execute workflow** de chay thu thu cong.

## Che do ban nhap (draft) -> tu dong dang

- `AUTO_POST=false`: moi lan chay, caption duoc luu vao `n8n-data/drivelead-drafts/draft-<timestamp>.md` (kem nguon tham khao). Khong dang len dau.
- Sau khi duyet noi dung trong thu muc nhap, doi `AUTO_POST=true` trong `.env` roi `docker compose restart n8n`. Tu luc nay workflow se tu dang qua Buffer (Facebook Page + TikTok).

## Luu y bao mat

- Khong commit file `.env` (da nam trong `.gitignore`).
- Doi `N8N_PASSWORD` va `N8N_ENCRYPTION_KEY` truoc khi dua len moi truong public.

---

# Overview (simple NodeJS exercise)

This is a very simple, bare-bones NodeJS project created for you to use with Docker.

## Local Setup

**_Note_**: This is only needed if you want to run the app locally. You don't need to install the dependencies or run the server if you are running the code inside a Docker container.

- Install dependencies: `npm install`
- Run server: `node server.js`

## Container Setup

- Build image: `docker build .`
- Run container with image: `docker run {image_id}` where `image_id` can be retrieved by running `docker images` and found under the column `IMAGE ID`
- You can use the `-d` flag to run the container in the background. This will enable you to run other commands in your terminal while the container is running.

## Container Teardown

- Remove container: `docker kill {container_id}` where `container_id` can be retrieved by running `docker ps` and found under the column `CONTAINER ID`

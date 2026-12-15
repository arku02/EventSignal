# 前端映像檔：build 出靜態檔，交給 nginx 提供，並由 nginx 把 /api/* 轉到後端。
#
# 跟 `npm run dev` 的行為一致：前端打相對路徑 /api/v1，同源、免 CORS。
# 後端位址在「執行期」用 BACKEND_ORIGIN 指定，同一個 image 可以接線上 API，
# 也可以接 compose 裡的 api 容器（http://api:8000），不用重新 build。
#
# build context 是 frontend/（不是 repo 根目錄）。

# ─────────────────────────────────────────────────────────── build
FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund

COPY . .
RUN npm run build


# ─────────────────────────────────────────────────────────── serve
FROM nginx:1.27-alpine

# 預設接團隊部署在 Cloud Run 的只讀 API；docker run -e BACKEND_ORIGIN=... 可覆蓋。
ENV BACKEND_ORIGIN=https://eventsignal-api-894746398367.asia-southeast1.run.app

# nginx 官方映像檔啟動時會把 templates/*.template 做環境變數替換後放進 conf.d/
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

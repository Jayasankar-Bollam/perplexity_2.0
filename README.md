# Perplexity 2.0

A chat app that can search the web and shows you what it's doing while it answers.

I built it while following a video course to learn LangGraph, then deployed it myself.

**Try it:** https://perplexity-2-0-eight.vercel.app/
(The first reply can be slow, because the free server needs to wake up.)

## What it does
- Replies appear bit by bit, so you're not staring at a blank screen
- When it searches the web, you can see the search and the links it reads
- It remembers the conversation while the server stays running

## Built with
- Frontend: Next.js and TypeScript
- Backend: Python, FastAPI, LangChain and LangGraph
- Docker: the backend is built from `server/Dockerfile`
- Hosting: Vercel (frontend) and Render (backend)

## Run it on your machine
Add your API keys to a `.env` file inside `server`.

Backend:

    cd server
    pip install -r requirements.txt
    uvicorn app:app --reload

Frontend, in a second terminal:

    cd client
    npm install
    npm run dev

To use your local backend, create `client/.env.local` with:

    NEXT_PUBLIC_API_URL=http://127.0.0.1:8000

### Or run the backend with Docker

    cd server
    docker build -t perplexity-api .
    docker run -p 8000:8000 --env-file .env perplexity-api

## What I learned
Deploying taught me as much as building. I had to fix TypeScript errors, point the frontend to the right server and update Next.js because of a security issue.
I also used Docker for the first time to package the backend, and Render built the image for me, so I didn't need Docker on my laptop.

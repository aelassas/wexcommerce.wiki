1. Create `api/.env.docker.development` (Check `api/.env.docker.development.example`)

2. Create `backend/.env.docker.development` (Check `backend/.env.docker.development.example`)

3. Create `fontend/.env.docker.development` (Check `frontend/.env.docker.development.example`)

4. Start the development environment:

   ```bash
   docker-compose -f docker-compose.dev.yml up -d
   ```

5. Access the services:

   - Frontend: http://localhost:8006
   - Backend: http://localhost:8005
   - API: http://localhost:4005
   - MongoDB Express: http://localhost:8084
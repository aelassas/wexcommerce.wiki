1. Create `backend/.env.docker.development` (Check `backend/.env.docker.development.example`)

2. Create `admin/.env.docker.development` (Check `admin/.env.docker.development.example`)

3. Create `frontend/.env.docker.development` (Check `frontend/.env.docker.development.example`)

4. Start the development environment:

   ```bash
   docker-compose -f docker-compose.dev.yml up -d
   ```

5. Access the services:

   - Frontend: http://localhost:8006
   - Admin Panel: http://localhost:8005
   - Backend Server: http://localhost:4005
   - MongoDB Express: http://localhost:8084

An admin user is automatically created with the email provided in `BC_ADMIN_EMAIL` in backend/.env.docker and `sh0ppingC4rt` as password. You can change the password once you login to the admin panel.
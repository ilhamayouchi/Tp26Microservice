# TP 26 - Microservice observable & résilient

lab-observable-resilient/
  book-service/      (8081 ; 3 instances Docker : 8081 / 8083 / 8084)
  pricing-service/   (8082)
  docker-compose.yml

## A) Test local sans Docker (profil dev = H2)
Terminal 1 :  cd pricing-service && mvn spring-boot:run
Terminal 2 :  cd book-service && SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run
              (Windows PowerShell : $env:SPRING_PROFILES_ACTIVE="dev"; mvn spring-boot:run)

  curl http://localhost:8082/actuator/health
  curl http://localhost:8082/api/prices/1
  curl "http://localhost:8082/api/prices/1?fail=true"          (erreur normale)
  curl http://localhost:8081/actuator/health
  curl -X POST http://localhost:8081/api/books -H "Content-Type: application/json" -d '{"title":"Dune","author":"Herbert","stock":2}'
  curl -X POST http://localhost:8081/api/books/1/borrow

## B) Stack Docker
  docker compose up -d --build
  docker compose ps                 (attendre "healthy" partout)

  curl -s http://localhost:8082/actuator/health
  curl -s http://localhost:8081/actuator/health
  curl -s http://localhost:8083/actuator/health
  curl -s http://localhost:8084/actuator/health
  curl -s http://localhost:8081/api/debug/instance     (idem 8083, 8084 : 3 hostnames différents)

## C) Scénarios
8.1 Données partagées
  curl -X POST http://localhost:8081/api/books -H "Content-Type: application/json" -d '{"title":"Dune","author":"Herbert","stock":3}'
  curl -s http://localhost:8083/api/books ; curl -s http://localhost:8084/api/books

8.2 Stock cohérent (verrou DB) : 3 succès puis 409
  curl -X POST http://localhost:8081/api/books/1/borrow
  curl -X POST http://localhost:8083/api/books/1/borrow
  curl -X POST http://localhost:8084/api/books/1/borrow
  curl -i -X POST http://localhost:8083/api/books/1/borrow      -> 409 {"error":"Plus d’exemplaires"}

8.3 Résilience (pricing down) : prix 0.0 mais pas d'erreur
  (recréer un livre avec du stock si besoin)
  docker compose stop pricing-service
  curl -X POST http://localhost:8081/api/books/1/borrow
  docker compose start pricing-service

8.4 Persistance du volume
  docker compose down
  docker compose up -d
  curl -s http://localhost:8081/api/books

## ScreenShots
<img width="650" height="208" alt="Capture d&#39;écran 2026-12-20 163011" src="https://github.com/user-attachments/assets/b273c8e0-f24e-4f06-a33e-efdab856d46f" />
<img width="417" height="178" alt="Capture d&#39;écran 2026-12-20 162959" src="https://github.com/user-attachments/assets/2a457847-a12a-4cf9-9bfb-836a91e0ebdc" />
<img width="416" height="106" alt="Capture d&#39;écran 2026-12-20 163006" src="https://github.com/user-attachments/assets/8db5be2b-a8c3-44e9-8a62-6820f57904dc" />



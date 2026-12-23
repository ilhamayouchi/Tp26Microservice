# TP 26 : Microservice observable & résilient avec MySQL + Actuator + Profiles + Wait Strategy + Resilience4j + Multi-instances

## Architecture du projet :
<img width="305" height="358" alt="image" src="https://github.com/user-attachments/assets/d6cf496b-7642-4b6d-bc14-5fde1dff3618" />

## Test local sans Docker (profil dev = H2) : 

Terminal 1 :  cd pricing-service && mvn spring-boot:run
Terminal 2 :  cd book-service && SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run
  curl http://localhost:8082/actuator/health
  curl http://localhost:8082/api/prices/1
  curl "http://localhost:8082/api/prices/1?fail=true"       
  curl http://localhost:8081/actuator/health
  curl -X POST http://localhost:8081/api/books -H "Content-Type: application/json" -d '{"title":"Dune","author":"Herbert","stock":2}'
  curl -X POST http://localhost:8081/api/books/1/borrow
  
## Les captures d'écrans : 
<img width="650" height="208" alt="Capture d&#39;écran 2026-12-20 163011" src="https://github.com/user-attachments/assets/b273c8e0-f24e-4f06-a33e-efdab856d46f" />
<img width="417" height="178" alt="Capture d&#39;écran 2026-12-20 162959" src="https://github.com/user-attachments/assets/2a457847-a12a-4cf9-9bfb-836a91e0ebdc" />
<img width="416" height="106" alt="Capture d&#39;écran 2026-12-20 163006" src="https://github.com/user-attachments/assets/8db5be2b-a8c3-44e9-8a62-6820f57904dc" />



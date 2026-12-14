# Development sequence

1. Start  Kafka.
2. Run Eureka.
3. Run Auth.
4. Run User.
5. Run Blood Request.
6. Run Matching.
7. Run Response.
8. Run Notification.
9. Run Gateway.
10. Run React.

For each Maven service:
mvn clean spring-boot:run

For React:
npm install
npm run dev

Do not commit real passwords, JWT secrets, SMTP credentials or SMS provider keys.

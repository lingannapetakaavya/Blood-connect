# BloodConnect Architecture

## Request path

React
  |
  v
API Gateway
  |
  +--> Auth Service
  +--> User Service
  +--> Blood Request Service
  +--> Matching Service
  +--> Response Service
  +--> Notification Service

Eureka provides service discovery.

Kafka is used for asynchronous blood-request notification events.

## Data ownership

auth-service:
- users

user-service:
- donor_profiles

blood-request-service:
- blood_requests

response-service:
- donor_responses

notification-service:
- notifications

matching-service:
- stateless matching logic

## Matching

Eligible donor:
- donor profile exists
- blood group is compatible
- availability = true
- donor coordinates are present
- Haversine distance <= 5 km

Compatibility:
- O- can donate red cells to all listed groups in the simplified matching model
- O+ -> O+, A+, B+, AB+
- A- -> A-, A+, AB-, AB+
- A+ -> A+, AB+
- B- -> B-, B+, AB-, AB+
- B+ -> B+, AB+
- AB- -> AB-, AB+
- AB+ -> AB+

For a production blood-bank workflow, compatibility must be confirmed by qualified medical/blood-bank staff.

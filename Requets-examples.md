cUrl examples

```bash
# Create user
curl -XPOST -v -H 'Content-type: application/json' http://localhost:5000/api/sign_up -d '{"name": "fede", "password": "muydificil", "email": "fede@utn.com"}'

# Sign in
curl -XPOST -v -H 'Content-type: application/json' http://localhost:5000/api/login -d '{"name": "fede", "password": "muydificil"}'

# List topics
curl -XGET -H 'Content-type: application/json' -H 'token: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyLCJleHAiOjE1MzU0MjE3Mjl9.zX2Upyyl7b31kQ-MpsU1YXJMP1onsbSnGOSG3Eeig2A' http://localhost:5000/api/topics

# Create topic
curl -XPOST -H 'Content-type: application/json' -H 'token: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyLCJleHAiOjE1MzQ4OTgzMDF9.s4JtrFUQYHp1KhmKQ1OBns9jAxWQaaeuMBZufCc91CQ' http://localhost:5000/api/topics -d '{"name": "aborto", "deadline": "25-08-2018"}'

# Get results
curl -XGET -H 'Content-type: application/json' -H 'token: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoiZmVkZSIsImV4cCI6MTUzNDg5Mzk1OH0.s5FPVfF0eBhmDSNIuwVA9_fW2ab08ZVCQnIn1tmk6xE' http://localhost:5000/api/topics/4/results

```
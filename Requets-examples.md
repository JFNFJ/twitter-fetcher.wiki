cUrl examples

```bash
# Create user
curl -XPOST -v -H 'Content-type: application/json' http://localhost:5000/api/sign_up -d '{"name": "fede", "password": "muydificil", "email": "fede@utn.com"}'

# Sign in
curl -XPOST -v -H 'Content-type: application/json' http://localhost:5000/api/login -d '{"name": "fede", "password": "muydificil"}'

# List topics
curl -XGET -H 'Content-type: application/json' -H 'token: <your-token>' http://localhost:5000/api/topics

# Create topic
curl -XPOST -H 'Content-type: application/json' -H 'token: <your-token>' http://localhost:5000/api/topics -d '{"name": "aborto", "deadline": "25-08-2018"}'

# Get results
curl -XGET -H 'Content-type: application/json' -H 'token: <your-token>' http://localhost:5000/api/topics/<topic-id>/results

```